---
layout: post
title: "Fixing JVM OOMKilled (Exit 137) on Kubernetes cgroup v2"
date: 2027-01-19 10:21:08 +0900
categories: ["Cloud & DevOps"]
category: "Cloud & DevOps"
tags: ["kubernetes", "jvm", "oomkilled", "cgroup-v2", "troubleshooting"]
pair_id: pair_20270119
verification_date: "2026-12-23"
fact_check_sources:
  - "https://kubernetes.io/docs/concepts/architecture/cgroups/"
  - "https://bugs.openjdk.org/browse/JDK-8230305"
description: "Why JVM pods still hit Exit Code 137 OOMKilled on Kubernetes cgroup v2 nodes and how to bound heap plus off-heap memory safely."
---

When a Java service running in Kubernetes suddenly restarts with `OOMKilled` (`Exit Code 137`), the Linux kernel's OOM killer has terminated the container via `SIGKILL` (`128 + 9 = 137`) for breaching its cgroup memory ceiling (`/sys/fs/cgroup/memory.max`). Even on modern clusters with cgroup v2 enabled by default (Kubernetes 1.25+), misconfigured JDK versions or overly tight `-Xmx` settings frequently push total container RSS past the Pod limit.

## Raw Error Signature

In Kubernetes pod events and kernel `dmesg`, the failure appears as an abrupt `137` termination without a JVM `OutOfMemoryError` heap dump:

```text
State:          Terminated
  Reason:       OOMKilled
  Exit Code:    137
Last State:     Terminated
  Reason:       OOMKilled
  Exit Code:    137

[kernel] Memory cgroup out of memory: Killed process 48219 (java) total-vm:2418920kB, anon-rss:1042100kB, file-rss:1280kB, shmem-rss:0kB
```

![Kubernetes cgroup v2 JVM Memory Budget and Exit Code 137 Prevention](/assets/images/jvm-cgroup-v2-maxrampercentage-diagram.png)

## Root Cause: cgroup v2 Awareness & Non-Heap Memory Accounting

Kubernetes maps `resources.limits.memory` to the unified cgroup v2 file `/sys/fs/cgroup/memory.max`. Two distinct mechanisms cause JVM containers to exceed `memory.max`:

1. **Unaware Older JDKs on cgroup v2**: Full cgroup v2 container memory detection was introduced in **JDK 15** and backported via `JDK-8230305` to **JDK 11.0.16+** and **JDK 8u372+**. Older patch levels fail to parse `/sys/fs/cgroup/memory.max`, fall back to reading the worker node's physical RAM (e.g., `64 GiB`), and default max heap to `25%` (`16 GiB`) inside a `1 GiB` container. When memory pressure rises, the JVM never triggers a full GC because it believes tens of gigabytes remain free, until the Linux kernel immediately fires `SIGKILL`.
2. **Non-Heap Memory Exclusion**: The Linux kernel charges the **entire** process RSS (Heap + Metaspace + Thread Stacks + CodeCache + Netty/NIO `DirectByteBuffer` + JNI/native allocations) plus container page cache against `memory.max`, whereas `-Xmx` only bounds the Java Heap. Even a modest thread pool of 200 threads (`1 MiB` stack each) plus Netty off-heap buffers can consume `300 MiB` outside the heap. You can inspect kernel-level OOM counters directly inside the Pod by reading `/sys/fs/cgroup/memory.events` (`oom` and `oom_kill` counters) alongside `/sys/fs/cgroup/memory.current`.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Hardcoding `-Xmx950m` inside a `1Gi` (`1024 MiB`) container or disabling `-XX:+UseContainerSupport`. Leaving only `74 MiB` for Metaspace (`120–200 MiB` in Spring Boot), thread stacks (`1 MiB` per thread), and Direct Buffers virtually guarantees a kernel `OOMKilled (137)` under concurrent load.
* **Production Fix**: Upgrade to a cgroup v2-aware JDK (`17+`, `11.0.16+`, or `8u372+`), replace static `-Xmx` with `-XX:MaxRAMPercentage=70.0`, explicitly cap off-heap Direct Memory (`-XX:MaxDirectMemorySize`), and keep a `25–30%` headroom buffer inside the Pod limit.

## Configuration Diff & Verification

Update your Kubernetes Deployment manifest from an unaware or overly tight static heap configuration to container-percentage sizing:

```diff
--- a/k8s/deployment.yaml
+++ b/k8s/deployment.yaml
@@ -18,8 +18,8 @@
         resources:
           requests:
             memory: "512Mi"
           limits:
             memory: "1Gi"
         env:
           - name: JAVA_TOOL_OPTIONS
-            value: "-Xmx950m -Xms950m"
+            value: "-XX:+UseContainerSupport -XX:MaxRAMPercentage=70.0 -XX:MaxDirectMemorySize=128m"
```

With `limits.memory: "1Gi"` (`1024 MiB`), `MaxRAMPercentage=70.0` sets the maximum Java Heap to approximately `716 MiB`, leaving `~308 MiB` of headroom for Metaspace, thread stacks, CodeCache, and `DirectByteBuffer` allocations capped at `128 MiB`.

After deploying, verify directly inside the running container that the JVM sees the cgroup v2 limit rather than host RAM:

```bash
kubectl exec -n prod deploy/order-api -- cat /sys/fs/cgroup/memory.max
kubectl exec -n prod deploy/order-api -- cat /sys/fs/cgroup/memory.events
kubectl exec -n prod deploy/order-api -- java -XshowSettings:vm -version 2>&1 | grep -E "Max. Heap Size|UseContainerSupport"
```

If native or DirectByteBuffer growth still approaches the ceiling, enable `-XX:NativeMemoryTracking=summary` temporarily in staging and run `jcmd 1 VM.native_memory summary` to pinpoint exact off-heap consumers (Class, Thread, Code, Internal, or Other) before adjusting Pod limits. You should observe `Max. Heap Size (Estimated): ~716.80M` (matching `70%` of `1Gi`). For continuous observability in Prometheus (`kube-state-metrics` + `cAdvisor`), alert when working-set memory approaches `85%` of the container limit:

```promql
100 * (
  sum by (pod, namespace) (container_memory_working_set_bytes{container="order-api"})
  /
  sum by (pod, namespace) (kube_pod_container_resource_limits{resource="memory", container="order-api"})
)
```

Catching working-set creep above `85%` lets you tune `MaxDirectMemorySize` or Pod memory limits before the kernel enforces `Exit Code 137`.

## When NOT to Rely on `MaxRAMPercentage=70.0` Alone (Trade-offs)

- **Very small containers (`256 MiB–512 MiB` limits)**: Fixed JVM overheads (Metaspace, CodeCache, JIT compiler threads, GC structures) consume a much larger share of small limits; `70%` of `512 MiB` leaves only `~153 MiB` for all off-heap memory, which is often insufficient for Spring Boot or Netty apps. Use explicit `-Xmx` sizing or raise the container limit.
- **JNI-heavy or off-heap analytics workloads**: Services using RocksDB, DuckDB, large `DirectByteBuffer` pools, or image/video native libraries allocate outside the Java Heap; cap native pools explicitly and drop `MaxRAMPercentage` to `40%–50%`.
- **Latency-sensitive large heaps with unpredictable GC pacing**: Leaving `InitialRAMPercentage` unset can cause heap resize pauses during traffic spikes; pin `-XX:InitialRAMPercentage` alongside `-XX:MaxRAMPercentage` only after profiling actual working-set memory.

## References

* [Kubernetes Official Docs — Cgroups v2](https://kubernetes.io/docs/concepts/architecture/cgroups/)
* [OpenJDK Bug Tracker — JDK-8230305: Cgroups v2 support](https://bugs.openjdk.org/browse/JDK-8230305)
