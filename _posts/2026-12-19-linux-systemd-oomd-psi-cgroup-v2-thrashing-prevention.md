---
date: 2026-12-19 11:18:39 +0900
layout: post
title: "Preventing Linux Memory Thrashing Lockups with systemd-oomd and cgroup v2 PSI: Why Swapless Hosts Freeze Before Kernel OOM Fires"
category: Systems & Networking
tags: [Linux, systemd-oomd, PSI, cgroupv2, OOM, MemoryPressure, SRE, Troubleshooting]
pair_id: pair_20261219
fact_check_sources:
  - "https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html"
  - "https://www.freedesktop.org/software/systemd/man/latest/oomd.conf.html"
  - "https://docs.kernel.org/accounting/psi.html"
verification_date: "2026-12-03"
---

On high-density Linux application servers, a runaway memory leak rarely triggers an instant kernel OOM kill. Instead, the host spends several minutes trapped in severe page thrashing—continuously evicting and refaulting executable pages from the page cache—leaving SSH, health checks, and monitoring agents completely unresponsive before the kernel finally kills a single PID. Moving OOM mitigation to userspace via `systemd-oomd`, `cgroup v2`, and Linux Pressure Stall Information (PSI) solves this freeze, provided swap and cgroup memory accounting are configured correctly.

## 1. Raw Error Logs & Incident Symptoms

During a batch-worker memory spike on a swapless Linux node, SSH logins timed out for over 4 minutes before the kernel OOM killer finally intervened:

```text
[ERROR] kernel: [148922.410283] Out of memory: Killed process 29411 (java) total-vm:14820412kB, anon-rss:12910400kB, file-rss:0kB, shmem-rss:0kB
[ERROR] systemd[1]: worker-batch.service: Main process exited, code=killed, status=9/KILL (Failed with result 'oom-kill')
[ERROR] sshd[31002]: fatal: Timeout before authentication for 10.24.8.15 port 51922
```

Checking `/proc/pressure/memory` and `oomctl` immediately after recovery showed why `systemd-oomd` had remained passive during the freeze:

```bash
$ cat /proc/pressure/memory
some avg10=74.20 avg60=58.15 avg300=22.40 total=918244102
full avg10=61.80 avg60=44.90 avg300=16.12 total=642190331

$ oomctl
Dry Run: no
Swap Used Limit: 90.00%
Default Memory Pressure Limit: 60.00%
Default Memory Pressure Duration: 20s
System Context:
        Swap: Used: 0B (0.00%) Total: 0B
Monitored Cgroups:
        (none)
```

## 2. Wrong Fix & Failed Initial Attempt: Disabling Swap and Leaving `DefaultMemoryAccounting` Off

Earlier hardening had disabled swap (`swapoff -a`) under the assumption that "swap hides memory leaks," while leaving `DefaultMemoryAccounting=false` in `/etc/systemd/system.conf`. Without swap, the kernel had no anonymous-page buffer to absorb sudden pressure, so clean file-backed pages (including `sshd` and `systemd` binaries) thrashed violently until RAM hit zero. Worse, without `DefaultMemoryAccounting=true` and `ManagedOOMMemoryPressure=kill`, `systemd-oomd` monitored zero cgroups (`Monitored Cgroups: (none)`).

## 3. Root Cause: cgroup v2 PSI Metrics & `pgscan` Reclaim Target Selection

Per the official `systemd-oomd.service(8)` and Linux Kernel PSI documentation, `systemd-oomd` operates proactively in userspace using unified `cgroup v2` hierarchies and kernel PSI stall counters.

> Source: [systemd-oomd.service(8) Manual](https://www.freedesktop.org/software/systemd/man/latest/systemd-oomd.service.html) & [Linux Kernel PSI Documentation](https://docs.kernel.org/accounting/psi.html)

![Linux systemd-oomd & cgroup v2 PSI vs Kernel OOM Killer](/assets/images/diagram_systemd_oomd_psi_cgroup_v2.png)

1. **PSI `some` vs `full` Windows**: Kernel PSI tracks the percentage of wall-clock time where *some* tasks or *all* (`full`) tasks in a cgroup are stalled waiting on memory (`avg10`, `avg60`, `avg300` in `memory.pressure`).
2. **Why Swap Is Strongly Recommended**: Swap gives `systemd-oomd` a crucial time window to observe rising `memory.pressure` over `DefaultMemoryPressureDurationSec` (e.g., `20s`) before the system locks up completely.
3. **Leaf Cgroup & `pgscan` Selection**: When a monitored unit breaches `ManagedOOMMemoryPressureLimit`, `systemd-oomd` inspects eligible descendant leaf cgroups (or cgroups with `memory.oom.group=1`), selects the candidate experiencing the highest reclaim activity (`pgscan`), and sends `SIGKILL` to every process in that cgroup.

## 4. Production Remediation (Before / After Diff)

First, provision a modest `4 GiB` swapfile so the kernel has an anonymous-page buffer while PSI rises, and verify `DefaultMemoryAccounting=true` in `/etc/systemd/system.conf`:

```bash
sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile
sudo mkswap /swapfile && sudo swapon /swapfile
```

Next, configure `/etc/systemd/oomd.conf` and attach `ManagedOOMMemoryPressure=kill` to the batch slice:

```diff
--- a/etc/systemd/oomd.conf
+++ b/etc/systemd/oomd.conf
@@ -1,4 +1,4 @@
 [OOM]
-#SwapUsedLimit=90%
-#DefaultMemoryPressureLimit=60%
-#DefaultMemoryPressureDurationSec=20s
+SwapUsedLimit=85%
+DefaultMemoryPressureLimit=50%
+DefaultMemoryPressureDurationSec=20s
```

Add the drop-in for the batch workload slice (`/etc/systemd/system/batch.slice.d/oomd.conf`):

```ini
[Slice]
MemoryAccounting=true
ManagedOOMMemoryPressure=kill
ManagedOOMMemoryPressureLimit=50%
```

## 5. Verification & Prometheus Alerting

Reload systemd, restart `systemd-oomd`, and verify active cgroup monitoring with `oomctl`:

```bash
$ sudo systemctl daemon-reload && sudo systemctl restart systemd-oomd
$ systemctl is-active systemd-oomd && swapon --show

$ oomctl
Dry Run: no
Swap Used Limit: 85.00%
Default Memory Pressure Limit: 50.00%
Default Memory Pressure Duration: 20s
Monitored Cgroups:
        /batch.slice
                Memory Pressure Limit: 50.00%
                Pressure: Avg10: 0.42 Avg60: 0.18 Avg300: 0.09
```

Track host-wide memory stall pressure in Prometheus via `node_exporter` PSI metrics using explicit aggregation:

```promql
# Alert when memory 'full' stall rate exceeds 20% over 5 minutes per instance
sum by (instance) (rate(node_pressure_memory_stalled_seconds_total[5m])) > 0.20
```

Combining cgroup v2 `ManagedOOMMemoryPressure=kill` with a modest swap buffer turns multi-minute thrashing freezes into clean, sub-minute cgroup isolation.

---

## Related Troubleshooting Guides

- [Fixing PyTorch CUDA OOM: Allocator Memory Fragmentation & max_split_size_mb Tuning](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/23/pytorch-cuda-oom-memory-fragmentation.html)
- [Fixing Redis OOM: 'command not allowed when used memory > maxmemory' - Eviction Policies and jemalloc Fragmentation](https://dev.ideaspot360.com/database%20&%20storage/2026/11/04/redis-oom-command-not-allowed-maxmemory.html)
- [JVM Metaspace OutOfMemoryError & ClassLoader Leaks: Why Jacking Up MaxMetaspaceSize Fails and How Native Memory Tracking Fixes It](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/08/jvm-metaspace-oom-classloader-leaks.html)
