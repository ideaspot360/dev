---
pair_id: pair_20270108
layout: post
title: "Preventing PostgreSQL AccessExclusiveLock Queue Blocks"
date: 2027-01-08 10:24:19 +0900
category: "Database & Storage"
tags: ["PostgreSQL", "AccessExclusiveLock", "lock_timeout", "Migration", "Database", "ZeroDowntime"]
verification_date: "2026-12-23"
fact_check_sources: ["https://www.postgresql.org/docs/current/explicit-locking.html", "https://www.postgresql.org/docs/current/sql-createindex.html"]
---

A routine `ALTER TABLE` or `CREATE INDEX` migration on a busy PostgreSQL table can freeze an entire application within seconds, even when the migration itself only touches metadata and would normally finish in 5 milliseconds. The culprit is PostgreSQL's strict FIFO lock queue: once an `ALTER TABLE` requests an `AccessExclusiveLock` and waits behind a single long-running query, every subsequent `SELECT` statement queues up behind the blocked `ALTER TABLE` until every application connection pool is exhausted.

![PostgreSQL AccessExclusiveLock Queue Blocking Alignment](/assets/images/pg_accessexclusivelock_queue.png)

## Raw Production Incident Log

During a scheduled schema migration on a production `orders` table (42 million rows), API latency spiked to 30 seconds and HikariCP logged connection pool exhaustion across all web pods:

```text
2026-12-14T14:32:09.114Z ERROR migration-runner: Flyway V24__add_orders_index.sql
  still executing after 45000 ms on table "orders"
2026-12-14T14:32:09.402Z WARN  postgres-monitor: pg_stat_activity blocked_pid=48192
  wait_event_type=Lock wait_event=relation mode=AccessExclusiveLock
  blocking_pid=47011 state="idle in transaction" query="SELECT count(*) FROM orders WHERE..."
2026-12-14T14:32:10.015Z ERROR api-server: SQLTransientConnectionException:
  HikariPool-1 - Connection is not available, request timed out after 30000ms.
```

## Root Cause Analysis: FIFO Lock Queue Behind AccessExclusiveLock

In PostgreSQL, locks are granted strictly in **arrival order**:

1. **Session A (`idle in transaction`)** holds an `AccessShareLock` on `orders` (acquired by an earlier `SELECT` inside an uncommitted transaction).
2. **Session B (Migration)** executes `ALTER TABLE orders ADD COLUMN ...` or `CREATE INDEX ...`, which requires an `AccessExclusiveLock` (for `ALTER TABLE`) or `ShareLock` (for non-concurrent `CREATE INDEX`). Because `AccessExclusiveLock` conflicts with `AccessShareLock`, Session B blocks waiting for Session A.
3. **Session C, D, E (Normal Web Traffic)** issue fast `SELECT` queries. Even though `AccessShareLock` is compatible with Session A's `AccessShareLock`, PostgreSQL places Session C **behind Session B in the lock queue** to prevent DDL starvation.
4. Within seconds, hundreds of `SELECT` and `UPDATE` queries pile up behind Session B, exhausting database connections and causing a full outage.

## Why Raising statement_timeout Alone Fails (Wrong Fix)

Setting only `statement_timeout = '30s'` still leaves your production traffic frozen for up to 30 seconds while the migration waits in the lock queue. Similarly, wrapping `CREATE INDEX CONCURRENTLY` inside a default Flyway/Liquibase transaction block fails immediately with `ERROR: CREATE INDEX CONCURRENTLY cannot run inside a transaction block`.

Instead, combine **`SET lock_timeout = '2s'`** (fail fast before queuing traffic), **`CREATE INDEX CONCURRENTLY`** (uses `ShareUpdateExclusiveLock`, never blocking reads or writes), and non-transactional migration execution. Note that `CREATE INDEX CONCURRENTLY` runs in two table-scan phases and must wait for transactions that started before each phase to finish; however, because it holds `ShareUpdateExclusiveLock` rather than `AccessExclusiveLock`, normal `SELECT`, `INSERT`, `UPDATE`, and `DELETE` queries keep flowing without queuing behind it. If an old `idle in transaction` session stalls phase 2, identify and terminate that session rather than letting DDL block traffic.

### Lock Mode Compatibility Summary

| DDL Command | Acquired Lock Mode | Blocks `SELECT`? | Safe with `lock_timeout`? |
| :--- | :--- | :--- | :--- |
| `ALTER TABLE ... ADD COLUMN` | `AccessExclusiveLock` | Yes (while running & waiting in queue) | Yes (`SET lock_timeout = '2s'`) |
| `CREATE INDEX` (standard) | `ShareLock` | No, but blocks `INSERT`/`UPDATE`/`DELETE` | Avoid on live tables |
| `CREATE INDEX CONCURRENTLY` | `ShareUpdateExclusiveLock` | No (reads & writes continue) | Run outside transaction block |

## Verified Fix: Fail-Fast lock_timeout and CONCURRENTLY

Below is the Unified Diff converting a blocking migration into a safe fail-fast `lock_timeout` + `CREATE INDEX CONCURRENTLY` pattern:

```diff
--- a/db/migration/V24__add_orders_index.sql
+++ b/db/migration/V24__add_orders_index.sql
@@ -1,2 +1,3 @@
-/* Unsafe blocking index build inside default transaction */
-CREATE INDEX idx_orders_user_created ON orders (user_id, created_at);
+SET lock_timeout = '2s';
+/* Run with Flyway executeInTransaction=false */
+CREATE INDEX CONCURRENTLY IF NOT EXISTS idx_orders_user_created ON orders (user_id, created_at);
```

## Verification via CLI (`psql`, `pg_locks`, `pg_stat_activity`)

Before and during migrations, inspect active lock chains in `pg_stat_activity` and `pg_locks`, and confirm the concurrent index is `valid` (`indisvalid = true`) via `psql` and `curl` health checks:

```bash
# 1. Inspect any blocked sessions and blocking PIDs in real time
psql "$DATABASE_URL" -c "SELECT pid, state, wait_event_type, wait_event, pg_blocking_pids(pid) AS blocked_by, left(query, 80) FROM pg_stat_activity WHERE cardinality(pg_blocking_pids(pid)) > 0;"

# 2. Verify concurrent index completed cleanly (indisvalid must be true)
psql "$DATABASE_URL" -c "SELECT indexrelid::regclass, indisvalid, indisready FROM pg_index WHERE indexrelid = 'idx_orders_user_created'::regclass;"

# 3. Confirm API health endpoint remains 200 OK throughout migration
curl -s -o /dev/null -w "%{http_code}\n" https://api.internal/healthz
```

## When NOT to Use `CREATE INDEX CONCURRENTLY` Blindly (Trade-offs)

- **Inside transactional migrations**: Flyway/Liquibase run migrations inside a transaction by default, causing `CREATE INDEX CONCURRENTLY` to fail outright. Explicitly disable transactional wrapping for that migration file.
- **Silent `INVALID` indexes after failure**: If a concurrent build hits a duplicate unique key or gets cancelled mid-flight, PostgreSQL leaves an `INVALID` index (`indisvalid = false`) that still slows writes without helping reads—always check `pg_index` and clean up with `DROP INDEX CONCURRENTLY`.
- **Two-phase wall-clock time**: `CONCURRENTLY` trades zero blocking for longer total build duration and extra CPU/I/O across two full table scans. On empty or brand-new tables, standard `CREATE INDEX` is faster and simpler.

> Reference: [PostgreSQL Official Docs - Explicit Locking (Lock Modes & Queues)](https://www.postgresql.org/docs/current/explicit-locking.html) and [CREATE INDEX CONCURRENTLY Official Spec](https://www.postgresql.org/docs/current/sql-createindex.html) (2026-12-23 verified)
