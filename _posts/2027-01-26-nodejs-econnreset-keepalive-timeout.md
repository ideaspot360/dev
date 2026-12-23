---
layout: post
title: "Fixing Node.js ECONNRESET Behind AWS ALB and Nginx"
date: 2027-01-26 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["nodejs", "econnreset", "alb", "nginx", "keepalive"]
pair_id: pair_20270126
verification_date: "2026-12-23"
fact_check_sources:
  - "https://nodejs.org/api/http.html#serverkeepalivetimeout"
  - "https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html"
description: "Why Node.js services behind AWS ALB and Nginx throw intermittent ECONNRESET, socket hang up, and 502 Bad Gateway errors due to keepAliveTimeout mismatches—and how to align every layer."
---

Intermittent `502 Bad Gateway` errors in production Node.js services (Express, NestJS, Koa) running behind an AWS Application Load Balancer (ALB) and Nginx rarely show up in local testing or low-traffic staging environments. Under steady real-world traffic, however, applications suddenly log spikes of **`ECONNRESET`** and **`socket hang up`** errors—even when CPU, memory, and database latency look completely healthy. The culprit is almost always a **keep-alive timeout race condition** between load balancers and Node.js's default `5-second` socket timeout.

## Raw Error Signature

In application logs and ALB target metrics (`HTTPCode_ELB_502_Count`), the failure surfaces as sudden connection resets during idle socket reuse:

```text
ERROR: Error: read ECONNRESET
    at TCP.onStreamRead (node:internal/stream_base_commons:217:20)
[nginx-error] *48291 recv() failed (104: Connection reset by peer) while reading response header from upstream
[client] Error: socket hang up (ECONNRESET) POST /api/checkout 502 Bad Gateway
```

![Node.js ECONNRESET and Socket Hang Up Keep-Alive Mismatch](/assets/images/nodejs-econnreset-keepalive-timeout-diagram.png)

## Root Cause: The Keep-Alive Timeout Race Condition

To avoid paying the TCP + TLS handshake cost on every request, AWS ALB and Nginx maintain pools of persistent HTTP/1.1 keep-alive sockets connected to your Node.js backends. The race condition triggers because the defaults are **inverted**:

1. **AWS ALB Default Idle Timeout**: **`60 seconds`**.
2. **Nginx Default `keepalive_timeout`**: core client default is **`75s`** (upstream `keepalive_timeout` defaults to **`60s`**).
3. **Node.js Default `server.keepAliveTimeout`**: only **`5,000 ms` (`5 seconds`)**.

When a pooled connection sits idle for just over 5 seconds, Node.js silently closes its side of the socket with a TCP `FIN`. At the exact same moment, ALB or Nginx selects that socket from its pool (believing it is valid for 60 seconds) and sends a new HTTP request across it. Because the socket is already closing or closed on the Node.js side, the kernel replies with TCP **`RST`**, immediately failing the in-flight request with `ECONNRESET` / `socket hang up` and returning **`502 Bad Gateway`** to the caller.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Disabling HTTP keep-alive altogether (`Connection: close` on every response) or blindly adding automatic retries for `POST` requests. Disabling keep-alive forces a fresh TCP handshake per request, inflating latency and `TIME_WAIT` socket counts under load. Blindly retrying non-idempotent `POST` requests risks duplicate payments or orders.
* **Production Fix**: Enforce the golden ordering rule from **outermost to innermost layer**:
  `ALB Idle Timeout (60s) < Nginx keepalive_timeout (62s) < Node.js keepAliveTimeout (65s)`
  Additionally, always set **`server.headersTimeout` strictly greater than `server.keepAliveTimeout`** (e.g., `66000 ms`) to prevent Node.js from prematurely dropping incoming headers on long-lived connections.

## Code Diff & Verification

Explicitly configure `keepAliveTimeout` and `headersTimeout` on the HTTP server instance returned by `app.listen()`:

```diff
--- a/src/server.js
+++ b/src/server.js
@@ -18,3 +18,6 @@
 const server = app.listen(3000, () => {
   console.log('Server listening on 3000');
 });
+// Must exceed AWS ALB idle timeout (60s) and Nginx keepalive_timeout (62s)
+server.keepAliveTimeout = 65000;
+server.headersTimeout = 66000;
```

*(Note: For Fastify, the default `keepAliveTimeout` is already higher at `72000 ms`, though explicitly matching your ALB/Nginx chain keeps deployments predictable. For NestJS, call `app.getHttpServer()` to apply the same two properties.)*

If Nginx sits between the ALB and Node.js, make sure Nginx enables HTTP/1.1 upstream keep-alive and clears the `Connection` header inside the proxy location block:

```nginx
upstream node_backend {
    server 127.0.0.1:3000;
    keepalive 32;
}
location / {
    proxy_pass http://node_backend;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
    proxy_read_timeout 60s;
}
```

Verify your live ALB idle timeout and Node.js server header behavior from the CLI:

```bash
aws elbv2 describe-load-balancer-attributes --load-balancer-arn "<YOUR_ALB_ARN>" \
  --query "Attributes[?Key=='idle_timeout.timeout_seconds'].Value" --output text
curl -sI -H "Connection: keep-alive" "https://api.example.com/healthz"
```

After rolling out the aligned timeouts, track `502` responses in Prometheus (using standard `nginx_ingress_controller_requests` metrics when running Ingress-Nginx, or your gateway's equivalent HTTP status counter):

```promql
sum by (exported_service) (rate(nginx_ingress_controller_requests{status="502"}[5m]))
```

## Key Takeaways

1. Always order idle timeouts strictly from outside to inside: **ALB < Nginx < Node.js**.
2. Remember Node.js defaults `server.keepAliveTimeout` to just **`5 seconds`**, which guarantees race conditions behind a 60-second ALB.
3. Always set `server.headersTimeout` strictly higher than `server.keepAliveTimeout` (for example, `66000 ms` vs. `65000 ms`).

## When NOT to Raise `keepAliveTimeout` Arbitrarily (Trade-offs)

- **Memory-constrained pods with high client churn**: Keeping tens of thousands of idle sockets open for minutes increases kernel socket buffer and Node.js heap overhead. Align `keepAliveTimeout` just above the upstream idle timeout (e.g., `65s` for a `60s` ALB) instead of setting it to hours.
- **Fast rolling deployments with short termination grace periods**: Long-lived idle sockets require proper `SIGTERM` draining (`server.close()` / `closeIdleConnections()` in Node.js 18.2+) so shutting-down pods exit promptly without dropping in-flight traffic.
- **Forgetting `headersTimeout > keepAliveTimeout`**: Raising only `keepAliveTimeout` while leaving `headersTimeout` at its default (`60000 ms`) or lower can cause premature `408 Request Timeout` disconnects on reused sockets.

## References

- [Reference: Node.js Official Docs — server.keepAliveTimeout](https://nodejs.org/api/http.html#serverkeepalivetimeout)
- [Reference: AWS Documentation — Application Load Balancers](https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html)
