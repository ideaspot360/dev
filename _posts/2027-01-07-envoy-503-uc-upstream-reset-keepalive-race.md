---
pair_id: pair_20270107
layout: post
title: "Fixing Envoy 503 UC upstream_reset Keep-Alive Races"
date: 2027-01-07 10:15:42 +0900
category: "Systems & Networking"
tags: ["Envoy", "Istio", "HTTP", "KeepAlive", "503", "Networking"]
verification_date: "2026-12-23"
fact_check_sources: ["https://istio.io/latest/docs/reference/config/networking/destination-rule/", "https://www.envoyproxy.io/docs/envoy/latest/faq/configuration/timeouts"]
---

Intermittent `503 UC` errors with `upstream_reset_before_response_started{connection_termination}` in Istio and Envoy service meshes are almost never caused by application crashes. Instead, they expose a classic HTTP/1.1 keep-alive timeout race condition: the upstream application closes an idle TCP socket right as Envoy picks that pooled socket to transmit a new request. Because Envoy receives a `FIN` or `RST` before reading response headers, it aborts immediately and returns `503 Service Unavailable`.

![Envoy 503 UC Keep-Alive Timeout Race Alignment](/assets/images/envoy_503_uc_keepalive_race.png)

## Raw Production Incident Log

During low-to-moderate API traffic in an EKS cluster running Istio sidecars in front of Node.js Express services, Envoy access logs and downstream callers recorded sporadic `503 UC` bursts:

```text
[2026-12-14T13:11:04.291Z] "POST /api/v1/checkout HTTP/1.1" 503 UC
  upstream_reset_before_response_started{connection_termination} - "-"
  0 95 4 - "-" "axios/1.7.7" "8c31a920-4b2e-4f1c-9e81-1180a0f9d2a1"
  "checkout-svc.prod.svc.cluster.local:8080" "10.24.19.44:8080"
  outbound|8080||checkout-svc.prod.svc.cluster.local 10.24.12.8:51942 10.24.19.44:8080
```

Notice the duration (`4` ms) and zero upstream bytes received (`0 95 4`). The checkout pod itself showed zero panics, zero OOMKills, and healthy `/healthz` responses during the exact same second.

## Root Cause Analysis: Idle Timeout Mismatch in Pooled HTTP/1.1 Connections

Envoy maintains an outbound connection pool per upstream endpoint. By default, Envoy's HTTP connection pool `idle_timeout` is **1 hour (3600 seconds)**. Meanwhile, common application servers ship with dramatically shorter keep-alive timeouts:

- **Node.js `http.Server`**: `keepAliveTimeout` defaults to **5 seconds** (5000ms).
- **Python Gunicorn**: `--keep-alive` defaults to **2 seconds**.
- **Go `net/http` / Spring Boot Tomcat**: Often configured to `60s` or `30s`.

When an idle connection reaches the 5-second mark, Node.js sends a TCP `FIN` to close it. At that exact millisecond, Envoy grabs the same socket from its outbound pool for a new `POST /api/v1/checkout` request and writes HTTP headers onto a half-closed socket. The Linux kernel replies with `RST` (or Envoy reads EOF before any response header arrives), triggering `503 UC upstream_reset_before_response_started{connection_termination}`.

## Why Enabling Blind Retries on POST Requests Fails (Wrong Fix)

A frequent workaround is adding Istio `VirtualService` `retries` (`retryOn: reset,connect-failure`) for all endpoints. While Envoy retries can mask idempotent `GET` failures, blindly retrying non-idempotent `POST` requests (such as payment capture or order creation) when the server might have received the payload before closing can cause duplicate mutations unless every downstream API enforces strict idempotency keys.

The deterministic architectural fix is ensuring **Envoy always closes idle pooled connections before the upstream server does**:

```text
Envoy idleTimeout < Upstream Application keepAliveTimeout
```

## Verified Fix: Aligning Istio DestinationRule and TCP Keepalive

Below is the Unified Diff updating the Istio `DestinationRule` to set HTTP `idleTimeout: 50s` (paired with raising Node.js `server.keepAliveTimeout = 65000` ms and `server.headersTimeout = 66000` ms) and enabling `tcpKeepalive` probes:

```diff
--- a/k8s/istio/checkout-destination-rule.yaml
+++ b/k8s/istio/checkout-destination-rule.yaml
@@ -8,6 +8,12 @@ spec:
   trafficPolicy:
     connectionPool:
-      http:
-        http1MaxPendingRequests: 100
+      tcp:
+        tcpKeepalive:
+          probes: 3
+          time: 15s
+          interval: 5s
+      http:
+        http1MaxPendingRequests: 100
+        idleTimeout: 50s
     loadBalancer:
       simple: LEAST_REQUEST
```

### Timeout Alignment Matrix

| Layer | Previous Value | Fixed Value | Role in Eliminating `503 UC` |
| :--- | :--- | :--- | :--- |
| Envoy `DestinationRule` `idleTimeout` | `3600s` (default) | `50s` | Envoy proactively drains idle sockets at 50s |
| Upstream `server.keepAliveTimeout` | `5s` (Node.js default) | `65s` | Server waits 15s longer than Envoy |
| Upstream `server.headersTimeout` | `60s` | `66s` | Must remain strictly above `keepAliveTimeout` |
| Envoy `tcpKeepalive` | Disabled | `15s` / `5s` x 3 | Detects silent dead peers on NAT/VPC links |

## Verification via CLI and Live Envoy Stats

Apply the `DestinationRule`, confirm Envoy synced the cluster configuration with `istioctl`, inspect `upstream_cx_destroy_local` vs `upstream_cx_destroy_remote`, and verify zero `503` responses with `curl` and `kubectl`:

```bash
# 1. Verify Envoy cluster idle_timeout applied inside sidecar config
istioctl proxy-config cluster deploy/api-gateway -n prod --fqdn checkout-svc.prod.svc.cluster.local -o json | grep -A 3 "idle_timeout"

# 2. Check Envoy connection reset metrics on port 15000 stats endpoint
kubectl exec -n prod deploy/api-gateway -c istio-proxy -- curl -s localhost:15000/stats | grep -E "upstream_reset|upstream_cx_destroy"

# 3. Confirm zero 503 UC occurrences in recent sidecar access logs
kubectl logs -n prod deploy/api-gateway -c istio-proxy --since=15m | grep "503 UC"
```

## When NOT to Rely on Timeout Tuning Alone (Trade-offs)

- **Hard server crashes or OOMKills**: `503 UC` also fires when the upstream pod actually gets `SIGKILL`ed mid-request. Always correlate `upstream_reset_before_response_started` against pod restarts and `terminationGracePeriodSeconds` before assuming a keep-alive race.
- **Unaligned `headersTimeout` in Node.js**: Setting `server.keepAliveTimeout = 65000` without raising `server.headersTimeout` strictly higher (`66000`) introduces a secondary race where headers time out prematurely.
- **Non-idempotent retries**: Do not mask `503 UC` with blanket `retryOn: reset` on `POST`/`PATCH` endpoints without server-side idempotency keys.

> Reference: [Istio DestinationRule ConnectionPoolSettings Official Docs](https://istio.io/latest/docs/reference/config/networking/destination-rule/) and [Envoy Proxy Timeouts FAQ Official Guide](https://www.envoyproxy.io/docs/envoy/latest/faq/configuration/timeouts) (2026-12-23 verified)
