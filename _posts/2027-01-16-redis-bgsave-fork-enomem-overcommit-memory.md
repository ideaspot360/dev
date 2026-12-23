---
pair_id: pair_20270116
layout: post
title: "Fixing Redis BGSAVE fork() ENOMEM and MISCONF Errors"
date: 2027-01-16 10:24:11 +0900
category: "Database & Storage"
tags: ["Redis", "Linux", "BGSAVE", "ENOMEM", "Memory", "Database"]
verification_date: "2026-12-23"
fact_check_sources: ["https://redis.io/docs/latest/operate/oss_and_stack/management/admin/", "https://docs.kernel.org/mm/overcommit-accounting.html"]
---

In production Redis deployments on Linux, a sudden outage often starts with `Can't save in background: fork: Cannot allocate memory` followed immediately by `MISCONF Redis is configured to save RDB snapshots, but it is currently not able to persist on disk` blocking every `SET` and `DEL` command. Even when `free -h` shows gigabytes of available memory or swap, the Linux kernel's default memory overcommit heuristic (`vm.overcommit_memory = 0`) rejects `fork()` during `BGSAVE` or replica synchronization. Understanding how Copy-on-Write (`CoW`), Linux overcommit accounting, and Transparent Huge Pages (`THP`) interact lets you fix `MISCONF` permanently without disabling persistence safety.

![Redis BGSAVE fork ENOMEM and vm.overcommit_memory](/assets/images/redis-bgsave-overcommit-memory-diagram.png)

## Raw Production Incident Log

On an Ubuntu 24.04 cache/session node with 16 GiB RAM where Redis used 9.2 GiB (`maxmemory 12gb`), the scheduled RDB snapshot failed and Redis immediately began rejecting all write traffic:

```text
18492:M 18 Dec 2026 02:15:00.114 # Can't save in background: fork: Cannot allocate memory
18492:M 18 Dec 2026 02:15:01.008 * Background saving started by pid 18492
18492:M 18 Dec 2026 02:15:01.009 # fork: Cannot allocate memory
```

At the exact same second, application workers threw `MISCONF` exceptions:

```text
MISCONF Redis is configured to save RDB snapshots, but it is currently not able to persist on disk. Commands that may modify the data set are disabled, because this instance is configured to report errors during writes if RDB snapshotting fails (stop-writes-on-bgsave-error option).
```

## Root Cause: Copy-on-Write `fork()` vs. `vm.overcommit_memory = 0`

When Redis executes `BGSAVE` or initiates a full replica `PSYNC`, it calls the Linux `fork()` syscall to spawn a child process that serializes the in-memory dataset to disk while the parent keeps serving requests. Modern Linux kernels use **Copy-on-Write (CoW)**: parent and child share the exact same physical 4 KiB memory pages until the parent modifies a key.

However, Linux's default `vm.overcommit_memory = 0` heuristic checks whether enough *free unallocated RAM* exists to duplicate the entire 9.2 GiB parent address space in the worst case. With only 6.8 GiB free on a 16 GiB host, the kernel conservatively rejects `fork()` with `ENOMEM`. Because Redis defaults to `stop-writes-on-bgsave-error yes`, any failed `BGSAVE` locks out all mutating commands.

| Kernel / Redis Parameter | Default | Risk / Behavior |
| :--- | :--- | :--- |
| **`vm.overcommit_memory`** | `0` (Heuristic) | Rejects `fork()` with `ENOMEM` when free RAM < Redis RSS |
| **`stop-writes-on-bgsave-error`** | `yes` | Halts all writes (`MISCONF`) whenever `BGSAVE` fails |
| **`transparent_hugepage/enabled`** | `always` / `madvise` | Amplifies CoW memory overhead (2 MiB pages instead of 4 KiB) |

## Wrong Fix vs. Production Fix

Setting `CONFIG SET stop-writes-on-bgsave-error no` (the **Wrong Fix**) only hides the `MISCONF` symptom while RDB persistence silently stops working, risking complete data loss on restart.

Instead, follow the official Redis administration guide: enable optimistic memory overcommit (`vm.overcommit_memory = 1`) permanently via `sysctl`, disable Transparent Huge Pages (`THP`) to prevent 2 MiB CoW page amplification, and keep `maxmemory` sized with headroom (70%–80% of host RAM) alongside swap enabled as an emergency safety net:

```diff
--- a/etc/sysctl.d/99-redis.conf
+++ b/etc/sysctl.d/99-redis.conf
@@ -1,1 +1,2 @@
 net.core.somaxconn = 1024
+vm.overcommit_memory = 1
```

Apply the kernel change immediately without rebooting and disable THP. When Transparent Huge Pages (`THP`) are enabled on Linux, the kernel backs anonymous allocations with 2 MiB huge pages instead of standard 4 KiB pages; during a `BGSAVE` fork, modifying even a single key triggers a 2 MiB CoW page copy instead of a 4 KiB copy, multiplying memory consumption and tail latency under write load:

```bash
sudo sysctl -w vm.overcommit_memory=1
sudo sysctl --system
echo never | sudo tee /sys/kernel/mm/transparent_hugepage/enabled
```

If Redis runs inside a container or Kubernetes pod, configure `vm.overcommit_memory = 1` on the underlying worker node via a privileged init DaemonSet or node bootstrap script, because `sysctl` memory overcommit is a host-level kernel setting rather than a container-namespaced parameter. Also ensure `maxmemory` in `redis.conf` leaves at least 20%–30% headroom on the host (with swap enabled as a safety net) so genuine CoW page duplication during heavy write bursts never triggers the Linux OOM killer.

## Verification & Monitoring

After applying `vm.overcommit_memory = 1`, trigger a manual `BGSAVE` to confirm `fork()` succeeds without `ENOMEM`, verify the kernel parameter, and monitor `rdb_last_bgsave_status` and `rdb_last_cow_size_bytes` via `redis_exporter`:

```bash
sysctl vm.overcommit_memory
redis-cli BGSAVE
redis-cli INFO persistence | grep -E "rdb_last_bgsave_status|rdb_last_cow_size"
curl -s http://localhost:9121/metrics | grep -E "redis_rdb_last_bgsave_status|redis_rdb_last_cow_size_bytes"
```

```promql
min by (instance) (redis_rdb_last_bgsave_status)
```

```promql
max by (instance) (redis_rdb_last_cow_size_bytes)
```

## When NOT to Enable `vm.overcommit_memory = 1` Blindly (Trade-offs)

- **Strictly memory-isolated multi-tenant hosts without cgroup limits**: With optimistic overcommit, the kernel permits allocations beyond physical RAM + swap, shifting failures from predictable `ENOMEM` at `fork()` time to late OOM kills targeting whichever process has the highest `oom_score_adj`.
- **Under-provisioned hosts with zero swap and >80% Redis RAM usage**: If write bursts rewrite most keys during `BGSAVE`, CoW duplication can still double RSS and trigger the Linux OOM killer regardless of `overcommit_memory = 1`. Size `maxmemory` conservatively (≤70% of RAM for write-heavy workloads) or use a dedicated replica for RDB snapshots.
- **Persistent-less ephemeral caches**: If Redis only holds reconstructible cache keys and you deliberately disable RDB (`save ""`) and AOF, `BGSAVE` never forks; tune `stop-writes-on-bgsave-error` accordingly only after disabling persistence explicitly.

## References

- [Source: Redis Official Documentation — Redis Administration (`vm.overcommit_memory = 1`, Transparent Huge Pages, `BGSAVE` CoW)]
- [Source: Linux Kernel Documentation — Overcommit Accounting (`Documentation/mm/overcommit-accounting.html`)]
