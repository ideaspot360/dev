---
pair_id: pair_20270106
layout: post
title: "Zero-Downtime Kubernetes Node Drains with PDB & preStop"
date: 2027-01-06 10:18:34 +0900
category: "Cloud & DevOps"
tags: ["Kubernetes", "PodDisruptionBudget", "preStop", "ZeroDowntime", "EndpointSlice", "DevOps"]
verification_date: "2026-12-23"
fact_check_sources: ["https://kubernetes.io/docs/tasks/run-application/configure-pdb/", "https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/"]
---

During routine EKS or GKE node upgrades, `kubectl drain` frequently triggers bursts of HTTP `502 Bad Gateway` and `503 Service Unavailable` responses even when a Deployment runs multiple healthy replicas with passing readiness probes. This happens because Kubernetes decouples network endpoint deregistration from container signal delivery: Kubelet sends `SIGTERM` before `kube-proxy`, Ingress controllers, and `EndpointSlice` consumers finish removing the terminating Pod IP from active routing tables.

![Kubernetes Zero-Downtime Drain PDB and preStop Timeline](/assets/images/k8s_pdb_prestop_drain_timeline.png)

## Raw Production Incident Log

During a cluster node-pool rotation in production, our NGINX Ingress controller and upstream Go API pods recorded transient `502` connection resets and upstream premature closures for 2 to 4 seconds per evicted Pod:

```text
2026-12-14T11:04:12.184Z [error] 412#412: *981204 connect() failed (111: Connection refused)
  while connecting to upstream, client: 10.24.18.9, server: api.internal,
  request: "POST /v1/orders HTTP/1.1", upstream: "http://10.24.31.77:8080/v1/orders"
2026-12-14T11:04:12.190Z [warn] kube-eviction: Evicting pod prod/order-api-6d8f9c7b9-x4k2p
  (no PodDisruptionBudget matched; 3 of 3 pods scheduled on draining nodes)
2026-12-14T11:04:12.405Z [info] order-api: Received SIGTERM, shutting down HTTP listener immediately
```

## Root Cause Analysis: Async EndpointSlice Race & Missing PDB

Two independent control-plane behaviors collided during the node drain:

1. **No `PodDisruptionBudget` (`PDB`)**: Without a PDB, Cluster Autoscaler or `kubectl drain` can evict multiple (or even all) replicas on draining nodes simultaneously instead of keeping at least `N - 1` pods serving.
2. **EndpointSlice Propagation Race**: When a Pod enters `Terminating`, the EndpointSlice controller asynchronously marks its endpoint as `terminating` (`serving: false`), and `kube-proxy` or AWS Load Balancer Controller must update `iptables`/IPVS/target groups across all nodes. That propagation typically takes **1 to 5 seconds**.
3. **Immediate `SIGTERM`**: Without a `lifecycle.preStop` hook, Kubelet delivers `SIGTERM` at `t = 0s`. If the application closes its listening socket immediately, in-flight and newly routed packets arriving during the 1 to 5 second EndpointSlice propagation window hit a closed port (`ECONNREFUSED`) and return `502 Bad Gateway`.

## Why Increasing Readiness Probe Frequency Fails (Wrong Fix)

Many teams try to fix drain-time `502` errors by lowering `readinessProbe.periodSeconds` from `10` to `1` or raising `failureThreshold` sensitivity. This fails because **Kubernetes does not wait for readiness probes to fail on a `Terminating` Pod**—it transitions the Pod directly to `Terminating` and starts `SIGTERM` immediately in parallel with EndpointSlice removal. Only a `preStop` hook delays `SIGTERM` delivery while keeping the container alive to drain existing traffic.

## Verified Fix: PodDisruptionBudget + preStop Sleep + Grace Period

The Unified Diff below adds a `PodDisruptionBudget` (`maxUnavailable: 1`), a `preStop` `sleep 10` hook (allowing 10 seconds for EndpointSlice propagation across Ingress and `kube-proxy`), and `terminationGracePeriodSeconds: 45` so `preStop` + application graceful shutdown never get killed by `SIGKILL`:

```diff
--- a/k8s/deployment.yaml
+++ b/k8s/deployment.yaml
@@ -14,10 +14,25 @@ spec:
     spec:
+      terminationGracePeriodSeconds: 45
       containers:
       - name: order-api
         image: registry.internal/order-api:2.4.1
         ports:
         - containerPort: 8080
-        readinessProbe:
-          httpGet:
-            path: /healthz
-            port: 8080
+        lifecycle:
+          preStop:
+            exec:
+              command: ["sh", "-c", "sleep 10"]
+        readinessProbe:
+          httpGet:
+            path: /healthz
+            port: 8080
+---
+apiVersion: policy/v1
+kind: PodDisruptionBudget
+metadata:
+  name: order-api-pdb
+spec:
+  maxUnavailable: 1
+  selector:
+    matchLabels:
+      app: order-api
```

### Lifecycle Timing Alignment

| Phase | Elapsed Time | Control Plane / Kubelet Action | Application State |
| :--- | :--- | :--- | :--- |
| Drain Start | `t = 0s` | PDB permits 1 eviction; EndpointSlice removes Pod | Continues serving requests normally |
| `preStop` Hook | `t = 0s ~ 10s` | `sleep 10` holds off `SIGTERM` | Handles lingering routed requests |
| Signal Delivery | `t = 10s` | EndpointSlice synced; Kubelet sends `SIGTERM` | Stops keep-alive, drains in-flight work |
| Process Exit | `t = 10s ~ 45s` | Waits up to `terminationGracePeriodSeconds: 45` | Exits cleanly with code `0` |

## Verification via CLI and Live Drain Test

Apply the updated manifest, confirm the PDB shows `ALLOWED DISRUPTIONS = 1`, and verify zero HTTP `502` responses with `kubectl` and `curl` during a controlled node drain:

```bash
# 1. Verify PodDisruptionBudget enforcement status
kubectl get pdb order-api-pdb -n prod

# 2. Inspect EndpointSlice updates during a single-pod eviction
kubectl get endpointslices -l kubernetes.io/service-name=order-api -n prod -w

# 3. Run continuous health probe against Ingress during drain and confirm 0 non-200s
for i in $(seq 1 30); do curl -s -o /dev/null -w "%{http_code}\n" https://api.internal/healthz; sleep 1; done
```

## When NOT to Use `maxUnavailable: 1` or Shell `preStop` (Trade-offs)

- **Single-replica Deployments**: Setting `maxUnavailable: 1` on a 1-replica Deployment allows full downtime during drains; conversely, setting `minAvailable: 1` on a 1-replica Deployment **blocks `kubectl drain` indefinitely**.
- **Distroless/scratch images**: `exec: ["sh", "-c", "sleep 10"]` fails when no shell exists inside the container image. Use native `lifecycle.preStop.sleep.seconds` on Kubernetes `1.29+` (feature gate/GA depending on minor version).
- **Drain stalls during tight maintenance windows**: A large `preStop` sleep multiplied across hundreds of pods slows down node pool upgrades; size it just above worst-case `EndpointSlice`/ALB deregistration delay.

> Reference: [Kubernetes PodDisruptionBudget Official Guide](https://kubernetes.io/docs/tasks/run-application/configure-pdb/) and [Kubernetes Container Lifecycle Hooks Official Docs](https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/) (2026-12-23 verified)
