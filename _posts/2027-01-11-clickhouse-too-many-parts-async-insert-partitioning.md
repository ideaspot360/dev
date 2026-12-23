---
pair_id: pair_20270111
layout: post
title: "Fixing ClickHouse TOO_MANY_PARTS (252) with Async Inserts"
date: 2027-01-11 10:23:17 +0900
category: "Database & Storage"
tags: ["ClickHouse", "TOO_MANY_PARTS", "MergeTree", "Database", "Performance", "Architecture"]
verification_date: "2026-12-23"
fact_check_sources: ["https://clickhouse.com/docs/en/operations/settings/merge-tree-settings", "https://clickhouse.com/docs/en/optimize/asynchronous-inserts"]
---

In high-throughput telemetry and event-logging pipelines, ClickHouse `MergeTree` tables can suddenly reject writes with `Code: 252. DB::Exception: Too many parts` (`TOO_MANY_PARTS`) even when CPU and network utilization appear moderate. Because every `INSERT` creates at least one immutable part per touched partition, unbatched micro-inserts or overly granular partition keys overwhelm the background merge threads until ClickHouse enforces its hard admission ceiling.

![ClickHouse TOO_MANY_PARTS Root Cause and Fix](/assets/images/clickhouse-too-many-parts-diagram.png)

## Raw Production Incident Log

During a burst of single-event microservice writes to an `analytics.api_events` `MergeTree` table, ingestion workers began throwing `Code: 252` across multiple shards:

```text
2026-12-16T04:18:22.410Z ERROR [ingest-worker-07] ClickHouseSink :
Code: 252. DB::Exception: Too many parts (3014 with 3014 active) in partition '20261216_8492'.
Merges are processing significantly slower than inserts. (TOO_MANY_PARTS)
  (version 24.8.4.13 (official build))
```

Querying `system.parts` confirmed thousands of tiny 4 KB–16 KB parts accumulating faster than background merges could compact them:

```sql
SELECT
    partition,
    count() AS active_parts,
    sum(rows) AS total_rows,
    formatReadableSize(sum(bytes_on_disk)) AS disk_size
FROM system.parts
WHERE database = 'analytics' AND table = 'api_events' AND active = 1
GROUP BY partition
ORDER BY active_parts DESC
LIMIT 5;
```

## Root Cause: Unbatched Inserts + High-Cardinality Partitioning

ClickHouse enforces three MergeTree guardrails to protect filesystem inodes, ZooKeeper/Keeper metadata, and `SELECT` read amplification:

| MergeTree Setting | Default | Behavior |
| :--- | :--- | :--- |
| `parts_to_delay_insert` | `1000` | Introduces artificial sleep delays on incoming `INSERT`s for that partition |
| `parts_to_throw_insert` | `3000` (historically `300`) | Rejects `INSERT`s into the partition with `Code: 252 (TOO_MANY_PARTS)` |
| `max_parts_in_total` | `100000` | Table-wide cap across all partitions combined |

In this incident, two anti-patterns compounded each other:
1. Services issued individual single-row `INSERT`s at ~400 queries/sec instead of client-side batches of 1,000–100,000 rows.
2. The DDL used `PARTITION BY (toYYYYMMDD(event_time), tenant_id)`. Because ClickHouse **never merges parts across different partitions**, thousands of `(day, tenant_id)` combinations multiplied the part count while starving merge efficiency.

## Wrong Fix vs. Production Fix

Raising `parts_to_throw_insert` to `10000` or `50000` is a dangerous anti-pattern: it temporarily masks the exception while exploding open file descriptors, Keeper metadata, and `SELECT` read latency. When ClickHouse has to merge or scan thousands of tiny uncompacted parts per partition, every `SELECT` query must open and read orders of magnitude more primary index files (`primary.idx`) and column `.bin` streams, saturating disk IOPS and starving the very background merge pool trying to catch up. Even worse, on replicated tables (`ReplicatedMergeTree`), each new part creates additional ZooKeeper/ClickHouse Keeper znodes and replication queue entries, turning a single-shard ingest spike into cluster-wide Keeper latency.

Instead, we fixed the partition granularity to monthly (`toYYYYMM`) and enabled server-side **Asynchronous Inserts** (`async_insert = 1`) with synchronous acknowledgment (`wait_for_async_insert = 1`) so ClickHouse buffers micro-payloads in memory and flushes larger parts once `async_insert_max_data_size` (default 10 MB) or `async_insert_busy_timeout_ms` (default 200 ms) is reached:

```diff
--- a/infra/clickhouse/api_events.sql
+++ b/infra/clickhouse/api_events.sql
@@ -1,12 +1,14 @@
 CREATE TABLE analytics.api_events
 (
     event_time DateTime64(3),
     tenant_id LowCardinality(String),
     endpoint String,
     status_code UInt16
 )
 ENGINE = MergeTree()
-PARTITION BY (toYYYYMMDD(event_time), tenant_id)
+PARTITION BY toYYYYMM(event_time)
 ORDER BY (tenant_id, endpoint, event_time)
-SETTINGS index_granularity = 8192,
-         parts_to_throw_insert = 10000;
+SETTINGS index_granularity = 8192;
+
+-- Ingestion client connection/query settings:
+-- SET async_insert = 1, wait_for_async_insert = 1;
```

For clients that require explicit SQL-level settings per query, or when you cannot rewrite legacy microservices to perform client-side batching of 1,000–100,000 rows immediately, pass the async settings inline:

```sql
INSERT INTO analytics.api_events
SETTINGS async_insert = 1, wait_for_async_insert = 1
VALUES ('2026-12-16 04:25:00.120', 'acme-corp', '/v1/orders', 200);
```

## Verification & Monitoring

After migrating ingestion to `async_insert = 1` with `wait_for_async_insert = 1` and coarse `toYYYYMM(event_time)` partitioning, active parts per partition dropped below 40 and `TOO_MANY_PARTS` errors ceased completely. You can also inspect pending in-memory batches in `system.asynchronous_inserts` and verify active part counts, async insert queue health, and background merge throughput directly via CLI and PromQL:

```bash
clickhouse-client --query "
SELECT partition, count() AS active_parts, sum(rows) AS total_rows
FROM system.parts
WHERE database = 'analytics' AND table = 'api_events' AND active = 1
GROUP BY partition
ORDER BY active_parts DESC
LIMIT 10;
"

curl -s http://localhost:9363/metrics | grep -E "ClickHouseMetrics_PartsActive|ClickHouseProfileEvents_AsyncInsert"
```

```promql
max by (instance, table) (ClickHouseMetrics_PartsActive)
```

```sql
SELECT database, table, elapsed, progress, num_parts
FROM system.merges
ORDER BY elapsed DESC;
```

## When NOT to Rely on `async_insert = 1` Alone (Trade-offs)

- **Bad partition keys still win**: If `PARTITION BY` includes high-cardinality columns like `user_id` or `tenant_id`, even buffered inserts create thousands of tiny unmergeable partitions and still hit `TOO_MANY_PARTS`. Fix the partition key to monthly (`toYYYYMM`) or daily (`toYYYYMMDD`) first.
- **`wait_for_async_insert = 0` durability trade-off**: Disabling acknowledgment returns immediately to the client, but if the ClickHouse node crashes before flushing the in-memory buffer, recent rows are lost silently. Keep `wait_for_async_insert = 1` for financial or critical audit events.
- **High-latency write spikes**: With `wait_for_async_insert = 1`, each client waits up to `async_insert_busy_timeout_ms` (`200 ms` default) until the batch flushes—size client timeouts accordingly.

## References

- [Source: ClickHouse Official Documentation — MergeTree Settings (`parts_to_delay_insert`, `parts_to_throw_insert`, `max_parts_in_total`) and Asynchronous Inserts (`async_insert`, `wait_for_async_insert`)]
