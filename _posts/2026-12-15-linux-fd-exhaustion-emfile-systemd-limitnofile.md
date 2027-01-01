---
date: 2026-12-15 11:18:21 +0900
layout: post
title: "Resolving Linux Too Many Open Files (EMFILE & ENFILE): Tuning fs.nr_open, fs.file-max, and systemd LimitNOFILE in Production"
category: Systems & Networking
tags: [Linux, Kernel, systemd, Nginx, DevOps, sysctl, Performance, Troubleshooting]
pair_id: pair_20261215
fact_check_sources:
  - "https://www.kernel.org/doc/html/latest/admin-guide/sysctl/fs.html"
  - "https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html"
verification_date: "2026-12-02"
---

High-concurrency reverse proxies, API gateways, and JVM microservices running on Linux frequently fail under sudden connection spikes with `Too many open files` (`errno 24: EMFILE`) or `File table overflow` (`errno 23: ENFILE`), even when CPU and memory utilization remain below 30%. Operators often update `/etc/security/limits.conf` and verify `ulimit -n` inside an SSH session, yet the production daemon continues dropping connections at exactly `1024` or `4096` descriptors. This post-mortem dissects the three-tier Linux file descriptor hierarchy (`LimitNOFILE`, `fs.nr_open`, and `fs.file-max`), explains why `systemd` ignores PAM session limits, and documents a verified production remediation runbook.

## 1. Raw Error Logs & Incident Symptoms

During a peak traffic surge on a fleet of Nginx ingress proxies fronting an upstream Java service mesh, external clients began receiving HTTP `502 Bad Gateway` and `503 Service Unavailable` responses. Inspecting the edge proxy and application logs revealed immediate descriptor exhaustion rather than upstream latency:

```text
2026/12/01 14:12:08 [alert] 18422#18422: *9182041 socket() failed (24: Too many open files) while connecting to upstream, client: 10.24.18.92, server: api.internal.prod
2026/12/01 14:12:08 [crit] 18422#18422: accept4() failed (24: Too many open files)
2026/12/01 14:12:09 [error] 18422#18422: *9182104 open() "/var/log/nginx/access.log" failed (24: Too many open files)
```

Simultaneously, an upstream Netty/JVM worker node logged:

```text
java.io.IOException: Too many open files
    at java.base/sun.nio.ch.Net.socket0(Native Method)
    at java.base/sun.nio.ch.ServerSocketChannelImpl.accept0(Native Method)
    at io.netty.channel.epoll.AbstractEpollServerChannel$EpollServerSocketUnsafe.epollInReady(AbstractEpollServerChannel.java:114)
```

When an engineer logged in via SSH and ran `ulimit -n`, the shell returned `65535`. However, inspecting the live `nginx` worker process via `/proc` exposed the actual bottleneck:

```bash
$ pgrep -f "nginx: worker" | head -n 1
18422
$ cat /proc/18422/limits | grep "Max open files"
Max open files            1024                 4096                 files
```

Every incoming TCP socket and every proxied upstream socket consumes one file descriptor. With `worker_connections 16384` configured in Nginx, each worker was still hard-capped by the kernel soft limit at `1024` descriptors (`worker_rlimit_nofile` was unset)—exhausting all available slots at ~500 concurrent proxied connections.

## 2. Wrong Fix & Failed Initial Attempt: Why `/etc/security/limits.conf` Did Not Work

Our first remediation attempt followed the traditional Linux runbook: we added `* soft nofile 65535` and `* hard nofile 65535` to `/etc/security/limits.conf`, reconnected via SSH, and confirmed `ulimit -n` returned `65535`. However, after restarting Nginx, the exact same `24: Too many open files` errors immediately resumed during the next traffic spike because `systemd` services bypass `pam_limits.so` completely.

## 3. Root Cause: The Three-Tier Linux FD Hierarchy & systemd Context Split

Per the official Linux Kernel `sysctl/fs` documentation and `systemd.exec(5)` specification, file descriptor allocation is governed by a strict hierarchical chain:

> Source: [Linux Kernel Documentation - sysctl/fs](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/fs.html) & [systemd.exec(5)](https://www.freedesktop.org/software/systemd/man/latest/systemd.exec.html)

```text
Process Limit (ulimit -n / LimitNOFILE)  <=  fs.nr_open  <=  fs.file-max
```

![Linux File Descriptor Hierarchy: EMFILE vs ENFILE](/assets/images/diagram_linux_fd_hierarchy_emfile.png)

### Why `/etc/security/limits.conf` Failed to Apply
1. **PAM vs. PID 1 (`systemd`)**: `/etc/security/limits.conf` is enforced by `pam_limits.so` exclusively during interactive login sessions (such as SSH or `su`). Services started by `systemd` (PID 1) do not pass through PAM authentication. Instead, they inherit `DefaultLimitNOFILE` from `/etc/systemd/system.conf` or the unit-specific `LimitNOFILE` directive (as documented in `systemd.exec(5)`).
2. **`EMFILE` (errno 24) vs. `ENFILE` (errno 23)**:
   * `EMFILE` occurs when a single process exceeds its `RLIMIT_NOFILE` limit (`Max open files` in `/proc/<PID>/limits`).
   * `ENFILE` occurs when the sum of all open file descriptors across the entire Linux host hits `fs.file-max` (`/proc/sys/fs/file-nr`).
3. **The `fs.nr_open` Hard Ceiling**: Raising `LimitNOFILE` above `/proc/sys/fs/nr_open` (default `1048576` on modern kernels, per Linux Kernel `admin-guide/sysctl/fs.rst`) causes `systemd` to silently clamp the limit or fail to set `RLIMIT_NOFILE` at service startup.

## 4. Production Remediation (Before / After Diff)

To raise the ceiling cleanly across all three layers without breaking kernel invariants, both kernel `sysctl` parameters and the `systemd` unit drop-in override must be updated in order.

### Step 1: Kernel Sysctl Configuration (`/etc/sysctl.d/99-fd-tuning.conf`)

```diff
--- a/etc/sysctl.d/99-fd-tuning.conf
+++ b/etc/sysctl.d/99-fd-tuning.conf
@@ -1,1 +1,4 @@
-# Default OS limits
+# Increase kernel global FD table and per-process ceiling
+# Reference: Linux Kernel Documentation (admin-guide/sysctl/fs.html)
+fs.file-max = 2097152
+fs.nr_open = 2097152
```

Apply immediately and verify:

```bash
sudo sysctl --system
cat /proc/sys/fs/file-nr
# Output: 14208   0   2097152
```

### Step 2: systemd Service Override (`systemctl edit nginx`)

```diff
--- a/etc/systemd/system/nginx.service.d/override.conf
+++ b/etc/systemd/system/nginx.service.d/override.conf
@@ -0,0 +1,4 @@
+[Service]
+# Override default 1024/4096 soft/hard NOFILE inherited from PID 1
+# Reference: freedesktop.org systemd.exec(5)
+LimitNOFILE=524288
```

Reload the `systemd` manager and restart the daemon so PID 1 applies the new `RLIMIT_NOFILE` before `execve()`:

```bash
sudo systemctl daemon-reload
sudo systemctl restart nginx
```

### Step 3: Nginx Application Worker Alignment (`/etc/nginx/nginx.conf`)

```diff
--- a/etc/nginx/nginx.conf
+++ b/etc/nginx/nginx.conf
@@ -1,6 +1,7 @@
 user www-data;
 worker_processes auto;
+worker_rlimit_nofile 524288;
 
 events {
-    worker_connections 16384;
+    worker_connections 65536;
 }
```

## 5. Verification & Observability Runbook

After applying the configuration changes, verify the live kernel limit directly from `/proc` rather than relying on `ulimit -n`:

```bash
$ pgrep -f "nginx: worker" | xargs -I{} sh -c 'echo "PID {}:"; grep "Max open files" /proc/{}/limits'
PID 24109:
Max open files            524288               524288               files
```

To prevent silent regression in production, configure Prometheus alerting with explicit aggregation over `instance` and `job` labels to monitor per-host descriptor saturation:

```promql
(sum by (instance, job) (process_open_fds) / sum by (instance, job) (process_max_fds)) * 100 > 80
```

And track host-wide `ENFILE` proximity using `node_exporter` metrics:

```promql
(sum by (instance) (node_filefd_allocated) / sum by (instance) (node_filefd_maximum)) * 100 > 75
```

| Layer | Config Target | Verification Command | Safe Production Baseline |
| :--- | :--- | :--- | :--- |
| **Kernel Global** | `fs.file-max` | `cat /proc/sys/fs/file-nr` | `2097152` |
| **Process Ceiling** | `fs.nr_open` | `cat /proc/sys/fs/nr_open` | `2097152` |
| **systemd Unit** | `LimitNOFILE` | `systemctl show nginx -p LimitNOFILE` | `524288` |
| **Live Process** | `/proc/<PID>/limits` | `grep "Max open files" /proc/<PID>/limits` | `524288` |

---

## Related Troubleshooting Guides

- [Resolving Linux TCP TIME_WAIT Port Exhaustion (EADDRNOTAVAIL)](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/06/linux-tcp-timewait-port-exhaustion-eaddrnotavail.html)
- [Resolving Go net/http EOF and Connection Reset Errors Under Keep-Alive](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/22/go-net-http-keepalive-eof-race-condition.html)
- [Resolving Kubernetes CFS CPU Throttling and p99 Latency Spikes](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/21/kubernetes-cfs-cpu-throttling-p99-latency.html)
- [Resolving Kubernetes etcd 'mvcc: database space exceeded' (NOSPACE)](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/18/kubernetes-etcd-mvcc-database-space-exceeded-nospace.html)
