---
layout: post
title: "Tuning MySQL InnoDB Buffer Pool Size and Hit Ratio"
date: 2027-02-03 10:21:08 +0900
categories: ["Database & Storage"]
category: "Database & Storage"
tags: ["mysql", "innodb", "buffer-pool", "performance", "database"]
pair_id: pair_20270203
verification_date: "2026-12-23"
fact_check_sources:
  - "https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-resize.html"
  - "https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_buffer_pool_size"
description: "Why leaving MySQL 8.0 / 8.4 innodb_buffer_pool_size at its 128MB default causes severe disk I/O thrashing, how to size it safely to 70%-80% of dedicated RAM, and how to measure the real hit ratio."
---

A freshly deployed MySQL 8.0 or 8.4 server with `16 GB` or `64 GB` of RAM often exhibits baffling symptoms under even moderate production load: CPU waits climb (`iowait > 40%`), read latency jumps from `1ms` to `150ms`, and NVMe disk read IOPS pin near saturation—even though the entire hot working set easily fits in memory. The culprit is almost always an untuned **`innodb_buffer_pool_size`**, which **still defaults to just `128 MB`** in both MySQL 8.0 and MySQL 8.4.

## Raw Error Signature

In Linux `iostat`, slow-query logs, and MySQL status metrics, an undersized buffer pool reveals itself as relentless physical disk reads against tiny cached memory:

```text
ERROR: [app-api] Query execution exceeded 5000ms on SELECT * FROM orders WHERE account_id = 10492
[iostat] nvme0n1  r/s=18420  rMB/s=288.4  %iowait=47.2  %util=99.6
[mysql] Innodb_buffer_pool_size = 134217728 (128 MB) | Hit Ratio = 82.4% (expected >= 99%)
```

![MySQL InnoDB Buffer Pool Sizing & Hit Ratio Tuning](/assets/images/mysql-innodb-buffer-pool-tuning-diagram.png)

## Root Cause: Default 128 MB Pool and Latch Contention

1. **Conservative `128 MB` Default**: MySQL ships with `innodb_buffer_pool_size = 128M` solely so it can start safely on laptops, CI containers, and minimal test VMs. On a production server, every query evicts hot B-Tree index pages and reloads them from disk continuously.
2. **Pool Instances (`innodb_buffer_pool_instances`)**: Splitting a large buffer pool into multiple instances reduces mutex/latch contention under high concurrency. Per MySQL documentation, **MySQL 8.0** defaults to `8` instances (when the pool is `>= 1 GB`, otherwise `1`), while **MySQL 8.4 (LTS)** computes the default dynamically based on pool size, chunk size, and logical CPU count (keeping each instance at least **`1 GB`** is the recommended rule of thumb).
3. **Leaving Headroom for OS and Threads**: Allocating `100%` of RAM to the buffer pool risks Linux OOM kills because per-connection buffers, sort buffers, temporary tables, and the OS kernel all require RAM outside the InnoDB pool.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Setting `innodb_buffer_pool_size` to `95%` of host RAM on a shared host (running app + DB together), or setting `innodb_buffer_pool_instances = 64` on a `4 GB` pool. Over-allocating starves the OS and triggers swapping or OOM kills; too many tiny instances fragment free lists and add overhead without benefit.
* **Production Fix**: On a **dedicated database server**, size `innodb_buffer_pool_size` to **`70%`–`80%` of physical RAM** (leaving `20%`–`30%` headroom), or enable `innodb_dedicated_server = ON` so MySQL auto-tunes at startup. Ensure each buffer pool instance owns at least `1 GB` of RAM, and track the hit ratio so hot reads stay at **`99%+`**.

## Code Diff & Verification

Update `/etc/mysql/conf.d/innodb.cnf` for a dedicated `16 GB` MySQL host (`12 GB` = `75%` of RAM, `8` instances = `1.5 GB` each):

```diff
--- a/etc/mysql/conf.d/innodb.cnf
+++ b/etc/mysql/conf.d/innodb.cnf
@@ -1,3 +1,4 @@
 [mysqld]
-innodb_buffer_pool_size = 128M
+innodb_buffer_pool_size = 12G
+innodb_buffer_pool_instances = 8
 innodb_flush_log_at_trx_commit = 1
```

In MySQL 8.0/8.4, `innodb_buffer_pool_size` can even be resized online dynamically (in multiples of `innodb_buffer_pool_chunk_size`, default `128 MB`), though persisting it in `my.cnf` is required across restarts. Verify the live size and hit ratio counters directly via `mysql` CLI:

```bash
mysql -e "SHOW VARIABLES LIKE 'innodb_buffer_pool_%';"
mysql -e "SHOW GLOBAL STATUS LIKE 'Innodb_buffer_pool_read%';"
```

Compute the hit ratio in Prometheus using the standard `mysqld_exporter` global status counters:

```promql
1 - (
  sum by (instance) (rate(mysql_global_status_innodb_buffer_pool_reads[5m]))
  /
  clamp_min(sum by (instance) (rate(mysql_global_status_innodb_buffer_pool_read_requests[5m])), 1e-6)
)
```

*(Note: A sustained drop below `0.99` on an established read-heavy database signals either a working set larger than RAM or unindexed full table scans flooding the buffer pool.)*

## Warm-Up Persistence Across Restarts

After a restart, an empty buffer pool causes temporary cold-cache latency spikes until hot pages reload from disk. Keep `innodb_buffer_pool_dump_at_shutdown = ON` and `innodb_buffer_pool_load_at_startup = ON` (both enabled by default in MySQL 8.0/8.4) so InnoDB records hot page pointers on shutdown and reloads them cleanly at boot.

## Key Takeaways

1. Always scale **`innodb_buffer_pool_size`** up from its `128 MB` default to **`70%`–`80%` of RAM** on dedicated MySQL hosts.
2. Keep each `innodb_buffer_pool_instances` partition at **`>= 1 GB`** to avoid unnecessary fragmentation.
3. Alert when your Prometheus InnoDB buffer pool hit ratio falls below **`99%`**, and inspect `iowait` alongside slow queries before blindly buying larger disks.

## When NOT to Set Buffer Pool to 75%–80% of RAM (Trade-offs)

- **Co-located app + database hosts or small containers**: Allocating 75%–80% of host RAM when a web server, Redis, or heavy cron jobs share the same box starves the OS and triggers swapping or OOM kills. Reserve explicit memory for every co-located process (or keep MySQL at 40%–50% on shared hosts).
- **High-connection OLTP servers with large per-thread buffers**: Hundreds of concurrent connections running complex sorts, joins, or temporary tables allocate memory **outside** the InnoDB buffer pool; size headroom from peak `max_connections` memory usage rather than idle RSS.
- **Masking unindexed full table scans with more RAM**: If a single missing index causes 100 MB/s of sequential churn, enlarging the buffer pool only delays eviction—fix the query plan first.

## References

- [Source: MySQL 8.4 Official Docs — innodb_buffer_pool_size](https://dev.mysql.com/doc/refman/8.4/en/innodb-parameters.html#sysvar_innodb_buffer_pool_size)
- [Source: MySQL 8.4 Official Docs — Configuring InnoDB Buffer Pool Size](https://dev.mysql.com/doc/refman/8.4/en/innodb-buffer-pool-resize.html)
