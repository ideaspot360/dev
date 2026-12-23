---
layout: post
title: "Fixing Redis BGSAVE CoW Memory Spikes and THP Stalls"
date: 2027-01-29 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["redis", "linux", "memory", "fork", "troubleshooting"]
pair_id: pair_20270129
verification_date: "2026-12-23"
fact_check_sources:
  - "https://redis.io/docs/latest/operate/oss_and_stack/management/admin/"
  - "https://redis.io/docs/latest/commands/bgsave/"
description: "Why Redis background persistence (BGSAVE / BGREWRITEAOF) triggers fork ENOMEM errors, sudden RSS spikes, and latency freezes on Linux—and how vm.overcommit_memory=1 and disabling THP fix it."
---

Production Redis instances often run smoothly for weeks, only to suddenly reject background saves with `fork: Cannot allocate memory` or trigger the Linux OOM killer right during a `BGSAVE` or `BGREWRITEAOF` snapshot. Even more puzzling, the instance's `used_memory` may sit safely at `50%` of host RAM while physical memory (`used_memory_rss`) spikes nearly to `100%`. Both failures come from the exact same interaction between **Linux `fork()` Copy-on-Write (CoW) semantics**, **`vm.overcommit_memory`**, and **Transparent Huge Pages (THP)**.

## Raw Error Signature

In `redis-server` logs, the failure surfaces immediately during background RDB or AOF persistence alongside THP startup warnings:

```text
ERROR: Can't save in background: fork: Cannot allocate memory
WARNING Memory overcommit must be enabled! Without it, a background save or replication may fail under low memory condition.
WARNING you have Transparent Huge Pages (THP) support enabled in your kernel. This will create latency and memory usage issues with Redis.
```

![Redis BGSAVE & Linux fork() Copy-on-Write (CoW) Memory Spikes](/assets/images/redis-bgsave-fork-cow-memory-diagram.png)

## Root Cause: Page-Level CoW Amplification and Conservative Overcommit

When Redis triggers `BGSAVE` or `BGREWRITEAOF`, it calls POSIX `fork()` to spawn a child process that writes the snapshot to disk while the parent keeps serving client traffic:

1. **Copy-on-Write (CoW) Memory Growth**: Initially, parent and child share the same physical RAM pages. However, whenever the parent mutates a key during the snapshot window, the Linux kernel copies that entire memory page before applying the write. Under heavy write workloads, CoW can temporarily **double** Redis's physical memory footprint.
2. **Default `vm.overcommit_memory = 0`**: Linux's default heuristic overcommit check conservatively refuses `fork()` if free RAM is smaller than the parent's full memory footprint—even though CoW shares pages initially and will not consume all that RAM immediately.
3. **Transparent Huge Pages (THP) Amplification**: Standard Linux memory pages are **`4 KB`**. THP merges them into **`2 MB`** huge pages. With THP enabled, modifying a single tiny key inside a `2 MB` page forces the kernel to copy **the entire `2 MB` page** instead of `4 KB`—amplifying CoW memory spikes by up to **512x** per touched page and freezing Redis's single-threaded event loop during page copies.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Raising `maxmemory` to `90%` of host RAM or disabling persistence blindly without fixing kernel flags. Leaving zero CoW headroom guarantees OOM kills during heavy writes, while ignoring THP keeps causing multi-second latency spikes on every `BGSAVE`.
* **Production Fix**: Set `vm.overcommit_memory = 1` in `/etc/sysctl.d/`, disable THP (`never` for both `enabled` and `defrag`), and size Redis `maxmemory` with generous RAM headroom (`30%` to `50%` free on write-heavy hosts) so CoW copies never starve the OS.

## Code Diff & Verification

Apply the official Redis kernel tuning parameters in `/etc/sysctl.d/99-redis.conf`:

```diff
--- a/etc/sysctl.d/99-redis.conf
+++ b/etc/sysctl.d/99-redis.conf
@@ -1,2 +1,2 @@
-vm.overcommit_memory = 0
+vm.overcommit_memory = 1
 net.core.somaxconn = 1024
```

Disable Transparent Huge Pages immediately and verify both settings from the CLI (persist the THP commands via a systemd unit or startup script across reboots):

```bash
sudo sysctl --system
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/defrag
sysctl vm.overcommit_memory
cat /sys/kernel/mm/transparent_hugepage/enabled
```

Confirm `sysctl` returns `vm.overcommit_memory = 1` and the THP output highlights `[never]`. Because already-allocated memory pages in a running process may remain backed by THP, schedule a rolling restart (or failover) of `redis-server` after disabling THP so the change takes full effect. You can also check the exact CoW overhead of the last background save directly in Redis with `redis-cli INFO persistence` (inspect `rdb_last_cow_size` and `aof_last_cow_size`).

In Prometheus, track Redis physical RSS memory against dataset memory using standard `redis_exporter` Gauge metrics:

```promql
redis_memory_rss_bytes / redis_memory_used_bytes
```

A healthy fragmentation/overhead ratio stays close to `1.0`–`1.5` during idle periods; sustained spikes above `2.0` during `BGSAVE` indicate heavy write churn colliding with CoW pages or THP still enabled.

## Key Takeaways

1. Always configure **`vm.overcommit_memory = 1`** on production Redis hosts so CoW `fork()` does not fail falsely with `ENOMEM`.
2. Always disable **Transparent Huge Pages (THP)** (`[never]`) to eliminate `2 MB` CoW page-copy amplification and latency spikes.
3. Reserve **30% to 50% RAM headroom** above `maxmemory` for write-heavy workloads, and verify `rdb_last_cow_size` via `redis-cli INFO persistence`.

## When NOT to Run `BGSAVE` on the Primary Node (Trade-offs)

- **Write-heavy primaries near 60%–70% of host RAM**: Even with `vm.overcommit_memory = 1` and THP disabled, heavy mutation rates during `BGSAVE` can still duplicate nearly 100% of active pages and trigger OOM kills. Offload RDB snapshots to a dedicated replica or scale RAM horizontally.
- **Shared multi-tenant Linux hosts running memory-sensitive services**: Disabling THP globally via `/sys/kernel/mm/transparent_hugepage/enabled` may affect co-located JVM or analytical workloads that benefit from huge pages; isolate Redis onto dedicated nodes whenever possible.
- **Ephemeral caches that require zero durability**: If losing cache entries on restart is acceptable, disabling RDB snapshots (`save ""`) avoids `fork()` CoW spikes altogether without risking memory exhaustion.

## References

- [Reference: Redis Official Docs — Administration (overcommit_memory & THP)](https://redis.io/docs/latest/operate/oss_and_stack/management/admin/)
- [Reference: Redis Official Docs — BGSAVE Command](https://redis.io/docs/latest/commands/bgsave/)
