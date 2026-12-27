---
date: 2026-12-30 10:21:19 +0900
layout: post
title: "Fixing PgBouncer prepared statement already exists Errors"
category: Database & Storage
tags: [PgBouncer, PostgreSQL, Prepared Statements, Transaction Pooling, Prisma, psycopg, Troubleshooting]
pair_id: "pair_20261230"
fact_check_sources:
  - "https://www.pgbouncer.org/config.html#max_prepared_statements"
  - "https://www.pgbouncer.org/changelog.html"
verification_date: "2026-12-23"
---

When you place PgBouncer in front of PostgreSQL using `pool_mode = transaction` to handle thousands of concurrent application connections, queries often fail immediately in production with `ERROR: prepared statement "s1" already exists` or `ERROR: prepared statement "lrupsc_1_0" does not exist`. Everything worked against a direct PostgreSQL port in local development, yet breaks under PgBouncer.

> Reference: PgBouncer Official Docs `max_prepared_statements` Configuration Reference (https://www.pgbouncer.org/config.html#max_prepared_statements)

```text
psycopg.errors.DuplicatePreparedStatement: prepared statement "_pg3_0" already exists
ERROR:  prepared statement "s0" already exists
STATEMENT:  SELECT id, status FROM orders WHERE user_id = $1
```

## 1. Root Cause Analysis: Session State vs. Transaction Pooling

In PostgreSQL, **named prepared statements** live inside a backend server session (`pg_prepared_statements`). However, in PgBouncer's `pool_mode = transaction`:

1. Client A runs `BEGIN; ... COMMIT;` on Backend Server Connection #1, and its driver (`psycopg3`, `pgx`, `Prisma`, `Npgsql`) caches a named protocol-level prepared statement (`"s0"`).
2. At `COMMIT`, PgBouncer returns Backend Connection #1 to the pool and assigns Client B to it—or assigns Client A's *next* transaction to Backend Connection #2.
3. Because the client driver assumes its TCP socket corresponds to one persistent PostgreSQL session, it either tries to `PARSE` `"s0"` again on a backend that already has `"s0"` (`already exists`), or tries to `EXECUTE` `"s0"` on a fresh backend that never parsed it (`does not exist`).

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams hit prepared statement collisions behind PgBouncer, two common workarounds create worse problems:

1. **Switching `pool_mode = transaction` to `pool_mode = session`**: Session pooling ties one PostgreSQL backend process exclusively to each client connection for its entire lifetime. Under 2,000 microservice pods, you lose all multiplexing benefits and immediately hit PostgreSQL `sorry, too many clients already`.
2. **Disabling prepared statements globally in every ORM forever**: While setting `?pgbouncer=true` (Prisma) or `PrepareThreshold=0` avoids the error, it forces PostgreSQL to re-parse and re-plan identical high-QPS queries on every single execution, raising primary CPU utilization unnecessarily.

## 3. Production Fix: PgBouncer 1.21+ `max_prepared_statements`

Starting in **PgBouncer 1.21.0**, PgBouncer natively tracks **protocol-level prepared statements** across transaction boundaries. When `max_prepared_statements` is set to a positive integer (default `0`, meaning disabled), PgBouncer intercepts client `Parse`/`Bind`/`Execute` frames, maps client statement names internally, and transparently re-creates missing prepared statements on whichever PostgreSQL backend connection executes the transaction.

```diff
--- a/etc/pgbouncer/pgbouncer.ini
+++ b/etc/pgbouncer/pgbouncer.ini
@@ -1,3 +1,4 @@
 [pgbouncer]
 pool_mode = transaction
 default_pool_size = 50
+max_prepared_statements = 200
```

### Critical Caveats to Respect

1. **Protocol-level only, not SQL `PREPARE`**: `max_prepared_statements` works only for wire-protocol extended queries (`PQprepare` / ORM bindings). Manual SQL statements like `PREPARE my_stmt AS SELECT ...;` are still passed directly to PostgreSQL and will fail under `pool_mode = transaction`.
2. **Sizing `max_prepared_statements`**: Each tracked statement consumes a small amount of memory per client/server link in PgBouncer. Start with `100` to `200` (matching your ORM's statement cache size) rather than `10000`.
3. **Bypass PgBouncer for DDL/Migrations**: Schema migrations (`prisma migrate`, `flyway`, `alembic`) should still connect directly to PostgreSQL on a dedicated non-pooled port or `session` pool.
4. **Driver Alignment**: With `max_prepared_statements = 200` active on PgBouncer 1.21+, modern drivers (`psycopg3`, `pgx v5` `QueryExecModeCacheStatement`, `Npgsql`) can keep protocol-level statement caching enabled—and Prisma users on PgBouncer 1.21+ no longer need to disable statement caching if their Prisma version supports PgBouncer prepared-statement tracking.

### Verification Commands

Reload PgBouncer (`systemctl reload pgbouncer`), inspect `SHOW CONFIG`, `SHOW POOLS`, and `SHOW STATS` via the PgBouncer admin console (`pgbouncer` virtual database), and verify zero duplicate-statement errors in PostgreSQL logs:

```bash
sudo systemctl reload pgbouncer
psql -h 127.0.0.1 -p 6432 -U pgbouncer -d pgbouncer -c "SHOW CONFIG;" | grep max_prepared_statements
psql -h 127.0.0.1 -p 6432 -U pgbouncer -d pgbouncer -c "SHOW POOLS;"
psql -h 127.0.0.1 -p 6432 -U pgbouncer -d pgbouncer -c "SHOW STATS;"
```

## 4. When NOT to Rely on `max_prepared_statements` (Trade-offs)

- **Manual SQL `PREPARE` / `DEALLOCATE`**: PgBouncer tracks only wire-protocol extended queries (`Parse`/`Bind`/`Execute`). Raw SQL `PREPARE` statements remain session-scoped and still fail under `pool_mode = transaction`.
- **Excessively high `max_prepared_statements` values**: Setting `10000+` inflates PgBouncer memory usage across thousands of client connections. Size it close to your ORM/driver cache (typically `100` to `200`).
- **Schema migrations and session-level features**: DDL migrations, `SET LOCAL`-less session variables, `LISTEN/NOTIFY`, and advisory session locks still require a direct PostgreSQL connection or a separate `pool_mode = session` listener.

*(Note: Behavior reflects PgBouncer 1.21+ official configuration documentation for `max_prepared_statements`.)*

## 5. Summary

1. `prepared statement already exists` behind PgBouncer happens because `pool_mode = transaction` multiplexes backend sessions while client drivers assume session-scoped statement caches.
2. Upgrade to **PgBouncer 1.21.0+** and set `max_prepared_statements = 200` in `pgbouncer.ini` instead of downgrading to `session` pooling; PgBouncer will map client statement names and replay `PARSE` transparently across pooled backend servers.
3. Keep schema migrations on a direct PostgreSQL connection and avoid raw SQL `PREPARE` commands inside pooled application transactions.

---

## Related Troubleshooting Guides

- [PostgreSQL Connection Exhaustion & 53300 'sorry, too many clients already': Why Increasing max_connections Fails and How PgBouncer Fixes It](https://dev.ideaspot360.com/database%20&%20storage/2026/11/06/postgres-connection-pool-exhaustion-pgbouncer.html)
- [Fixing Kafka Consumer Lag & Rebalance Storms: CommitFailedException, max.poll.interval.ms, and Cooperative Sticky Assignor](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/05/kafka-consumer-lag-rebalance-storm.html)
- [Fixing PyTorch CUDA OOM: Allocator Memory Fragmentation & max_split_size_mb Tuning](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/23/pytorch-cuda-oom-memory-fragmentation.html)
