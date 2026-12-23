---
pair_id: pair_20270113
layout: post
title: "Fixing Prometheus TSDB Out-of-Order Sample Rejections"
date: 2027-01-13 10:21:11 +0900
category: "Cloud & DevOps"
tags: ["Prometheus", "TSDB", "Observability", "OTLP", "Compaction", "DevOps"]
verification_date: "2026-12-23"
fact_check_sources: ["https://prometheus.io/docs/prometheus/latest/configuration/configuration/", "https://prometheus.io/docs/prometheus/latest/storage/"]
---

In modern push-based observability pipelines—especially when ingesting OpenTelemetry (OTLP) metrics or remote-write batches from edge collectors—Prometheus TSDB can suddenly drop incoming metrics with `out of order sample` or `out of bounds` errors. By default, Prometheus enforces strict monotonic timestamp ordering per time series in its in-memory Head block, rejecting any sample whose timestamp lags behind the latest appended timestamp. Since Prometheus v2.39, `out_of_order_time_window` lets the TSDB ingest late-arriving samples into a dedicated OOO Head structure before vertical compaction merges them cleanly on disk.

![Prometheus TSDB Out-of-Order Ingestion and Compaction](/assets/images/prometheus-ooo-tsdb-diagram.png)

## Raw Production Incident Log

After enabling OTLP push ingestion from regional edge collectors to a central Prometheus 2.53 instance, scrape and remote-write logs began emitting `out of order sample` rejections during brief network jitter:

```text
ts=2026-12-17T06:11:44.918Z caller=scrape.go:1718 level=warn component="scrape manager" scrape_pool=otel-edge-push msg="Error on ingesting out-of-order samples" num_dropped=412
ts=2026-12-17T06:11:44.919Z caller=write_handler.go:114 level=error component=web msg="Out of order sample" err="out of order sample" series="{__name__=\"http_server_duration_ms_count\",region=\"ap-northeast-2\"}"
```

Checking Prometheus's internal TSDB rejection counter confirmed continuous sample loss whenever buffered edge batches arrived 2–10 minutes behind real-time scrapes.

## Root Cause: Append-Only Head Block vs. Skewed Ingestion

Prometheus TSDB's default Head block assumes strictly increasing timestamps per series so chunks can be compressed sequentially with XOR and delta-of-delta encoding. Every active series maintains an append-only chunk in memory backed by a sequential Write-Ahead Log (WAL) on disk. When `out_of_order_time_window` is `0s` (default), any sample with `timestamp < TSDB.MaxTime` (or earlier than the latest appended sample for that specific series) violates the monotonic invariant and is rejected immediately before entering the WAL.

When `out_of_order_time_window` is configured (e.g., `30m`), Prometheus fundamentally alters both its ingestion path and its query/compaction lifecycle:

1. **Isolated OOO Head (`ooo_head`) and WBL**: Incoming out-of-order samples that satisfy `Timestamp >= TSDB.MaxTime - out_of_order_time_window` are written to a separate in-memory OOO Head structure and a dedicated Write-Behind Log (WBL) so sequential in-order chunk encoding remains uncorrupted.
2. **Unified Query-Time Merging**: When a PromQL query executes across the Head block, the TSDB query engine transparently merges samples from both the regular in-order Head chunks and the OOO Head chunks, returning a chronologically sorted series without client-side deduplication.
3. **Overlapping Blocks and Vertical Compaction**: During standard 2-hour Head compaction, OOO chunks spanning historical time windows are flushed to persistent disk blocks that overlap with existing historical blocks. Prometheus TSDB's background compactor then runs **vertical compaction** to merge overlapping blocks into clean, non-overlapping persistent blocks.

| TSDB Component | Default (`0s`) | With `out_of_order_time_window: 30m` |
| :--- | :--- | :--- |
| **Acceptance Condition** | Monotonic per series | `Timestamp >= TSDB.MaxTime - 30m` |
| **In-Memory Buffer** | Standard Head chunks only | Separate **OOO Head** (`ooo_head`) + WBL segments |
| **Disk Compaction** | Non-overlapping 2h blocks | **Vertical Compaction** merges overlapping OOO blocks |
| **Rejection Metric** | `out-of-order` / `out-of-bounds` | Combined into `too-old` when older than window |

## Wrong Fix vs. Production Fix

Setting `out_of_order_time_window: 24h` or `7d` (the **Wrong Fix**) to "never drop anything" forces Prometheus to retain massive OOO Head structures and Write-Behind-Log (WBL) segments in RAM, driving up Head memory consumption and triggering CPU-heavy multi-block vertical compactions on every 2-hour cycle. Long windows also delay disk space reclamation because historical blocks cannot be cleanly compacted until the entire OOO horizon passes, and downstream Thanos sidecars reading local TSDB blocks must support overlapping OOO blocks or risk failing block uploads.

Instead, measure your real pipeline skew (for example, 99th-percentile collector retry delay of 10–15 minutes) and configure the **smallest safe window** under `storage.tsdb` in `prometheus.yml`:

```diff
--- a/etc/prometheus/prometheus.yml
+++ b/etc/prometheus/prometheus.yml
@@ -1,5 +1,9 @@
 global:
   scrape_interval: 15s
+
+storage:
+  tsdb:
+    out_of_order_time_window: 30m
 
 scrape_configs:
   - job_name: 'prometheus'
```

*(Note: `storage.tsdb.out_of_order_time_window` is specified in `prometheus.yml` rather than CLI flags, and Prometheus reloads or restarts cleanly with this block to allocate the OOO Head.)*

## Verification & Monitoring

After applying `out_of_order_time_window: 30m` and reloading Prometheus (`kill -HUP` or `/-/reload`), verify that out-of-order samples are appended rather than dropped, and monitor `too-old` rejections alongside vertical compaction duration:

```bash
promtool check config /etc/prometheus/prometheus.yml
curl -s -X POST http://localhost:9090/-/reload
curl -s http://localhost:9090/metrics | grep -E "prometheus_tsdb_out_of_order_samples_appended_total|prometheus_tsdb_head_samples_appended_total"
```

```promql
sum by (instance) (rate(prometheus_tsdb_out_of_order_samples_appended_total[5m]))
```

```promql
sum by (instance) (rate(prometheus_tsdb_too_old_samples_total[5m]))
```

## When NOT to Enable a Large `out_of_order_time_window` (Trade-offs)

- **Clock skew masquerading as late arrivals**: If one edge node's NTP clock drifts 20 minutes into the past, widening `out_of_order_time_window` hides the broken host clock instead of fixing it. Alert on host clock offset (`chronyc tracking` / `node_timex_offset_seconds`) first.
- **Thanos / Mimir / object-store compatibility**: Vertical compaction creates overlapping blocks inside local TSDB until compacted. Verify downstream block uploaders and query-frontends support overlapping blocks before enabling wide windows.
- **Memory and compaction CPU spikes**: Very large windows (hours to days) bloat the in-memory `ooo_head` and WBL segments on disk—start with the smallest window covering p99 collector retry delay (typically `10m`–`30m`).

## References

- [Source: Prometheus Official Documentation — Configuration (`storage.tsdb.out_of_order_time_window`) and TSDB Storage / Vertical Compaction]
