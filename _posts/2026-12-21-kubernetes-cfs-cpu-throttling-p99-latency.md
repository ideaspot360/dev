---
date: 2026-12-21 10:48:14 +0900
layout: post
title: "Resolving Kubernetes CFS CPU Throttling and p99 Latency Spikes: Why Low CPU Limits Freeze Multi-Threaded Pods"
category: Cloud & DevOps
tags: [Kubernetes, CFS, CPUThrottling, cgroup, Latency, SRE, DevOps, Troubleshooting]
pair_id: pair_20261221
fact_check_sources:
  - "https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/"
  - "https://docs.kernel.org/scheduler/sched-bwc.html"
verification_date: "2026-12-10"
---

One of the most deceptive Kubernetes performance incidents occurs when p99 API latency suddenly spikes from 40 ms to 450 ms, yet Prometheus and Grafana dashboards show the Pod consuming only 25% of its allocated CPU on average. Operators often assume a downstream database slowdown or garbage-collection pause is to blame, while the Linux kernel Completely Fair Scheduler (CFS) bandwidth controller is silently freezing every thread in the container for tens of milliseconds out of every 100 ms period. This post-mortem explains how the cgroup v2 `cpu.max` quota (`cpu.cfs_quota_us` on cgroup v1) interacts with multi-threaded runtimes and documents production-safe CPU limit tuning.

## 1. Raw Error Logs & Incident Symptoms

During moderate daytime traffic on a Go and JVM microservice tier, ingress proxies began logging upstream deadline errors alongside healthy average CPU metrics:

```text
[ERROR] envoy[19]: upstream request timeout: route=checkout-api duration=502ms status=504
[ERROR] checkout-api: context deadline exceeded while awaiting HTTP response from pricing-svc
```

Inspecting the container cgroup `cpu.stat` on the worker node immediately exposed severe CFS throttling:

```bash
$ cat /sys/fs/cgroup/kubepods.slice/kubepods-burstable.slice/kubepods-burstable-pod91a2.slice/cpu.stat
nr_periods 18420
nr_throttled 9814
throttled_usec 412980142
```

Over 53% (`9814 / 18420`) of all 100 ms CFS windows had hit the quota ceiling, accumulating 412.9 seconds of forced thread suspension even though 1-minute average CPU utilization hovered around `0.5` cores out of a `2` core limit.

## 2. Wrong Fix & Failed Initial Attempt: Scaling Replicas Without Adjusting CPU Limits

An initial attempt doubled the HorizontalPodAutoscaler (`HPA`) minimum replica count from 4 to 8 while keeping `limits.cpu: "2"` and `requests.cpu: "500m"` unchanged. Although total cluster CPU usage remained low, p99 latency barely improved because **each individual Pod still ran on a 64-core host node** where the JVM/Go runtime spawned 64 worker threads and burned through its 200 ms per-100 ms CFS budget in less than 15 ms during micro-bursts.

Horizontal scaling adds capacity across Pods, but it cannot prevent per-Pod CFS throttling inside a 100 ms window.

## 3. Root Cause: Linux CFS Bandwidth Control & 100 ms Quota Exhaustion

Per the Kubernetes Resource Management documentation and Linux Kernel CFS Bandwidth Control specification, setting `resources.limits.cpu` configures the cgroup v2 `cpu.max` interface (`<quota> <period>`, corresponding to `cpu.cfs_quota_us` and `cpu.cfs_period_us` in cgroup v1):

> Source: [Kubernetes Resource Management](https://kubernetes.io/docs/concepts/configuration/manage-resources-containers/) & [Linux Kernel CFS Bandwidth Control](https://docs.kernel.org/scheduler/sched-bwc.html)

![Kubernetes CFS CPU Throttling: Why Low CPU Limits Spike p99 Latency](/assets/images/diagram_k8s_cfs_cpu_throttling_p99.png)

1. **100 ms Enforcement Window**: By default, the CFS period (`cpu.max` second field / `cpu.cfs_period_us`) is `100,000` microseconds (`100 ms`). A `2` CPU limit grants `200,000` microseconds (`200 ms`) of total CPU execution time across all threads in that window.
2. **Multi-Threaded Burst Exhaustion**: If 16 threads wake up simultaneously to parse JSON or run TLS handshakes, they consume `200 ms` of aggregate CPU time in just `12.5 ms` of wall-clock time (`16 * 12.5 ms = 200 ms`).
3. **Forced Freeze**: The kernel immediately suspends all threads in the container for the remaining `87.5 ms` of the window, injecting artificial tail latency even when the host node has 50 idle CPU cores.

## 4. Production Remediation (Before / After Diff)

For latency-sensitive microservices, omit `limits.cpu` (setting `cpu.max` to `max 100000`, or `cpu.cfs_quota_us` to `-1` on cgroup v1, while keeping accurate `requests.cpu` for kube-scheduler fair-share), and explicitly align runtime thread pools (`GOMAXPROCS` or JVM `-XX:ActiveProcessorCount`) to the requested CPU budget:

```diff
--- a/k8s/checkout-api-deployment.yaml
+++ b/k8s/checkout-api-deployment.yaml
@@ -14,7 +14,9 @@ spec:
         resources:
           requests:
             cpu: "1000m"
             memory: "1Gi"
           limits:
-            cpu: "2000m"
             memory: "1Gi"
+        env:
+          - name: GOMAXPROCS
+            value: "2"
```

*(Note: If corporate policy mandates strict CPU limits, size `limits.cpu` at `2x-4x` above peak burst usage rather than average utilization, and always constrain runtime thread pools.)*

## 5. Verification & Prometheus Alerting

Apply the Deployment update and verify that `nr_throttled` drops to zero and p99 latency normalizes:

```bash
$ kubectl -n prod rollout status deployment/checkout-api
deployment "checkout-api" successfully rolled out

$ kubectl -n prod exec deploy/checkout-api -- cat /sys/fs/cgroup/cpu.stat
nr_periods 420
nr_throttled 0
throttled_usec 0
```

Configure Prometheus alerts on `container_cpu_cfs_throttled_periods_total` using explicit aggregation so throttling regressions are caught before SLO budgets burn:

```promql
# Alert when more than 10% of CFS periods are throttled over 5 minutes
(
  sum by (namespace, pod) (rate(container_cpu_cfs_throttled_periods_total[5m]))
  /
  sum by (namespace, pod) (rate(container_cpu_cfs_periods_total[5m]))
) > 0.10
```

Removing arbitrary CPU limits on latency-critical Pods while keeping accurate `requests.cpu` and runtime thread bounds eliminates silent CFS tail-latency freezes.

---

## Related Troubleshooting Guides

- [Preventing Go OOMKilled (137) with GOMEMLIMIT and cgroup v2](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/23/go-gomemlimit-cgroup-v2-oomkilled.html)
- [Resolving Kubernetes etcd 'mvcc: database space exceeded' (NOSPACE)](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/18/kubernetes-etcd-mvcc-database-space-exceeded-nospace.html)
- [Fixing Kubernetes Pod Eviction from Ephemeral Storage Exhaustion](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/kubernetes-pod-eviction-ephemeral-storage.html)
- [Resolving Linux Too Many Open Files (EMFILE & ENFILE) with systemd LimitNOFILE](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/15/linux-fd-exhaustion-emfile-systemd-limitnofile.html)
