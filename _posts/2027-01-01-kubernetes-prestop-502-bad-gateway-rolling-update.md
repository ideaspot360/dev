---
date: 2027-01-01 10:32:47 +0900
layout: post
title: "Fixing Kubernetes Rolling Update 502 with preStop Hooks"
category: Cloud & DevOps
tags: [Kubernetes, preStop, 502 Bad Gateway, Rolling Update, kube-proxy, terminationGracePeriodSeconds, Troubleshooting]
pair_id: "pair_20270101"
fact_check_sources:
  - "https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination"
  - "https://kubernetes.io/docs/concepts/containers/container-lifecycle-hooks/"
verification_date: "2026-12-23"
---

Every time you deploy a new version of a microservice via `kubectl rollout` or scale down an HPA replica set, monitoring dashboards spike with transient `502 Bad Gateway` or `connect: connection refused` errors for 3 to 5 seconds. The new pods are healthy and the old pods exited cleanly with `Exit Code 0`, yet live customer traffic was dropped mid-deploy.

> Reference: Kubernetes Official Docs `Pod Lifecycle (Pod Termination)` and `Container Lifecycle Hooks` (https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/#pod-termination)

```text
[error] 24#24: *91842 connect() failed (111: Connection refused) while connecting to upstream, client: 10.244.3.1, server: api.example.internal, request: "POST /v1/checkout HTTP/1.1", upstream: "http://10.244.2.47:8080/v1/checkout"
HTTP/1.1 502 Bad Gateway
```

## 1. Root Cause Analysis: Asynchronous Endpoint Removal vs. Instant `SIGTERM`

When Kubernetes marks a Pod for deletion, **two independent sequences run in parallel** rather than sequentially:

1. **Control-Plane / Network Path**: The API server sets the Pod status to `Terminating`, the EndpointSlice controller removes the Pod's IP from `Endpoints` / `EndpointSlices`, `kube-proxy` updates `iptables` or IPVS rules on every worker node, and AWS Load Balancer Controller / NGINX Ingress reloads its upstream pool. **This propagation takes several seconds across a busy cluster.**
2. **Kubelet / Container Path**: Simultaneously, `kubelet` sends `SIGTERM` to PID 1 inside the container. If your HTTP server (such as Nginx, Gunicorn, or a Go/Node.js server) closes its listening socket immediately on `SIGTERM`, any Ingress controller or `kube-proxy` node whose routing table has not finished updating still forwards requests to `10.244.2.47:8080`—hitting `Connection refused` and returning `502 Bad Gateway` to callers.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams see `502` errors during deployments, two common adjustments fail to stop the race:

1. **Tightening `readinessProbe` `periodSeconds` to `1s`**: `readinessProbe` failures only remove a Pod after `failureThreshold` checks; during Pod deletion, Kubernetes already triggers `Terminating` endpoint removal immediately, so `readinessProbe` does not speed up `kube-proxy` or AWS ALB target deregistration.
2. **Raising `terminationGracePeriodSeconds` alone without a `preStop` delay**: Giving the Pod 120 seconds to shut down does nothing if the application itself still closes its listening socket 50 milliseconds after receiving `SIGTERM`.

## 3. Production Fix: `preStop` Sleep + `terminationGracePeriodSeconds` Alignment

Insert a **`preStop` hook** that pauses container shutdown for `10` to `15` seconds **before** `kubelet` sends `SIGTERM`. During the `preStop` hook, the application stays alive and keeps serving any in-flight or late-arriving requests from stale routing tables while `kube-proxy` and Ingress finish removing the Pod IP.

Once `preStop` completes, `kubelet` sends `SIGTERM`, and your application performs its normal graceful HTTP drain (waiting for active requests to finish without accepting new ones).

```diff
--- a/deploy/k8s/api-deployment.yaml
+++ b/deploy/k8s/api-deployment.yaml
@@ -1,6 +1,11 @@
     spec:
+      terminationGracePeriodSeconds: 60
       containers:
         - name: orders-api
           image: ghcr.io/acme/orders-api:v2.8.0
           ports:
             - containerPort: 8080
+          lifecycle:
+            preStop:
+              exec:
+                command: ["sh", "-c", "sleep 10"]
```

*(Note: Kubernetes 1.29+ also supports native `lifecycle.preStop.sleep.seconds: 10`, whereas `exec: ["sh", "-c", "sleep 10"]` works on all Kubernetes versions that include a shell, or a minimal sleep binary on distroless images.)*

### Respect the `terminationGracePeriodSeconds` Budget

The `terminationGracePeriodSeconds` timer (default `30s`) starts **the moment deletion begins—including `preStop` execution**:

```text
terminationGracePeriodSeconds >= preStop_sleep + app_graceful_drain + safety_margin
```

If `preStop` sleeps `10s` and your server drains active requests for up to `30s`, keep `terminationGracePeriodSeconds` at `60` so `kubelet` never sends a premature `SIGKILL`. Also align external load balancer deregistration delays (such as AWS ALB target group `deregistration_delay.timeout_seconds`) and configure a `PodDisruptionBudget` (`minAvailable`) so voluntary node drains never terminate all healthy pods at once.

### Verification Commands

Run a rolling restart while firing continuous requests via `hey` or `curl` and confirm zero `502` responses in Ingress/client output:

```bash
kubectl rollout restart deployment/orders-api -n prod
kubectl get endpointslices -l kubernetes.io/service-name=orders-api -n prod -w
```

## 4. When NOT to Use Long `preStop` Sleeps (Trade-offs)

- **Distroless images with `exec: ["sh", "-c", "sleep 10"]`**: Distroless containers have no `/bin/sh` or `sleep` binary, so the hook fails silently or logs `FailedPreStopHook`. On Kubernetes `1.29+` (GA/beta depending on cluster version), use native `lifecycle.preStop.sleep.seconds` instead.
- **Overly long sleeps on short `terminationGracePeriodSeconds`**: Because `preStop` shares the `terminationGracePeriodSeconds` clock, setting `sleep 25` with the default `30s` grace leaves only `5s` for in-flight requests to drain before `SIGKILL`.
- **Single-replica deployments**: During a `Recreate` rollout with 1 replica, `preStop` only delays replacement without preventing downtime; keep at least 2 replicas with `maxUnavailable: 0` for zero-downtime rollouts.

*(Note: Hook timing reflects Kubernetes official Pod Termination Lifecycle documentation.)*

## 5. Summary

1. Rolling-update `502 Bad Gateway` errors happen because `kubelet` kills the Pod before `EndpointSlices`, `kube-proxy`, and Ingress finish removing its IP.
2. Add a `preStop` `sleep 10` hook so the container keeps serving stale-routed requests until network propagation finishes, then drains gracefully on `SIGTERM`.
3. Size `terminationGracePeriodSeconds` (`>= 60s`) to cover **both** the `preStop` sleep and your application's graceful shutdown timeout, then verify zero `502` responses under load during `kubectl rollout restart`.

---

## Related Troubleshooting Guides

- [Fixing Nginx 502 Bad Gateway: upstream prematurely closed connection & keepalive_timeout](https://dev.ideaspot360.com/devops/nginx/systems%20&%20networking/2026/11/15/nginx-502-bad-gateway-upstream-prematurely-closed.html)
- [Fixing Kubernetes ImagePullBackOff from ECR Token Expiry](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/27/kubernetes-imagepullbackoff-aws-ecr-token-expiry.html)
- [Fixing Kubernetes Pod Evictions and CrashLoopBackOff: Ephemeral Storage Limits & EmptyDir Sizing](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/kubernetes-pod-eviction-ephemeral-storage.html)
