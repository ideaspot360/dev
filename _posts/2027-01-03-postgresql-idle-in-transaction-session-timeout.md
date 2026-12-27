---
date: 2027-01-03 10:24:11 +0900
layout: post
title: "Fixing PostgreSQL idle in transaction Locks and Bloat"
category: Database & Storage
tags: [PostgreSQL, idle_in_transaction_session_timeout, Autovacuum, Locks, Bloat, pg_stat_activity, Troubleshooting]
pair_id: "pair_20270103"
fact_check_sources:
  - "https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-IDLE-IN-TRANSACTION-SESSION-TIMEOUT"
  - "https://www.postgresql.org/docs/current/monitoring-stats.html#MONITORING-PG-STAT-ACTIVITY-VIEW"
verification_date: "2026-12-23"
---

A routine `ALTER TABLE orders ADD COLUMN ...` migration hangs indefinitely in PostgreSQL, and within seconds dozens of production `SELECT` and `UPDATE` queries pile up behind it until the entire API stalls. When you inspect `pg_stat_activity`, the blocking PID is not executing a heavy query at all—its state is simply `idle in transaction`, left open for 45 minutes by an application bug or a paused debugger.

> Reference: PostgreSQL Official Docs `idle_in_transaction_session_timeout` (https://www.postgresql.org/docs/current/runtime-config-client.html#GUC-IDLE-IN-TRANSACTION-SESSION-TIMEOUT)

```text
FATAL:  terminating connection due to idle-in-transaction timeout
SQLSTATE: 25P03
ERROR:  canceling statement due to lock timeout (ALTER TABLE orders ADD COLUMN note TEXT;)
```

## 1. Root Cause Analysis: Why Idle Transactions Freeze Both DDL and Autovacuum

By default in PostgreSQL, **`idle_in_transaction_session_timeout` is `0` (disabled)**, meaning a client can hold an open transaction (`BEGIN; ...`) idle forever without executing a single query.

Leaving a transaction open and idle causes two severe production failures simultaneously:

1. **Lock Queue Pile-Ups**: Any `ROW EXCLUSIVE` or `ACCESS SHARE` lock acquired earlier inside that open transaction remains held until `COMMIT` or `ROLLBACK`. When a migration runs `ALTER TABLE` (which requests `ACCESS EXCLUSIVE`), it blocks behind the idle session—and every subsequent `SELECT` or `INSERT` queues behind `ALTER TABLE`, halting the service.
2. **Autovacuum `xmin` Horizon Stagnation (Table Bloat)**: Even if the idle session holds zero row locks, its open snapshot pins PostgreSQL's `backend_xmin` horizon backward in time. **Autovacuum cannot reclaim dead tuples created after that snapshot**, causing dead-tuple bloat and index size to skyrocket on busy tables.
3. **Common Application Culprit (External HTTP Calls Inside `@Transactional`)**: In Spring Boot, Django, or Node.js services, wrapping an external REST API call or slow file upload inside an open DB transaction leaves the PostgreSQL connection sitting `idle in transaction` for the entire network round-trip—or indefinitely if a downstream socket hangs without a client timeout. Moving external I/O outside the transaction boundary eliminates the root leak.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams see an `idle in transaction` session blocking production, two common workarounds fail to prevent recurrence:

1. **Setting only `statement_timeout = '30s'`**: `statement_timeout` only cancels actively running SQL statements. Because an `idle in transaction` session is **not running any statement**, `statement_timeout` never fires on it!
2. **Manually running `pg_terminate_backend(pid)` after every incident**: Killing the PID unblocks today's migration, but without a server-side timeout, the next unhandled exception or forgotten `commit()` in Python/Java ORM code will open another immortal transaction tomorrow.

## 3. Production Fix: Diagnostic Query + `idle_in_transaction_session_timeout`

First, identify long-running idle transactions and their `xmin` age via `pg_stat_activity`:

```sql
SELECT
    pid,
    usename,
    client_addr,
    state,
    age(backend_xmin) AS xmin_age,
    now() - xact_start AS idle_duration,
    query
FROM pg_stat_activity
WHERE state = 'idle in transaction'
  AND now() - xact_start > interval '5 minutes'
ORDER BY xact_start ASC;
```

Next, set `idle_in_transaction_session_timeout` (unit is milliseconds if passed bare, or use `'5min'` / `'10min'`). PostgreSQL documentation recommends applying this per application role or database rather than breaking long-running `pg_dump` or maintenance roles:

```diff
--- a/db/migrations/configure_timeouts.sql
+++ b/db/migrations/configure_timeouts.sql
@@ -1,1 +1,3 @@
 ALTER ROLE app_writer SET lock_timeout = '5s';
+ALTER ROLE app_writer SET idle_in_transaction_session_timeout = '5min';
+ALTER DATABASE prod_db SET idle_in_transaction_session_timeout = '10min';
```

*(Note: When `idle_in_transaction_session_timeout` triggers, PostgreSQL cleanly rolls back the uncommitted transaction and closes the socket with `SQLSTATE 25P03`, freeing all locks and advancing the autovacuum `xmin` horizon.)*

### Verification Commands

Confirm the active role/database settings and verify zero lingering `idle in transaction` sessions or dead-tuple bloat spikes:

```bash
psql -U postgres -d prod_db -c "SHOW idle_in_transaction_session_timeout;"
psql -U postgres -d prod_db -c "SELECT pid, state, usename FROM pg_stat_activity WHERE state = 'idle in transaction';"
psql -U postgres -d prod_db -c "SELECT pid, locktype, mode, granted FROM pg_locks WHERE NOT granted;"
psql -U postgres -d prod_db -c "SELECT relname, n_dead_tup FROM pg_stat_user_tables ORDER BY n_dead_tup DESC LIMIT 5;"
```

Notice that even with PgBouncer `pool_mode = transaction`, an `idle in transaction` session pins its backend PostgreSQL connection until `COMMIT` or `idle_in_transaction_session_timeout` fires—making this timeout essential for pooler stability as well.

## 4. When NOT to Set Aggressive Global Timeouts (Trade-offs)

- **Interactive BI / debugging sessions**: Setting `idle_in_transaction_session_timeout = '10s'` globally in `postgresql.conf` breaks legitimate human SQL troubleshooting and tools that pause briefly between statements inside a transaction. Scope tight timeouts to application roles (`ALTER ROLE app_writer SET ...`).
- **Batch jobs or `pg_dump` backups**: Long-running maintenance roles can sit idle while streaming data out over slow networks. Always exempt backup/migration roles or use a separate timeout profile.
- **Misunderstanding `SQLSTATE 25P03`**: Enabling the timeout stops DB lock pile-ups and bloat, but applications that fail to catch closed-connection errors will return `500` until the underlying unclosed transaction or external HTTP call inside `@Transactional` is fixed.

*(Note: Behavior reflects PostgreSQL official client runtime configuration documentation for `idle_in_transaction_session_timeout`.)*

## 5. Summary

1. `statement_timeout` does **not** protect against `idle in transaction` sessions; `idle_in_transaction_session_timeout` defaults to `0` (disabled).
2. Unclosed transactions both block DDL (`ACCESS EXCLUSIVE` lock queues) and freeze autovacuum's `xmin` horizon, causing severe table bloat.
3. Apply `idle_in_transaction_session_timeout = '5min'` on application roles (`ALTER ROLE ... SET`) and monitor `pg_stat_activity` for `SQLSTATE 25P03` terminations to catch ORM transaction leaks in code.

---

## Related Troubleshooting Guides

- [PostgreSQL Production Emergency: Transaction ID Wraparound and Autovacuum Freeze Starvation](https://dev.ideaspot360.com/database%20&%20storage/2026/11/17/postgresql-vacuum-txid-wraparound-bloat.html)
- [Debugging PostgreSQL Deadlocks: Root Cause, Row-Level Lock Queues & Advisory Locks](https://dev.ideaspot360.com/database%20&%20storage/2026/11/03/postgres-deadlock-troubleshooting.html)
- [PostgreSQL Transaction ID Wraparound & Autovacuum Freezing Failure](https://dev.ideaspot360.com/database%20&%20storage/2026/12/05/postgresql-transaction-id-wraparound-autovacuum-freezing.html)
