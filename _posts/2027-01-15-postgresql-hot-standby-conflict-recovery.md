---
pair_id: pair_20270115
layout: post
title: "Fixing PostgreSQL Hot Standby Recovery Conflicts"
date: 2027-01-15 10:19:33 +0900
category: "Database & Storage"
tags: ["PostgreSQL", "Replication", "HotStandby", "VACUUM", "MVCC", "Database"]
verification_date: "2026-12-23"
fact_check_sources: ["https://www.postgresql.org/docs/current/hot-standby.html", "https://www.postgresql.org/docs/current/monitoring-stats.html"]
---

Offloading analytical and reporting queries to a PostgreSQL Hot Standby read replica protects primary OLTP latency, yet long-running `SELECT` queries on the replica frequently abort with `ERROR: canceling statement due to conflict with recovery` (`SQLSTATE 40001`). This happens because the primary server's `VACUUM` removes dead tuple versions that are no longer needed by any active transaction on the primary, unaware that a long-running MVCC snapshot on the standby still needs those rows. Understanding the trade-off between `max_standby_streaming_delay` and `hot_standby_feedback` lets you eliminate unexpected query cancellations without silently causing primary table bloat or runaway replication lag.

![PostgreSQL Hot Standby Conflict and Trade-offs](/assets/images/postgres-hot-standby-conflict-diagram.png)

## Raw Production Incident Log

During a 12-minute financial aggregation query against a PostgreSQL 16 streaming read replica, the reporting job failed repeatedly with `SQLSTATE 40001`:

```text
2026-12-17 08:14:52.310 UTC [48219] ERROR:  canceling statement due to conflict with recovery
2026-12-17 08:14:52.310 UTC [48219] DETAIL:  User query might have needed to see row versions that must be removed.
2026-12-17 08:14:52.310 UTC [48219] STATEMENT:  SELECT account_id, SUM(amount) FROM ledger_entries WHERE created_at >= NOW() - INTERVAL '30 days' GROUP BY account_id;
```

Querying `pg_stat_database_conflicts` on the replica confirmed that `snapshot` conflicts were the exact cause of all aborted statements:

```sql
SELECT datname, confl_tablespace, confl_lock, confl_snapshot, confl_bufferpin, confl_deadlock
FROM pg_stat_database_conflicts
WHERE datname = 'prod_ledger';
```

## Root Cause: Primary `VACUUM` vs. Standby MVCC Snapshots

A PostgreSQL standby continuously replays Write-Ahead Log (WAL) records shipped from the primary. When the primary runs `VACUUM` on `ledger_entries`, it prunes dead row versions that no primary transaction can see and writes that cleanup into WAL. When the standby replays that WAL record, it checks whether any active replica query still holds an MVCC snapshot old enough to need those tuples.

PostgreSQL resolves this conflict using two replica parameters in `postgresql.conf`:

| Parameter | Default | Mechanism | Operational Trade-off |
| :--- | :--- | :--- | :--- |
| **`max_standby_streaming_delay`** | `30s` | Maximum time WAL replay pauses for conflicting standby queries | High values increase **replication lag** and unapplied WAL disk usage |
| **`max_standby_archive_delay`** | `30s` | Same grace period when replaying WAL from archive | Delays archive recovery catch-up |
| **`hot_standby_feedback`** | `off` | Standby reports its oldest active `xmin` to primary so `VACUUM` skips those rows | Long replica queries cause **primary table & index bloat** |
| **`vacuum_defer_cleanup_age`** *(PG <=15 only)* | Removed in PG 16 | Legacy primary cleanup buffer; **removed in PostgreSQL 16** in favor of `hot_standby_feedback` and replication slots | Startup fails if left in PG 16+ `postgresql.conf` |

Because `max_standby_streaming_delay` defaulted to `30s`, any reporting query running longer than 30 seconds while `VACUUM` touched `ledger_entries` was forcibly canceled so WAL replay could proceed.

## Wrong Fix vs. Production Fix

Setting `max_standby_streaming_delay = -1` (unlimited delay, the **Wrong Fix**) stops query cancellations completely, but a single stuck or multi-hour BI query on the replica will freeze WAL replay indefinitely—causing hours of replication lag and serving stale data to every other reader on that replica.

Instead, separate latency-sensitive replica reads from long-running batch analytics, tune `max_standby_streaming_delay` to a bounded ceiling (such as `5min`) on the reporting replica, or enable `hot_standby_feedback = on` strictly on a dedicated analytics replica paired with `statement_timeout` and primary bloat monitoring:

```diff
--- a/etc/postgresql/16/standby/postgresql.conf
+++ b/etc/postgresql/16/standby/postgresql.conf
@@ -1,3 +1,4 @@
 hot_standby = on
-max_standby_streaming_delay = 30s
-hot_standby_feedback = off
+max_standby_streaming_delay = 5min
+hot_standby_feedback = on
+statement_timeout = '10min'
```

In application code, read-only queries targeting replicas should also catch `SQLSTATE 40001` (`serialization_failure` / recovery conflict) and retry with jittered backoff, since replicas inherently mirror a shifting primary state. When `hot_standby_feedback = on` is enabled, keep `statement_timeout` bounded and pair it with dead-tuple monitoring on the primary (`pg_stat_user_tables.n_dead_tup`) so an abandoned analytics session cannot hold back `xmin` indefinitely and trigger table bloat or transaction ID wraparound pressure. Where separating an entire analytics replica is not feasible, note that **`vacuum_defer_cleanup_age` was removed in PostgreSQL 16** (leaving it in `postgresql.conf` prevents startup); rely on `hot_standby_feedback` paired with `statement_timeout` or physical replication slots with `max_slot_wal_keep_size`.

## Verification & Monitoring

After reloading PostgreSQL configuration (`pg_ctl reload` or `SELECT pg_reload_conf();`) on the standby, verify the active settings, confirm `confl_snapshot` stops climbing, and monitor replication lag alongside primary dead tuples via CLI, `postgres_exporter`, and PromQL:

```bash
psql -h replica.internal -U postgres -d prod_ledger -c "SELECT pg_reload_conf();"
psql -h replica.internal -U postgres -d prod_ledger -c "SHOW max_standby_streaming_delay; SHOW hot_standby_feedback;"
curl -s http://localhost:9187/metrics | grep -E "pg_stat_database_conflicts|pg_replication_lag"
```

```promql
sum by (datname) (rate(pg_stat_database_conflicts_confl_snapshot[5m]))
```

```promql
max by (instance) (pg_replication_lag)
```

## When NOT to Enable `hot_standby_feedback = on` Blindly (Trade-offs)

- **Shared OLTP + long BI queries**: Leaving `hot_standby_feedback = on` with an unbounded reporting query pins the primary's `xmin` horizon backward, causing severe primary table/index bloat and autovacuum starvation.
- **Unbounded `max_standby_streaming_delay = -1`**: Setting `-1` prevents query cancellations at the cost of freezing WAL replay indefinitely and serving stale data to every other reader on the replica.
- **Upgrading to PostgreSQL 16+**: Remove any legacy `vacuum_defer_cleanup_age` directive from `postgresql.conf` before upgrading, since PostgreSQL 16 removed the parameter completely.

## References

- [Source: PostgreSQL Official Documentation — Hot Standby (`max_standby_streaming_delay`, `hot_standby_feedback`) & `pg_stat_database_conflicts`]
