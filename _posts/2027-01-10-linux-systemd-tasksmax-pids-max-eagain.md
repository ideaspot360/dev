---
pair_id: pair_20270110
layout: post
title: "Fixing Linux systemd TasksMax and pids.max EAGAIN Errors"
date: 2027-01-10 10:19:44 +0900
category: "Systems & Networking"
tags: ["Linux", "systemd", "cgroups", "TasksMax", "EAGAIN", "Systems"]
verification_date: "2026-12-23"
fact_check_sources: ["https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html", "https://docs.kernel.org/admin-guide/cgroup-v2.html"]
---

On modern Linux distributions using `systemd` and `cgroup v2`, multi-threaded services written in Java, Go, or Python can suddenly fail with `pthread_create failed: Resource temporarily unavailable` (`EAGAIN`) or `unable to create native thread` even when the host still has gigabytes of free RAM and `kernel.pid_max` is nowhere near exhaustion. The bottleneck is almost always the per-unit `TasksMax` ceiling enforced by `systemd` via the cgroup v2 `pids.max` controller, which counts every kernel thread (TID) alongside processes.

![Linux systemd TasksMax and cgroup v2 pids.max Exhaustion](/assets/images/linux_systemd_tasksmax_pids.png)

## Raw Production Incident Log

During a traffic spike on a bare-metal Ubuntu 24.04 node running a JVM batch worker under `systemd`, worker threads failed to spawn and the JVM aborted with `OutOfMemoryError: unable to create native thread` despite 18 GB of free host memory:

```text
2026-12-14T16:12:04.221Z ERROR [pool-2-thread-14] c.e.w.BatchDispatcher :
java.lang.OutOfMemoryError: unable to create native thread: possibly out of memory or process/resource limits reached
  at java.base/java.lang.Thread.start0(Native Method)
  at java.base/java.lang.Thread.start(Thread.java:1526)
kernel: cgroup: fork rejected by pids controller in /system.slice/order-worker.service
```

Notice the kernel log line: `fork rejected by pids controller in /system.slice/order-worker.service`. That single line confirms the failure came from cgroup `pids.max`, not physical RAM exhaustion.

## Root Cause Analysis: `systemd` `TasksMax` Mapping to `pids.max`

Under Linux `cgroup v2`, the `pids` controller enforces a hard ceiling (`pids.max`) on the total number of tasks (processes + OS threads) inside a service slice:

1. **Systemd `DefaultTasksMax`**: `systemd` automatically sets `TasksMax` on every `.service` unit based on `DefaultTasksMax` (historically 15% of `kernel.pid_max` or a fixed cap such as `4096` / `8192` depending on distro and `systemd` version).
2. **Thread Counting in `cgroup v2`**: Every Java thread, Go OS thread (`M`), or Python native worker thread consumes 1 slot in `pids.current`. When `pids.current` reaches `pids.max`, the kernel rejects `clone()` with `-EAGAIN`, increments the `max` counter inside `pids.events`, and surfaces as `pthread_create failed` or `unable to create native thread`.
3. **Why `ulimit -u` Looks Fine**: Checking `ulimit -u` (`RLIMIT_NPROC`) only inspects per-UID process limits, not the per-unit cgroup `pids.max` cap.

## Why Raising Only `kernel.pid_max` or `ulimit -u` Fails (Wrong Fix)

Increasing `/proc/sys/kernel/pid_max` via `sysctl` or raising `LimitNPROC` in a unit file will not clear `fork rejected by pids controller` if `TasksMax` itself remains capped at a lower explicit value or if a service leaks unbounded threads. Worse, setting `TasksMax=infinity` without bounding application thread pools lets a runaway thread leak exhaust the entire host's PID space and lock out SSH recovery.

The resilient fix is two-fold: raise `TasksMax` cleanly via a `systemd` drop-in (`override.conf`) to a safe, explicit ceiling (such as `8192` or `16384`), **and** cap internal application thread pools well below `TasksMax`.

### Diagnostic Signal Matrix

| Layer | File / Command | Healthy State | Exhausted State |
| :--- | :--- | :--- | :--- |
| `systemd` Unit | `systemctl show order-worker -p TasksCurrent -p TasksMax` | `TasksCurrent < TasksMax` | `TasksCurrent == TasksMax` |
| `cgroup v2` | `cat /sys/fs/cgroup/system.slice/order-worker.service/pids.events` | `max 0` | `max > 0` (actively rejecting `clone()`) |
| Kernel `dmesg` | `dmesg -T \| grep "pids controller"` | Empty | `fork rejected by pids controller` |

## Verified Fix: `systemd` Drop-In Override

Below is the Unified Diff adding an explicit `TasksMax=8192` ceiling to `/etc/systemd/system/order-worker.service.d/override.conf` so package upgrades never overwrite the limit:

```diff
--- a/etc/systemd/system/order-worker.service.d/override.conf
+++ b/etc/systemd/system/order-worker.service.d/override.conf
@@ -1,2 +1,4 @@
 [Service]
-LimitNOFILE=65536
+LimitNOFILE=65536
+TasksMax=8192
+Environment="JAVA_TOOL_OPTIONS=-XX:ActiveProcessorCount=8"
```

After saving the drop-in, reload the `systemd` daemon and restart the unit (`systemctl daemon-reload && systemctl restart order-worker`).

## Verification via CLI (`systemctl`, `dmesg`, and `curl`)

Confirm the new `TasksMax` value is active in both `systemd` and the underlying `cgroup v2` `pids.max` file, verify `pids.events` stops incrementing, and check service health via `curl`:

```bash
# 1. Verify systemd applied TasksMax=8192 and check current task count
systemctl show order-worker.service -p TasksCurrent -p TasksMax

# 2. Inspect cgroup v2 pids.max and confirm zero new rejections
cat /sys/fs/cgroup/system.slice/order-worker.service/pids.max
cat /sys/fs/cgroup/system.slice/order-worker.service/pids.events

# 3. Check kernel ring buffer and confirm application health endpoint returns 200
dmesg -T | grep "pids controller" | tail -n 5
curl -s -o /dev/null -w "%{http_code}\n" http://localhost:8080/actuator/health
```

## When NOT to Raise `TasksMax` Blindly (Trade-offs)

- **Genuine thread/goroutine leaks**: Raising `TasksMax` from `4096` to `65536` or `infinity` on a leaking service only delays exhaustion until the entire host PID space (`kernel.pid_max`) runs dry, locking out SSH and cron recovery.
- **Unbounded Java/Python thread pools**: Each JVM OS thread reserves stack memory (`-Xss`, often `1 MiB` virtual / growing RSS). Thousands of extra threads can convert a clean `EAGAIN` failure into a container `OOMKilled` (`Exit Code 137`).
- **Missing `DefaultTasksMax` awareness**: Check both the unit drop-in and `/etc/systemd/system.conf` so host-wide defaults remain predictable across reboots.

> Reference: [systemd.resource-control Official Manual (`TasksMax=`)](https://www.freedesktop.org/software/systemd/man/latest/systemd.resource-control.html) and [Linux Kernel cgroup v2 (`pids` Controller) Official Docs](https://docs.kernel.org/admin-guide/cgroup-v2.html) (2026-12-23 verified)
