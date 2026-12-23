---
layout: post
title: "Fixing Kubernetes SIGKILL 137 with preStop and SIGTERM"
date: 2027-01-28 10:21:08 +0900
categories: ["Cloud & DevOps"]
category: "Cloud & DevOps"
tags: ["kubernetes", "sigterm", "sigkill", "prestop", "devops"]
pair_id: pair_20270128
verification_date: "2026-12-23"
fact_check_sources:
  - "https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination"
description: "Why rolling updates in Kubernetes cause intermittent 502 errors and abrupt SIGKILL (Exit Code 137) shutdowns, and how to configure preStop hooks, SIGTERM handling, and terminationGracePeriodSeconds correctly."
---

During routine Kubernetes rolling updates or horizontal autoscaling scale-downs, teams often notice brief spikes of `502 Bad Gateway` and `Connection refused` errors even though readiness probes are green and zero application crashes occurred. The cause is almost always an **uncoordinated Pod termination race**: the container stops listening (or gets forcefully killed by `SIGKILL` after the default `30-second` grace period) before kube-proxy, Ingress controllers, or cloud load balancers finish removing the Pod's IP from their routing tables.

## Raw Error Signature

In Pod termination logs, Ingress logs, and application shutdown traces, the abrupt termination surfaces as Exit Code `137` (`128 + 9` for `SIGKILL`) alongside dropped client connections:

```text
ERROR: [ingress-nginx] connect() failed (111: Connection refused) while connecting to upstream,
upstream: "http://10.244.3.19:8080/api/orders"
[kubelet] Container api did not terminate gracefully within 30s; sending SIGKILL (exit code 137)
[api-server] ERROR: Shutdown interrupted with 14 in-flight HTTP requests still open
```

![Kubernetes Pod Graceful Termination (SIGTERM vs SIGKILL)](/assets/images/kubernetes-graceful-termination-sigterm-sigkill-diagram.png)

## Root Cause: Parallel Endpoint Removal and the Shared 30-Second Budget

Per the official Kubernetes Pod lifecycle specification, Pod deletion runs several steps **concurrently**, which creates two classic pitfalls:

1. **Endpoint Removal Race**: When the API server marks a Pod `Terminating`, endpoint slice removal (updating `kube-proxy` iptables/IPVS rules and Ingress upstream lists) runs **in parallel** with the kubelet starting container shutdown. If the app immediately shuts down its HTTP listener on `SIGTERM`, in-flight traffic routed using stale endpoint lists hits a closed port and returns `502` / `Connection refused`.
2. **Shared Grace Period Clock**: `terminationGracePeriodSeconds` defaults to **`30 seconds`**. That single 30-second countdown covers **both** the `preStop` hook execution **and** the application's `SIGTERM` drain sequence. If your `preStop` hook sleeps for `25s` and your app needs `15s` to flush connections, the kubelet sends `SIGKILL` (note: Kubernetes allows a brief `2-second` grace extension only if the `preStop` hook itself exceeds the period) before draining finishes.
3. **Shell Wrapper Swallowing `SIGTERM`**: Using shell form (`CMD npm start` or `ENTRYPOINT /bin/sh -c "java -jar app.jar"`) makes `/bin/sh` run as `PID 1`. Because `/bin/sh` does not forward `SIGTERM` to child processes by default, the app never hears the shutdown signal and always waits the full 30 seconds before dying to `SIGKILL`.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Raising `terminationGracePeriodSeconds` blindly to `600` without adding a `preStop` delay or fixing `PID 1` signal handling. Rollouts stall for 10 minutes per Pod while still dropping requests during the initial endpoint propagation window.
* **Production Fix**: Use exec form (`["/app/server"]` or `exec` inside startup scripts) so your process receives `SIGTERM` directly as `PID 1`, add a short `preStop` hook (`sleep 5` to `sleep 10`) so load balancers and `kube-proxy` finish removing the endpoint **before** `SIGTERM` fires, and set `terminationGracePeriodSeconds` strictly greater than `preStop duration + max request drain time`.

## Code Diff & Verification

Update the Deployment Pod template to add a `preStop` propagation delay and increase `terminationGracePeriodSeconds` to cover both `preStop` and in-flight request draining:

```diff
--- a/k8s/api-deployment.yaml
+++ b/k8s/api-deployment.yaml
@@ -16,6 +16,11 @@
     spec:
+      terminationGracePeriodSeconds: 60
       containers:
       - name: api
         image: example/api:1.4.2
+        lifecycle:
+          preStop:
+            exec:
+              command: ["/bin/sh", "-c", "sleep 5"]
         ports:
         - containerPort: 8080
```

Verify the deployed Pod spec and watch an actual graceful shutdown during a rolling restart from the CLI:

```bash
kubectl get deploy api -o jsonpath='{.spec.template.spec.terminationGracePeriodSeconds}'
kubectl rollout restart deployment/api
kubectl rollout status deployment/api
```

Also inspect container exit codes via `kubectl get pods -o jsonpath` to confirm zero exit code `137` events during deployments. To verify inside a running container that your server is actually `PID 1` (and not wrapped by `/bin/sh`), run `kubectl exec deploy/api -- ps -eo pid,comm`. Track abrupt terminations in Prometheus using the standard `kube-state-metrics` metric (note that `SIGKILL` from grace-period expiration commonly reports `reason="Error"` or Exit Code `137`, distinct from `OOMKilled`):

```promql
sum by (namespace, pod) (kube_pod_container_status_terminated_reason{reason="Error"})
```

## Key Takeaways

1. `terminationGracePeriodSeconds` defaults to **`30s`** and is **shared** by both `preStop` and `SIGTERM` shutdown.
2. Add a brief `preStop` hook (`sleep 5`–`10`) so endpoint removal propagates before the app stops accepting connections.
3. Always run your application in **exec form** (or via `exec`) so `PID 1` actually receives `SIGTERM` instead of waiting silently for `SIGKILL`.

## When NOT to Add Long `preStop` Delays Blindly (Trade-offs)

- **Emergency rollback or crash recovery rollouts**: A 30–60 second `preStop` sleep multiplies total rollout time when rolling out pods sequentially (`maxUnavailable: 1`, `maxSurge: 0`), delaying incident mitigation. Keep `preStop` minimal (`5–10s`) to match actual endpoint propagation latency.
- **Short-lived batch Jobs or CronJobs**: Batch pods that do not sit behind a Kubernetes `Service` or Ingress receive zero inbound traffic; adding a `preStop` sleep wastes compute and delays job completion.
- **Apps that already fail `/readyz` on `SIGTERM` inside an explicit drain loop**: If your process sets readiness to `503` immediately on `SIGTERM` while keeping the listener open briefly before shutting down, avoid stacking redundant delays beyond what `kube-proxy` needs.

## References

- [Reference: Kubernetes Official Docs — Pod Termination Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)
