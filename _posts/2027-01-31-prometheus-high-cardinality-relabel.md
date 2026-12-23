---
layout: post
title: "Fixing Prometheus High Cardinality and TSDB OOMKills"
date: 2027-01-31 10:21:08 +0900
categories: ["Cloud & DevOps"]
category: "Cloud & DevOps"
tags: ["prometheus", "monitoring", "tsdb", "cardinality", "devops"]
pair_id: pair_20270131
verification_date: "2026-12-23"
fact_check_sources:
  - "https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs"
description: "Why unbounded Prometheus labels cause TSDB head series explosions and OOMKills, and how to stop ingestion bloat immediately with metric_relabel_configs."
---

Prometheus stores every unique combination of a metric name and its label key-value pairs as a distinct active **time series** inside its in-memory TSDB head block. When a single microservice accidentally emits an unbounded label—such as `user_id`, `client_ip`, `request_id`, or raw unnormalized URL paths containing UUIDs—`prometheus_tsdb_head_series` skyrockets, PromQL queries time out, and the Prometheus server crashes repeatedly with `OOMKilled` (Exit Code `137`).

## Raw Error Signature

In Prometheus pod logs and container events, high-cardinality explosions surface as rising TSDB head memory usage followed by abrupt OOM termination:

```text
ERROR: tsdb head compaction failed: out of memory allocating 512MB chunk
[prometheus] level=warn component=tsdb msg="Head series exceeded memory budget" head_series=14820941
[kubelet] Container prometheus terminated: reason=OOMKilled exitCode=137
```

![Prometheus High Cardinality & TSDB Head Series Mitigation](/assets/images/prometheus-high-cardinality-relabel-diagram.png)

## Root Cause: Unbounded Labels and Post-Scrape Ingestion

Prometheus indexes every label set in RAM for fast inverted-index lookups:

1. **Multiplicative Series Explosion**: A histogram with `10` buckets, `5` HTTP status codes, and `4` methods yields `200` series per pod. Adding an unbounded `user_id` label with `50,000` daily users turns that single metric into **`10,000,000` active series**—consuming gigabytes of heap and WAL space within hours.
2. **Confusing `relabel_configs` vs. `metric_relabel_configs`**: Operators often try to drop noisy metrics inside `relabel_configs`, which runs **before** scraping and only sees target discovery metadata (`__meta_*`). Dropping individual scraped samples requires **`metric_relabel_configs`**, which executes post-scrape right before TSDB ingestion.
3. **Collision Risk with `labeldrop`**: Stripping a label via `action: labeldrop` merges series that previously differed only by that label. For counters or gauges where unique identity still depends on another label, collisions produce duplicate sample errors or distorted aggregations unless the remaining label set stays unique.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Continuously scaling Prometheus memory from `16 GiB` to `64 GiB` or lowering retention days without removing the offending label. Even a 2-hour TSDB head block still holds every active series in RAM, so unbounded labels inevitably exhaust any fixed memory ceiling.
* **Production Fix**: Immediately stop the bleeding at scrape time with **`metric_relabel_configs`** (`action: drop` for disposable noisy metrics, or `action: labeldrop` for specific unbounded labels), verify the top offenders via Prometheus's built-in TSDB Status UI, and then permanently remove the unbounded label at the application instrumentation layer so Prometheus stops paying regex evaluation CPU on every scraped sample.

## Code Diff & Verification

Add a `metric_relabel_configs` block to the offending scrape job in `prometheus.yml` to drop high-cardinality trace histogram buckets and strip unbounded labels prior to ingestion:

```diff
--- a/etc/prometheus/prometheus.yml
+++ b/etc/prometheus/prometheus.yml
@@ -12,3 +12,9 @@
   - job_name: 'api-service'
     static_configs:
       - targets: ['api:8080']
+    metric_relabel_configs:
+      - source_labels: [__name__]
+        regex: 'http_request_trace_duration_seconds_bucket.*'
+        action: drop
+      - regex: '(user_id|client_ip|request_id)'
+        action: labeldrop
```

*(Note: Per official Prometheus documentation, `metric_relabel_configs` does not apply to automatically generated internal series such as `up`.)*

Validate the configuration, trigger a reload, and inspect both `prometheus_tsdb_head_series` and the top metric names by series count directly from the CLI:

```bash
promtool check config /etc/prometheus/prometheus.yml
curl -s -X POST "http://127.0.0.1:9090/-/reload"
curl -s "http://127.0.0.1:9090/api/v1/query?query=topk(10,count+by+(__name__)({__name__=~'.%2B'}))"
```

In Prometheus, alert on sustained head series growth using the built-in Gauge metric:

```promql
prometheus_tsdb_head_series
```

After reloading the config and waiting for the next TSDB head compaction cycle, `prometheus_tsdb_head_series` and resident memory drop sharply back to baseline.

## Preventing Regressions with `labelkeep` and `sample_limit`

Emergency `metric_relabel_configs` rules stop active bleeding, but keeping a long blocklist of dropped labels is fragile because the next deploy can introduce a new unbounded key. Two additional safeguards prevent repeat incidents:

1. **Allowlist with `action: labelkeep`**: On noisy third-party exporters where you only alert on a few stable dimensions, keep only approved labels (for example, `regex: '(__name__|job|instance|status|method)'`).
2. **Per-Job `sample_limit`**: Set `sample_limit` on each `scrape_configs` job (for example, `sample_limit: 10000`). If a buggy release suddenly multiplies a target's series count past that ceiling, Prometheus fails that single scrape rather than sacrificing the entire TSDB server to an OOM crash.

## Key Takeaways

1. Never put unbounded values (`user_id`, `client_ip`, `request_id`, raw UUID paths) in Prometheus labels.
2. Use **`metric_relabel_configs`** (not `relabel_configs`) as an emergency pre-ingestion shield while fixing instrumentation at the source.
3. Monitor **`prometheus_tsdb_head_series`** continuously and validate every YAML change with `promtool check config` before reloading.

## When NOT to Rely on `action: labeldrop` Alone (Trade-offs)

- **Stripping identifying labels on active counters or gauges**: Dropping a label that distinguishes two live series merges them into duplicate timestamps, causing silent sample drops (`out of order` or duplicate sample errors) and corrupting `rate()` calculations.
- **Treating `metric_relabel_configs` as a permanent fix**: Post-scrape relabeling still forces Prometheus to allocate HTTP response buffers and burn regex CPU on every scrape interval; always remove the unbounded label at the application instrumentation source too.
- **Dropping internal metrics**: Remember that `metric_relabel_configs` does not apply to automatically generated series such as `up`—fix scrape fan-out at the target discovery layer instead.

## References

- [Source: Prometheus Official Docs — metric_relabel_configs](https://prometheus.io/docs/prometheus/latest/configuration/configuration/#metric_relabel_configs)
