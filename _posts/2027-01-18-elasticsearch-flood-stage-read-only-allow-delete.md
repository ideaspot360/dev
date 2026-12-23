---
layout: post
title: "Fixing Elasticsearch FORBIDDEN/12 flood_stage Read-Only Blocks"
date: 2027-01-18 10:21:08 +0900
categories: ["Database & Storage"]
category: "Database & Storage"
tags: ["elasticsearch", "troubleshooting", "disk-watermark", "flood-stage", "observability"]
pair_id: pair_20270118
verification_date: "2026-12-23"
fact_check_sources:
  - "https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-cluster.html#disk-based-shard-allocation"
  - "https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-blocks.html"
description: "Why freeing disk space alone fails to clear FORBIDDEN/12 index read-only blocks in Elasticsearch, and how to recover safely with _settings and byte-based watermarks."
---

When an Elasticsearch data node crosses its disk flood-stage watermark (`95%` by default), every index with a shard on that node is locked into read-only-allow-delete mode. Even worse, simply deleting files on the host or deleting individual documents often leaves the cluster stuck in write-rejection mode until you reclaim whole segments/indices and explicitly reset `index.blocks.read_only_allow_delete`.

## Raw Error Signature

In production ingestion pipelines (Logstash, Fluent Bit, or application bulk indexers), the failure surfaces immediately with HTTP `403 Forbidden`:

```text
[2027-01-18T01:12:44,812][WARN ][o.e.c.r.a.DiskThresholdMonitor] [es-data-03] flood stage disk watermark [95%] exceeded on [k8s-es-data-03][/usr/share/elasticsearch/data] free: 41.2gb[4.1%], all indices on this node will be marked read-only
org.elasticsearch.cluster.block.ClusterBlockException: blocked by: [FORBIDDEN/12/index read-only / allow delete (api)];
    at org.elasticsearch.cluster.block.ClusterBlocks.indexBlockedException(ClusterBlocks.java:183)
    at org.elasticsearch.action.bulk.TransportBulkAction$1.onResponse(TransportBulkAction.java:214)
```

![Elasticsearch Disk Watermark and FORBIDDEN/12 Recovery Flow](/assets/images/es-flood-stage-readonly-diagram.png)

## Root Cause: Three-Tier Disk Watermarks & Sticky Index Metadata

Elasticsearch's `DiskThresholdMonitor` enforces three progressive thresholds across data nodes:

| Watermark Setting | Default | Cluster Behavior |
| :--- | :--- | :--- |
| `cluster.routing.allocation.disk.watermark.low` | `85%` | Stops allocating **new** shards to the node; existing shards continue accepting writes. |
| `cluster.routing.allocation.disk.watermark.high` | `90%` | Actively **relocates** existing shards away from the node to healthier data nodes. |
| `cluster.routing.allocation.disk.watermark.flood_stage` | `95%` | Sets `index.blocks.read_only_allow_delete: "true"` on all indices with shards on that node (`FORBIDDEN/12`). |

Two mechanics trap engineers during an outage:

1. **Tombstone Trap (`_delete_by_query`)**: Deleting individual documents marks them as deleted in `.liv` bitsets rather than freeing OS disk blocks immediately. Disk usage stays above `95%` (or temporarily spikes during Lucene segment merges).
2. **Version-Dependent Auto-Release (`7.4` vs `8.x`/`9.x`)**: In **Elasticsearch 8.x and 9.x** (and later 7.x releases), the flood-stage `read_only_allow_delete` block is automatically released once disk usage drops below the `high` watermark (`90%`). However, in **Elasticsearch 7.4 and earlier**—or whenever nodes remain above the `high` watermark—the block stays stuck until you explicitly reset `index.blocks.read_only_allow_delete` via `_settings`. On multi-TB volumes, `5%` free can still equal `400 GB`, triggering premature locks.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Running `_delete_by_query` on a `96%`-full node or restarting the Elasticsearch process. Restarting does not clear persisted index settings (`read_only_allow_delete: "true"`), and `_delete_by_query` generates extra transaction logs and merge pressure that can push the node to `100%` disk full.
* **Production Fix**: Delete entire obsolete time-series indices (or expand the underlying PVC/EBS volume) so free space drops comfortably below `90%`, explicitly clear `index.blocks.read_only_allow_delete` via `PUT /_all/_settings`, and switch percentage watermarks to absolute byte thresholds on large disks.

## Step-by-Step Recovery & Verification

First, inspect node disk allocation and identify which indices hold the `read_only_allow_delete` block:

```bash
curl -s "http://localhost:9200/_cat/allocation?v&s=disk.percent:desc"
curl -s "http://localhost:9200/_all/_settings/index.blocks.read_only_allow_delete?pretty"
```

Delete obsolete whole indices (which immediately unlinks Lucene segment files on the filesystem) rather than individual documents:

```bash
curl -s -X DELETE "http://localhost:9200/app-logs-2026.10.*"
```

Once `_cat/allocation?v` confirms disk usage is below the high watermark (`90%`), clear the sticky read-only block across all indices (or target a specific index):

```bash
curl -s -X PUT "http://localhost:9200/_all/_settings" \
  -H "Content-Type: application/json" \
  -d '{
    "index.blocks.read_only_allow_delete": null
  }'
```

To prevent false-positive `95%` locks on multi-terabyte NVMe/EBS volumes (e.g., `8 TB` where `5%` is still `400 GB`), update `elasticsearch.yml` (or cluster persistent settings) from default percentages to explicit byte-based thresholds:

```diff
--- a/config/elasticsearch.yml
+++ b/config/elasticsearch.yml
@@ -18,6 +18,6 @@
 cluster.name: prod-log-cluster
 node.name: es-data-03
 path.data: /usr/share/elasticsearch/data
-cluster.routing.allocation.disk.watermark.low: 85%
-cluster.routing.allocation.disk.watermark.high: 90%
-cluster.routing.allocation.disk.watermark.flood_stage: 95%
+cluster.routing.allocation.disk.watermark.low: 300gb
+cluster.routing.allocation.disk.watermark.high: 200gb
+cluster.routing.allocation.disk.watermark.flood_stage: 100gb
```

Note that `low`, `high`, and `flood_stage` must be strictly descending when expressed as free-space byte thresholds (`300gb` > `200gb` > `100gb`), whereas percentage thresholds represent used-disk percentages (`85%` < `90%` < `95%`). Mixing percentage and byte units across the three watermarks is rejected by Elasticsearch cluster validation. You can apply the same setting dynamically without a rolling restart via the Cluster Update Settings API:

```bash
curl -s -X PUT "http://localhost:9200/_cluster/settings" \
  -H "Content-Type: application/json" \
  -d '{
    "persistent": {
      "cluster.routing.allocation.disk.watermark.low": "300gb",
      "cluster.routing.allocation.disk.watermark.high": "200gb",
      "cluster.routing.allocation.disk.watermark.flood_stage": "100gb"
    }
  }'
```

Finally, verify write readiness with a test document index (`POST /app-logs-test/_doc`) and confirm `read_only_allow_delete` is absent from `_all/_settings`. Monitor node disk headroom continuously in Prometheus (`elasticsearch_exporter`) before nodes approach `flood_stage`:

```promql
100 * (
  1 - (
    sum by (node) (elasticsearch_filesystem_data_available_bytes)
    /
    sum by (node) (elasticsearch_filesystem_data_size_bytes)
  )
)
```

Alerting at `82%` (ahead of the `85%` low watermark) gives ILM (Index Lifecycle Management) rollover and volume expansion enough lead time before `FORBIDDEN/12` ever blocks production writes.

## When NOT to Clear `read_only_allow_delete` or Raise Watermarks Blindly (Trade-offs)

- **Before disk usage is genuinely below the `high` watermark**: Clearing the block while a node is still at `94%–98%` full only lets ingestion push the filesystem to `100%`, risking shard corruption and unrecoverable JVM failures—or immediately re-triggering `FORBIDDEN/12`.
- **On nodes with intentional administrative read-only blocks**: Avoid blindly running `PUT /_all/_settings` with `read_only_allow_delete: null` if certain cold/frozen indices were locked on purpose; target only the affected indices whenever possible.
- **Byte-based watermarks on heterogeneous clusters**: If data nodes have mixed disk sizes (e.g., `500 GB` hot nodes and `8 TB` warm nodes), a cluster-wide `300gb` low watermark can instantly block allocation on smaller nodes; use separate node tiers or percentages on uniform volumes.

## References

* [Elastic Official Docs — Disk-based shard allocation & flood_stage watermark](https://www.elastic.co/guide/en/elasticsearch/reference/current/modules-cluster.html#disk-based-shard-allocation)
* [Elastic Official Docs — Index-level blocks (read_only_allow_delete)](https://www.elastic.co/guide/en/elasticsearch/reference/current/index-modules-blocks.html)
