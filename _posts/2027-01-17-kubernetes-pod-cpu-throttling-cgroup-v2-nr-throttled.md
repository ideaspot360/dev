---
pair_id: pair_20270117
layout: post
title: "Fixing Kubernetes CPU Throttling and nr_throttled Spikes"
date: 2027-01-17 10:17:42 +0900
category: "Cloud & DevOps"
tags: ["Kubernetes", "Linux", "cgroups", "CPUThrottling", "Performance", "DevOps"]
verification_date: "2026-12-23"
fact_check_sources: ["https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/", "https://docs.kernel.org/admin-guide/cgroup-v2.html"]
---

In Kubernetes clusters running on modern Linux nodes with `cgroup v2`, latency-sensitive microservices frequently suffer severe p99 latency spikes even while Prometheus dashboards report average pod CPU utilization at only 10%–20%. The hidden culprit is Linux Completely Fair Scheduler (CFS) bandwidth throttling enforced via `cpu.max` on fixed 100 ms periods. When a multi-threaded runtime bursts across multiple cores inside a 100 ms window, it exhausts its container quota in milliseconds and is suspended until the next period starts. Reading `cpu.stat` (`nr_throttled`, `throttled_usec`) directly explains why low-average CPU workloads stall and how to size limits without risking noisy-neighbor starvation.

![Kubernetes CPU Throttling cgroup v2 cpu.max and cpu.stat](/assets/images/k8s-cpu-throttling-cgroup-v2-diagram.png)

## Raw Production Incident Log

During moderate request bursts on an EKS cluster running Java and Node.js pods with `resources.limits.cpu: "500m"`, API gateway logs recorded sudden 90 ms–180 ms upstream stalls while container CPU utilization graphs stayed below 25%:

```text
2026-12-18T00:42:11.309Z ERROR [http-nio-8080-exec-41] c.e.g.UpstreamClient :
Request failed: upstream response latency 174ms exceeded SLO threshold (100ms) for pod/checkout-api-6d9f8c7b4-xk2lp
```

Inspecting the container's `cgroup v2` control files on the worker node exposed continuous throttling on almost every 100 ms enforcement period:

```text
$ cat /sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod123.slice/cri-containerd-abc.scope/cpu.max
50000 100000

$ cat /sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod123.slice/cri-containerd-abc.scope/cpu.stat
usage_usec 148204910
user_usec 112041200
system_usec 36163710
nr_periods 4120
nr_throttled 1842
throttled_usec 92410550
```

Out of `4,120` elapsed 100 ms periods, the container was throttled in `1,842` periods (44.7%) for a cumulative `92.41` seconds (`92,410,550` microseconds).

## Root Cause: 100 ms CFS Period Math Across Multi-Threaded Containers

Kubernetes translates `resources.limits.cpu: "500m"` into `50000 100000` in `cpu.max`—meaning all threads inside the container share **50 ms (50,000 µs) of total CPU execution time per 100 ms (100,000 µs) wall-clock period**.

| cgroup v2 `cpu.stat` Field | Kernel Meaning | Production Impact |
| :--- | :--- | :--- |
| **`nr_periods`** | Total elapsed `100ms` enforcement intervals | Denominator for throttling ratio |
| **`nr_throttled`** | Periods where container exhausted its `cpu.max` quota | Indicates burst clipping frequency |
| **`throttled_usec`** | Cumulative microseconds tasks were suspended off-CPU (v1: `throttled_time`) | Translates directly into tail latency |

If a JVM or Go worker spawns 8 runnable threads on an 8-core node to parse a JSON payload or run GC, each thread only needs `6.25 ms` of wall-clock time (`8 × 6.25 ms = 50 ms`) to burn the entire 100 ms period's quota. The kernel then freezes every thread in the container for the remaining **`93.75 ms`** until the next 100 ms period begins.

## Wrong Fix vs. Production Fix

Simply deleting `resources.limits.cpu` across every namespace without adjusting `requests` or `PriorityClass` (the **Wrong Fix**) can allow a runaway batch pod or GC storm to monopolize host CPU cores and starve critical sidecars or co-located services.

Instead, size CPU `limits` to accommodate realistic multi-thread burst headroom (or omit CPU `limits` strictly for Guaranteed/Burstable latency-critical services where `requests.cpu` is accurately reserved and node autoscaling prevents over-commitment):

```diff
--- a/k8s/checkout-api/deployment.yaml
+++ b/k8s/checkout-api/deployment.yaml
@@ -18,7 +18,7 @@ spec:
           resources:
             requests:
               cpu: "500m"
               memory: "1Gi"
             limits:
-              cpu: "500m"
+              cpu: "2000m"
               memory: "1Gi"
```

Raising `limits.cpu` to `2000m` (`200000 100000` in `cpu.max`) provides 200 ms of burst CPU time per 100 ms window while keeping `requests.cpu: "500m"` for bin-packing efficiency. Note that in Linux `cgroup v2`, CPU limits apply across the entire container cgroup rather than per thread, so sizing `limits.cpu` based on peak concurrent worker threads (such as GC threads, HTTP worker pools, and JSON parsers) eliminates artificial CFS pauses without sacrificing cluster scheduling density. For workloads with strict sub-millisecond p99 SLOs on dedicated node pools, pairing `Guaranteed` QoS (`requests.cpu == limits.cpu`) or omitting CPU limits while enforcing `requests.cpu` keeps CFS quota stalls at zero.

## Verification & Monitoring

After rolling out the updated Deployment, verify `cpu.max` inside the running pod/node cgroup and track cAdvisor's throttled period ratio and throttled seconds via CLI and PromQL:

```bash
kubectl exec -n prod deploy/checkout-api -- cat /sys/fs/cgroup/cpu.max
kubectl exec -n prod deploy/checkout-api -- cat /sys/fs/cgroup/cpu.stat
curl -s http://localhost:10255/metrics/cadvisor | grep container_cpu_cfs_throttled
```

```promql
sum by (pod) (rate(container_cpu_cfs_throttled_periods_total[5m]))
  / sum by (pod) (rate(container_cpu_cfs_periods_total[5m]))
```

```promql
sum by (pod) (rate(container_cpu_cfs_throttled_seconds_total[5m]))
```

## When NOT to Raise or Remove CPU Limits Blindly (Trade-offs)

- **Shared multi-tenant nodes running untrusted or batch workloads**: Removing `limits.cpu` lets runaway loops, unbounded parallel builds, or retry storms saturate every physical core on the node and starve co-located latency-sensitive pods.
- **Chargeback or strict quota environments (`ResourceQuota`)**: Namespaces enforcing `limits.cpu` quotas require explicit ceilings for predictable capacity planning and cost attribution.
- **Workloads that are actually CPU-saturated rather than burst-clipped**: If container CPU usage consistently equals `limits.cpu` (`nr_throttled / nr_periods ≈ 100%` alongside high utilization), raising the limit only masks a scaling bottleneck—scale replicas horizontally or profile hot code paths instead.

## References

- [Source: Kubernetes Official Documentation — Resource Management for Pods and Containers (`requests` / `limits`)]
- [Source: Linux Kernel Documentation — Control Group v2 (`cpu.max`, `cpu.stat`: `nr_periods`, `nr_throttled`, `throttled_usec`)]
