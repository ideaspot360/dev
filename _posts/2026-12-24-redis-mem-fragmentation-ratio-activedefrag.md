---
date: 2026-12-24 10:18:42 +0900
layout: post
title: "Fixing Redis mem_fragmentation_ratio Without Restarting"
category: Database & Storage
tags: [Redis, jemalloc, mem_fragmentation_ratio, activedefrag, Memory Fragmentation, Troubleshooting, DevOps]
pair_id: "pair_20261224"
fact_check_sources:
  - "https://redis.io/docs/latest/commands/info/"
  - "https://redis.io/docs/latest/commands/memory-purge/"
  - "https://redis.io/docs/latest/operate/oss_and_stack/management/optimization/memory-optimization/"
verification_date: "2026-12-23"
---

Production Redis nodes often trigger host-level OS memory alerts even when `used_memory` inside Redis looks completely healthy. You delete millions of expired session keys or flush a temporary cache prefix, expecting RSS to drop immediately—yet `used_memory_rss` remains pinned at `14 GB` while `used_memory` is only `4.5 GB`.

> Reference: Redis Official Docs `INFO memory` and `MEMORY PURGE` (https://redis.io/docs/latest/commands/memory-purge/)

```text
# INFO memory
used_memory:4831838208
used_memory_human:4.50G
used_memory_rss:15032385536
used_memory_rss_human:14.00G
mem_fragmentation_ratio:3.11
mem_allocator:jemalloc-5.3.0

# Kernel OOM log triggered when fragmented RSS hits container memory.max:
kernel: Memory cgroup out of memory: Killed process 4182 (redis-server) total-vm:15182400kB, anon-rss:14680064kB, Error: OOMKilled
```

## 1. Root Cause Analysis: Why `jemalloc` Holds Freed Pages

Redis computes its fragmentation ratio directly from two `INFO memory` counters:

```text
mem_fragmentation_ratio = used_memory_rss / used_memory
```

A healthy production Redis instance stays slightly above `1.0` (typically `1.02` to `1.15`). When `mem_fragmentation_ratio` climbs above `1.5`, Redis is suffering from **external memory fragmentation** inside its default Linux allocator, `jemalloc`. (Conversely, a ratio below `1.0` means the OS is actively swapping Redis pages to disk.)

Why does `jemalloc` keep `14.00 GiB` of physical RAM when Redis only stores `4.50 GiB` of live data?

1. **Scattered variable-size allocations**: When millions of keys of varying lengths are inserted, updated, and deleted, `jemalloc` frees individual slots inside 4 KB / 2 MB memory arenas.
2. **Partially occupied pages cannot be unmapped**: If even a single 64-byte key remains pinned inside a memory page, the OS kernel cannot reclaim that entire page.
3. **Dirty page caching**: `jemalloc` deliberately caches freed pages in thread/arena bins to serve future allocations quickly without expensive `mmap` or `munmap` syscalls. After a massive bulk `DEL` or `TTL` expiration wave, `used_memory` drops sharply while `used_memory_rss` stays flat.

## 2. Why Naive Fixes Fail (Wrong Fix)

When `mem_fragmentation_ratio` crosses `2.5` or `3.0`, two common reactions cause avoidable downtime or fail to solve the problem:

1. **Immediately restarting the Redis primary**: Restarting clears RSS, but forces a cold cache or triggers a full `RDB`/`AOF` reload and replication resynchronization storm across all replicas—spiking application latency.
2. **Lowering `maxmemory` blindly**: `maxmemory` only governs Redis's logical `used_memory` accounting, not `used_memory_rss`. Even if `used_memory` is capped at `4 GiB`, fragmented `jemalloc` arenas can still push `used_memory_rss` over the container or VM memory ceiling and trigger the Linux OOM killer.

## 3. Production Fix: `MEMORY PURGE` and `activedefrag`

When `mem_allocator` is `jemalloc`, Redis provides two online mechanisms to reclaim fragmented physical memory without restarting the server.

### Step 1: Immediate Post-Incident Cleanup (`MEMORY PURGE`)

Run `MEMORY PURGE` to instruct `jemalloc` to release dirty unused pages back to the Linux kernel immediately (note: on non-`jemalloc` builds, this command is a safe `NOOP`):

```bash
redis-cli MEMORY PURGE
redis-cli INFO memory | grep -E "used_memory_human|used_memory_rss_human|mem_fragmentation_ratio|mem_allocator"
```

### Step 2: Continuous Online Compaction (`activedefrag`)

If your workload continuously updates or expires variable-length keys (such as JSON blobs or rate-limiter buckets), `MEMORY PURGE` alone will not consolidate scattered live keys sharing mostly empty pages. Enable Redis **Active Defragmentation** (`activedefrag yes`, introduced in Redis 4.0) so background cycles copy scattered values into contiguous blocks and free the old pages.

```diff
--- a/etc/redis/redis.conf
+++ b/etc/redis/redis.conf
@@ -1,2 +1,6 @@
 maxmemory 8gb
-activedefrag no
+activedefrag yes
+active-defrag-ignore-bytes 100mb
+active-defrag-threshold-lower 10
+active-defrag-threshold-upper 100
+active-defrag-cycle-min 1
```

Apply the configuration live without restarting Redis, and persist it with `CONFIG REWRITE`:

```bash
redis-cli CONFIG SET activedefrag yes
redis-cli CONFIG REWRITE
redis-cli INFO memory | grep -E "mem_fragmentation_ratio|active_defrag_running"
```

Monitor `active_defrag_running` and Redis CPU utilization (`used_cpu_sys`, `used_cpu_user`). Active defragmentation trades a modest amount of single-thread background CPU (`active-defrag-cycle-min 1` up to `active-defrag-cycle-max 25` by default) to keep `mem_fragmentation_ratio` near `1.05`–`1.15` continuously. You can also inspect per-allocator breakdown and confirm OS RSS reduction using `MEMORY STATS` and `ps`:

```bash
redis-cli MEMORY STATS
ps -o pid,rss,vsz,comm -p $(pgrep redis-server)
```

## 4. When NOT to Enable `activedefrag` (Failure Conditions & Trade-offs)

- **Non-`jemalloc` builds or `libc` allocator**: Check `INFO memory` for `mem_allocator`. If Redis was compiled with `libc` malloc, `MEMORY PURGE` is a `NOOP` and `activedefrag` is unavailable.
- **Fragmentation below `1.0` (OS swapping)**: A ratio under `1.0` means physical RAM is exhausted and pages are swapped to disk. Running `activedefrag` in that state adds latency and worsens stalls—fix the host memory shortage first.
- **CPU-saturated primaries**: Active defragmentation runs on Redis's main event loop. On single-core or CPU-pinned instances already above 80% CPU utilization, lower `active-defrag-cycle-max` or schedule `MEMORY PURGE` during off-peak hours.

*(Note: Commands and thresholds follow Redis official `INFO memory`, `MEMORY PURGE`, and memory optimization documentation.)*

## 5. Summary

1. `mem_fragmentation_ratio > 1.5` means `jemalloc` is holding physical pages (`used_memory_rss`) that Redis no longer logically uses (`used_memory`).
2. `mem_fragmentation_ratio < 1.0` indicates dangerous OS disk swapping rather than fragmentation.
3. Use `MEMORY PURGE` for immediate post-deletion cleanup and enable `activedefrag yes` in `redis.conf` for workloads with heavy key churn—avoiding unnecessary Redis restarts.

---

## Related Troubleshooting Guides

- [Fixing Redis OOM: 'command not allowed when used memory > maxmemory' - Eviction Policies and jemalloc Fragmentation](https://dev.ideaspot360.com/database%20&%20storage/2026/11/04/redis-oom-command-not-allowed-maxmemory.html)
- [Fixing PyTorch CUDA OOM: Allocator Memory Fragmentation & max_split_size_mb Tuning](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/23/pytorch-cuda-oom-memory-fragmentation.html)
- [Fixing Redis OOM: maxmemory-policy & Volatile-TTL Eviction Under High Write Loads](https://dev.ideaspot360.com/database%20&%20storage/2026/11/16/redis-ooms-maxmemory-eviction-policy.html)
