---
pair_id: pair_20270114
layout: post
title: "Fixing cgroup v2 memory.high Throttling and PSI Stalls"
date: 2027-01-14 10:22:18 +0900
category: "Systems & Networking"
tags: ["Linux", "cgroups", "PSI", "Memory", "Kubernetes", "Performance"]
verification_date: "2026-12-23"
fact_check_sources: ["https://docs.kernel.org/admin-guide/cgroup-v2.html", "https://docs.kernel.org/accounting/psi.html"]
---

On modern Linux systems running `cgroup v2` and `systemd`, services can suffer severe tail-latency spikes and multi-second freezes while showing zero `OOMKilled` events in `dmesg` or Kubernetes pod statuses. Because `memory.high` acts as a soft memory throttle rather than an OOM trigger, tasks crossing `memory.high` enter synchronous page reclaim and stall silently while `memory.max` remains untouched. Reading `memory.events` alongside Pressure Stall Information (`memory.pressure`) lets you detect reclaim thrashing early and configure safe margins before the OOM killer intervenes.

![Linux cgroup v2 memory.high Throttling vs memory.max OOM](/assets/images/cgroup-v2-memory-high-psi-diagram.png)

## Raw Production Incident Log

During a nightly cache-warmup job on a Linux 6.8 host managed by `systemd`, p99 API latency jumped from 18 ms to 4.6 seconds even though `memory.max` was set to 8 GiB and zero OOM kills occurred. Application logs emitted timeout errors while `systemd` and `cgroup v2` files revealed thousands of `high` boundary events and severe PSI `some`/`full` stalls:

```text
2026-12-17T03:14:22.104Z ERROR [http-nio-8080-exec-12] c.e.a.HealthProbe :
Request processing failed: downstream health check timed out after 4000ms (reclaim stall detected)

$ cat /sys/fs/cgroup/system.slice/api-worker.service/memory.events
low 0
high 18492
max 0
oom 0
oom_kill 0
oom_group_kill 0

$ cat /sys/fs/cgroup/system.slice/api-worker.service/memory.pressure
some avg10=42.18 avg60=31.05 avg300=14.92 total=98421044
full avg10=19.44 avg60=12.80 avg300=5.61 total=41209311
```

`some avg10=42.18` indicates that for 42.18% of the last 10 seconds, at least one thread in the cgroup was blocked waiting for memory reclaim, while `full avg10=19.44` shows that every runnable thread in the unit was simultaneously stalled for nearly 20% of the window.

## Root Cause: `memory.high` Synchronous Reclaim vs. `memory.max`

Linux `cgroup v2` separates memory throttling from hard OOM termination across three core interfaces documented in `Documentation/admin-guide/cgroup-v2.rst`:

| cgroup v2 Interface | Enforcement Behavior | OOM Killer Invoked? |
| :--- | :--- | :--- |
| **`memory.high`** | Puts allocating tasks under heavy synchronous reclaim and throttles execution | **No** (Never invokes OOM killer directly) |
| **`memory.max`** | Hard ceiling; invokes cgroup OOM killer if reclaim fails to free pages | **Yes** (Increments `max` and `oom_kill`) |
| **`memory.pressure`** | Exposes PSI `some` / `full` wall-clock stall percentages (`avg10`, `avg60`, `avg300`) | Read-only / Pollable PSI trigger |

In this incident, `systemd` had `MemoryHigh=4G` and `MemoryMax=8G`. As soon as the worker's working set plus page cache exceeded 4 GiB, every new allocation forced application threads into synchronous reclaim, stalling request handling without ever hitting `MemoryMax=8G`. Because monitoring only alerted on `oom_kill > 0` and raw RSS% against `memory.max`, the incident went undetected by alerts.

## Wrong Fix vs. Production Fix

Disabling `MemoryHigh` completely (`MemoryHigh=infinity`, the **Wrong Fix**) removes early backpressure and lets memory surges hit `memory.max` abruptly, converting gradual throttling into sudden `oom_kill` process terminations. Conversely, setting `MemoryHigh` too low (e.g., 50% of `MemoryMax`) traps normal working-set growth in constant synchronous reclaim.

Instead, align `MemoryHigh` close to `MemoryMax` (for example, 85%–90% of `MemoryMax` when external load-shedding agents or `systemd-oomd` watch PSI), and verify PSI triggers via `memory.pressure`:

```diff
--- a/etc/systemd/system/api-worker.service.d/memory.conf
+++ b/etc/systemd/system/api-worker.service.d/memory.conf
@@ -1,3 +1,5 @@
 [Service]
-MemoryHigh=4G
+MemoryHigh=7G
 MemoryMax=8G
+ManagedOOMMemoryPressure=kill
+ManagedOOMMemoryPressureLimit=60%
```

To allow an external management daemon to lower `memory.high` dynamically without blocking on synchronous reclaim during the write, controllers can open `memory.high` with `O_NONBLOCK`, while observing breaches via `memory.events` or registering a pollable PSI threshold on `memory.pressure` (for example, alerting when `some` stalls exceed 100 ms in a 1-second window). Note that `memory.pressure` averages (`avg10`, `avg60`, `avg300`) report the percentage of wall-clock time spent stalled over 10-second, 60-second, and 300-second intervals, while `total` reports cumulative stall duration in microseconds. Setting `MemoryHigh=7G` below `MemoryMax=8G` gives `systemd-oomd` or an external load-shedding daemon a 1 GiB buffer to evict caches or shed non-critical traffic gracefully before the kernel invokes the destructive cgroup OOM killer.

## Verification & Monitoring

After reloading `systemd` (`systemctl daemon-reload`) and restarting the unit, verify the new cgroup limits, confirm that `memory.events` `high` stops incrementing during normal traffic, and track PSI memory pressure in Prometheus (`node_exporter` / `cadvisor`):

```bash
systemctl daemon-reload
systemctl restart api-worker.service
cat /sys/fs/cgroup/system.slice/api-worker.service/memory.high
cat /sys/fs/cgroup/system.slice/api-worker.service/memory.pressure
```

```promql
max by (id) (rate(container_memory_failures_total{failure_type="pgmajfault"}[5m]))
```

```promql
sum by (instance) (rate(node_pressure_memory_waiting_seconds_total[1m]))
```

## When NOT to Set `MemoryHigh` Too Close or Too Far (Trade-offs)

- **`MemoryHigh` below normal working set**: Setting `MemoryHigh` conservatively (e.g., 50% of `MemoryMax`) traps normal traffic in constant synchronous page reclaim, inflating p99 latency with zero OOM alerts.
- **`MemoryHigh=infinity` on noisy-neighbor hosts**: Removing soft throttling altogether lets a single runaway batch job shoot straight into `memory.max` (`oom_kill`) with no early PSI warning window for `systemd-oomd` or load-shedding agents.
- **Kernel/cgroup v1 compatibility**: `memory.high` and `memory.pressure` (PSI) require Linux `cgroup v2` (and `CONFIG_PSI=y`). On older cgroup v1 nodes, rely on `memory.limit_in_bytes` and runtime limits (`GOMEMLIMIT`, `--max-old-space-size`).

## References

- [Source: Linux Kernel Documentation — Control Group v2 (`Documentation/admin-guide/cgroup-v2.html`) & PSI - Pressure Stall Information (`Documentation/accounting/psi.html`)]
