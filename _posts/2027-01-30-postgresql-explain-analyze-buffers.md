---
layout: post
title: "Fixing Slow PostgreSQL Queries with EXPLAIN BUFFERS"
date: 2027-01-30 10:21:08 +0900
categories: ["Database & Storage"]
category: "Database & Storage"
tags: ["postgresql", "explain", "sql", "indexing", "performance"]
pair_id: pair_20270130
verification_date: "2026-12-23"
fact_check_sources:
  - "https://www.postgresql.org/docs/current/using-explain.html"
  - "https://www.postgresql.org/docs/current/indexes-index-only-scans.html"
description: "How to read PostgreSQL EXPLAIN (ANALYZE, BUFFERS) output—shared hit vs shared read 8KB blocks, covering indexes with INCLUDE, and fixing high Heap Fetches via VACUUM."
---

When an API endpoint backed by PostgreSQL suddenly slows from `2ms` to `800ms`, guessing which index to add rarely pays off. Running **`EXPLAIN (ANALYZE, BUFFERS)`** reveals the actual runtime execution plan, exact block-level I/O (`8 KB` pages), and the hidden reason why an `Index Only Scan` may still hit table heap pages thousands of times under MVCC.

## Raw Error Signature

In PostgreSQL slow-query logs (`log_min_duration_statement`), queries degrade into full sequential scans or unexpectedly high `shared read` and `Heap Fetches` counts:

```text
ERROR: canceling statement due to statement timeout
LOG: duration: 812.40 ms  plan:
  Seq Scan on orders  (cost=0.00..94120.00 rows=120 width=48) (actual time=0.04..812.40 rows=120 loops=1)
    Filter: ((user_id = 4821) AND (created_at >= '2027-01-01'::date))
    Rows Removed by Filter: 2948102
    Buffers: shared hit=120 read=48210
```

![PostgreSQL EXPLAIN (ANALYZE, BUFFERS) Slow Query Guide](/assets/images/postgresql-explain-analyze-buffers-diagram.png)

## Root Cause: Missing Covering Indexes and Stale Visibility Maps

PostgreSQL's planner reports block statistics in `8 KB` pages under `BUFFERS`:

1. **`shared hit` vs. `shared read`**: `shared hit` counts `8 KB` blocks found directly in PostgreSQL's `shared_buffers` RAM. `shared read` counts blocks that missed `shared_buffers` and had to be read from OS page cache or physical disk.
2. **Why `Seq Scan` Wins on Bad Indexes**: If no composite index matches `(user_id, created_at)` (or the query selects columns not present in the index), PostgreSQL either performs a full `Seq Scan` (`48,210` block reads above) or incurs random heap lookups for every matched row.
3. **Why `Index Only Scan` Still Shows High `Heap Fetches`**: Because PostgreSQL stores MVCC visibility metadata (`xmin`/`xmax`) in the table heap rather than inside index entries, an `Index Only Scan` must check the **Visibility Map (VM)** for each page. Pages modified recently that are not yet marked `all-visible` force PostgreSQL to visit the heap anyway, inflating `Heap Fetches`.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Creating separate single-column indexes on every column in the `WHERE` clause, or running `EXPLAIN` without `(ANALYZE, BUFFERS)` (which only shows planner estimates, never actual I/O or row-count skew). Blindly adding unused indexes slows every `INSERT`/`UPDATE` and bloats WAL and cache pressure.
* **Production Fix**: Build a targeted composite **covering index** using **`INCLUDE (...)`** for non-filter `SELECT` columns so PostgreSQL can execute an **`Index Only Scan`**, and keep autovacuum healthy (or run `VACUUM ANALYZE`) so Visibility Map bits stay current and drive `Heap Fetches` toward `0`.

## Code Diff & Verification

Replace an incomplete single-column index migration with a composite covering index using `CREATE INDEX CONCURRENTLY` (so production writes are not blocked):

```diff
--- a/migrations/042_orders_idx.sql
+++ b/migrations/042_orders_idx.sql
@@ -1,1 +1,2 @@
-CREATE INDEX idx_orders_user_id ON orders (user_id);
+CREATE INDEX CONCURRENTLY idx_orders_user_created_cov
+  ON orders (user_id, created_at) INCLUDE (status, total);
```

Run `VACUUM ANALYZE` on the table, then verify the actual runtime plan and buffer counts via `psql`:

```bash
psql -c "VACUUM ANALYZE orders;"
psql -c "EXPLAIN (ANALYZE, BUFFERS) SELECT status, total FROM orders WHERE user_id = 4821 AND created_at >= '2027-01-01';"
```

Confirm the plan switches to **`Index Only Scan using idx_orders_user_created_cov`**, `Heap Fetches` drops near **`0`**, and `Buffers: shared hit=...` shrinks from tens of thousands of blocks to single digits. *(Safety note: never run `EXPLAIN ANALYZE` on mutating `UPDATE`/`DELETE` queries in production without wrapping them in `BEGIN; ... ROLLBACK;`.)*

In Prometheus, track overall PostgreSQL buffer cache hit ratio using standard `postgres_exporter` counters:

```promql
sum(rate(pg_stat_database_blks_hit[5m]))
/
clamp_min(sum(rate(pg_stat_database_blks_hit[5m])) + sum(rate(pg_stat_database_blks_read[5m])), 1e-6)
```

## Tuning Autovacuum for High-Churn Tables

On write-heavy order tables where `INSERT` and `UPDATE` operations constantly invalidate Visibility Map bits, default autovacuum thresholds (`autovacuum_vacuum_scale_factor = 0.2`) often run too infrequently to sustain clean `Index Only Scan` performance. Lowering the table-level scale factor to `0.02` or `0.05` via `ALTER TABLE orders SET (autovacuum_vacuum_scale_factor = 0.02);` keeps pages marked `all-visible` promptly so `Heap Fetches` remains near zero between peak traffic windows.

## Key Takeaways

1. Always run **`EXPLAIN (ANALYZE, BUFFERS)`** to inspect actual `8 KB` `shared hit` vs. `shared read` counts instead of relying on planner cost estimates.
2. Use `INCLUDE (...)` covering indexes with `CREATE INDEX CONCURRENTLY` to unlock non-blocking **`Index Only Scan`** plans.
3. If `Heap Fetches` stays high on an `Index Only Scan`, inspect autovacuum lag and update the Visibility Map with `VACUUM ANALYZE`.

## When NOT to Create `INCLUDE` Covering Indexes Blindly (Trade-offs)

- **Write-heavy OLTP tables with tiny read volume**: Every extra column packed into `INCLUDE (...)` enlarges the B-tree leaf pages, increases WAL volume, and forces more index page maintenance on every `INSERT` or non-HOT `UPDATE`.
- **Running `EXPLAIN ANALYZE` on live `UPDATE`/`DELETE` statements**: Unlike plain `EXPLAIN`, `EXPLAIN ANALYZE` actually **executes** the query. Always wrap mutating queries in `BEGIN; ... ROLLBACK;` on staging (never run unguarded destructive analyses on production).
- **Large wide `TEXT`/`JSONB` payloads**: Storing bulky columns inside an `INCLUDE` clause bloats memory usage and can evict hotter indexes from `shared_buffers`.

## References

- [Reference: PostgreSQL Official Docs — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Reference: PostgreSQL Official Docs — Index-Only Scans](https://www.postgresql.org/docs/current/indexes-index-only-scans.html)
