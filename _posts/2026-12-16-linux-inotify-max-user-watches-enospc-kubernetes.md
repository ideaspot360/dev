---
date: 2026-12-16 11:23:50 +0900
layout: post
title: "Resolving Linux inotify ENOSPC in Kubernetes: Tuning fs.inotify.max_user_watches, max_user_instances, and Shared Kernel UID Limits"
category: Systems & Networking
tags: [Linux, Kubernetes, inotify, ENOSPC, Fluentbit, sysctl, DevOps, Troubleshooting]
pair_id: pair_20261216
fact_check_sources:
  - "https://www.kernel.org/doc/html/latest/admin-guide/sysctl/fs.html"
  - "https://kubernetes.io/docs/tasks/administer-cluster/sysctl-cluster/"
verification_date: "2026-12-02"
---

Containerized workloads on Kubernetes—especially DaemonSet log collectors (Fluentbit, Filebeat, Grafana Alloy), CI runners, and hot-reloading Node.js dev containers—frequently crash with `ENOSPC: System limit for number of file watchers reached` or `too many open files` during `inotify_init()`, even when `df -h` shows 70% free disk space. Because `ENOSPC` literally translates to "No space left on device," operators often waste critical incident response time inspecting persistent volumes instead of kernel watch tables. This post-mortem dissects why `fs.inotify.*` limits are shared across the host UID namespace and documents a production node-level remediation runbook.

## 1. Raw Error Logs & Incident Symptoms

During a cluster-wide rollout of a new microservice tier, Fluentbit log collectors and multiple Node.js build pods on specific worker nodes entered `CrashLoopBackOff`. Inspecting pod logs revealed two distinct `inotify` exhaustion errors:

```text
[2026/12/02 09:14:22] [error] [input:tail:tail.0] inotify_add_watch() failed: No space left on device (errno=28, ENOSPC)
Error: ENOSPC: System limit for number of file watchers reached, watch '/app/node_modules/vite/dist/node'
```

Simultaneously, another Java/Spring Boot pod on the exact same node logged:

```text
java.io.IOException: User limit of inotify instances reached or too many open files
    at java.base/sun.nio.fs.LinuxWatchService$Poller.<init>(LinuxWatchService.java:187)
```

Checking disk and inode availability on the worker node immediately ruled out storage exhaustion:

```bash
$ df -h /var/log && df -i /var/log
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p1  100G   28G   72G  28% /var/log
/dev/nvme0n1p1  6.5M  180K  6.3M   3% /var/log
```

## 2. Wrong Fix & Failed Initial Attempt: Why Pod `securityContext.sysctls` Failed

Our first remediation attempt tried to set `fs.inotify.max_user_watches` inside the Fluentbit DaemonSet Pod specification via `securityContext.sysctls`. Kubernetes immediately rejected the Pod scheduling with `SysctlForbidden`:

```text
Warning  SysctlForbidden  pod/fluentbit-8x92k  forbidden sysctl: "fs.inotify.max_user_watches" not allowlisted
```

Per the official Kubernetes Sysctl documentation, `fs.inotify.*` parameters are **not namespaced** in the Linux kernel. They are classified as **unsafe sysctls** because mutating them inside one container modifies the global host kernel limit for all pods on that node.

## 3. Root Cause: Shared Host UID Watch Pool in `/proc/sys/fs/inotify/`

Per the Linux Kernel `admin-guide/sysctl/fs` documentation, `inotify` limits are enforced **per host UID**, not per container or cgroup:

> Source: [Linux Kernel Documentation - sysctl/fs](https://www.kernel.org/doc/html/latest/admin-guide/sysctl/fs.html) & [Kubernetes Sysctl Guide](https://kubernetes.io/docs/tasks/administer-cluster/sysctl-cluster/)

![Kubernetes Shared Kernel: inotify Watch Exhaustion (ENOSPC)](/assets/images/diagram_linux_inotify_k8s_watches.png)

1. **Cumulative UID 0 Consumption**: Most infrastructure pods (log tailers, CSI drivers, build containers) run as `root` (`UID 0`) by default. Every watch created by Pod A, Pod B, and Pod C pools into the single host `UID 0` budget.
2. **Three Separate Kernel Thresholds**:
   * `fs.inotify.max_user_watches` (often defaults to `8192` or `65536`): Maximum files/directories watched simultaneously per UID. Exhausting this triggers `ENOSPC`.
   * `fs.inotify.max_user_instances` (often defaults to `128`): Maximum `inotify_init()` file descriptor handles per UID. Exhausting this blocks new `LinuxWatchService` or Filebeat instances even when `max_user_watches` still has headroom.
   * `fs.inotify.max_queued_events` (default `16384`): Event queue depth per instance before `IN_Q_OVERFLOW` drops events.

## 4. Production Remediation (Before / After Diff)

Because `fs.inotify.*` is host-scoped, remediation must be applied on the **Kubernetes worker nodes** via `/etc/sysctl.d/` (or via Node Bootstrap / privileged initContainer DaemonSet on managed EKS/GKE/AKS clusters).

### Step 1: Node Kernel Sysctl Configuration (`/etc/sysctl.d/99-inotify.conf`)

```diff
--- a/etc/sysctl.d/99-inotify.conf
+++ b/etc/sysctl.d/99-inotify.conf
@@ -1,1 +1,5 @@
-# Default conservative distribution limits
+# Increase host-wide per-UID inotify watches and instances for K8s worker nodes
+# Reference: Linux Kernel admin-guide/sysctl/fs.html
+fs.inotify.max_user_watches = 524288
+fs.inotify.max_user_instances = 8192
+fs.inotify.max_queued_events = 32768
```

Apply immediately without rebooting the node:

```bash
sudo sysctl --system
cat /proc/sys/fs/inotify/max_user_watches
# Output: 524288
```

### Step 2: Managed Kubernetes DaemonSet Bootstrap (Optional for EKS/GKE)

```diff
--- a/k8s/node-sysctl-daemonset.yaml
+++ b/k8s/node-sysctl-daemonset.yaml
@@ -10,6 +10,9 @@
       initContainers:
         - name: tune-inotify
           image: busybox:1.36
-          command: ["sh", "-c", "echo 'no-op'"]
+          command:
+            - sh
+            - -c
+            - sysctl -w fs.inotify.max_user_watches=524288 -w fs.inotify.max_user_instances=8192
           securityContext:
             privileged: true
```

## 5. Verification & Observability Runbook

Confirm the active node limits, total open `inotify` instances (`/proc/*/fd`), and per-process `inotify` watch counts (`/proc/*/fdinfo/*`):

```bash
# 1) Total active inotify instances (file descriptors)
$ find /proc/*/fd -lname anon_inode:inotify 2>/dev/null | wc -l
412
$ cat /proc/sys/fs/inotify/max_user_instances
8192

# 2) Top processes by inotify watch count (wd lines in fdinfo)
$ grep -c '^inotify wd:' /proc/*/fdinfo/* 2>/dev/null | awk -F[:/] '$NF > 0 {cnt[$3] += $NF} END {for (p in cnt) print cnt[p], p}' | sort -rn | head -5
14820 18422
4190  21904
```

Because official Prometheus `node_exporter` does not expose native `inotify` watch metrics out of the box, export them via the `node_exporter` Textfile Collector (e.g., `/var/lib/node_exporter/textfile_collector/inotify.prom` populated from `/proc/*/fdinfo/*` and `/proc/sys/fs/inotify/max_user_watches`), and alert with `sum by (instance)` aggregation:

```promql
(sum by (instance) (custom_inotify_watches_active) / sum by (instance) (custom_inotify_max_user_watches)) * 100 > 80
```

| Parameter | Typical Default | Production Baseline | Exhaustion Error |
| :--- | :--- | :--- | :--- |
| `fs.inotify.max_user_watches` | `8192` / `65536` | `524288` | `ENOSPC` (errno 28) |
| `fs.inotify.max_user_instances` | `128` | `8192` | `EMFILE` / instance limit reached |
| `fs.inotify.max_queued_events` | `16384` | `32768` | `IN_Q_OVERFLOW` dropped events |

---

## Related Troubleshooting Guides

- [Resolving Linux Too Many Open Files (EMFILE & ENFILE): Tuning fs.nr_open, fs.file-max, and systemd LimitNOFILE in Production](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/15/linux-fd-exhaustion-emfile-systemd-limitnofile.html)
- [Fixing Kubernetes Pod Evictions and CrashLoopBackOff: Ephemeral Storage Limits & EmptyDir Sizing](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/kubernetes-pod-eviction-ephemeral-storage.html)
- [Fixing PyTorch CUDA OOM: Allocator Memory Fragmentation & max_split_size_mb Tuning](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/23/pytorch-cuda-oom-memory-fragmentation.html)
