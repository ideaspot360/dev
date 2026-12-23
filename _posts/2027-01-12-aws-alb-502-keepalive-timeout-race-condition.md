---
pair_id: pair_20270112
layout: post
title: "Fixing AWS ALB 502 Bad Gateway Keep-Alive Timeout Races"
date: 2027-01-12 10:18:29 +0900
category: "Systems & Networking"
tags: ["AWS", "ALB", "502BadGateway", "NodeJS", "Nginx", "Networking"]
verification_date: "2026-12-23"
fact_check_sources: ["https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html", "https://nodejs.org/api/http.html#serverkeepalivetimeout"]
---

Intermittent `HTTP 502 Bad Gateway` responses behind an AWS Application Load Balancer (ALB) are one of the most elusive production networking failures because application logs show zero crashes and target health checks remain green. The root cause is almost always a TCP **keep-alive timeout race condition** between the ALB's 60-second idle connection pool and a shorter upstream timeout on Node.js (`keepAliveTimeout`) or Nginx (`keepalive_timeout`).

![AWS ALB 502 Bad Gateway Keep-Alive Race Condition](/assets/images/aws-alb-502-keepalive-diagram.png)

## Raw Production Incident Log

During moderate steady-state traffic on an EKS service fronted by an AWS ALB and Node.js Express pods, CloudWatch ALB access logs recorded sudden `502` responses with `target_status_code = "-"` and `elb_status_code = "502"`:

```text
http 2026-12-17T02:14:09.842110Z app/prod-api-alb/7f3c912b81a904e2 203.0.113.45:51422 10.0.14.88:3000 -1 -1 -1 502 - 412 589 "POST https://api.example.com:443/v1/checkout HTTP/2.0" "okhttp/4.12.0" TLS_AES_128_GCM_SHA256
```

Capturing packets on the target pod (`10.0.14.88:3000`) with `tcpdump` revealed the exact microsecond collision:

```text
02:14:09.841902 IP 10.0.14.88.3000 > 10.0.2.19.44108: Flags [F.], seq 1, ack 1, win 502
02:14:09.841945 IP 10.0.2.19.44108 > 10.0.14.88.3000: Flags [P.], seq 1:413, ack 1, win 219
02:14:09.842011 IP 10.0.14.88.3000 > 10.0.2.19.44108: Flags [R], seq 2, win 0
```

The Node.js process sent a TCP `FIN` (`[F.]`) at the exact moment the ALB (`10.0.2.19`) dispatched a new `POST /v1/checkout` (`[P.]`) over that reused socket. Because the socket was already closing, the Linux kernel on the target replied with TCP `RST` (`[R]`), forcing the ALB to abort the request and return `502 Bad Gateway` to the client.

## Root Cause: Keep-Alive Timer Alignment

By default, an AWS ALB maintains persistent TCP connections to targets for an `idle_timeout.timeout_seconds` of **60 seconds**. In contrast, Node.js `http.Server` historically defaults `keepAliveTimeout` to **5,000 ms (5 seconds)**. Whenever a pooled connection sits idle for ~5 seconds, Node.js initiates connection teardown while the ALB still assumes the socket has 55 seconds of remaining lifetime.

| Layer | Default Idle / Keep-Alive Timer | Safe Aligned Setting (ALB = 60s) |
| :--- | :--- | :--- |
| **AWS ALB (`idle_timeout`)** | `60s` | `60s` (Closes connection first) |
| **Node.js `keepAliveTimeout`** | `5000ms` (5s) | `65000ms` (65s) |
| **Node.js `headersTimeout`** | `60000ms` (60s) | `66000ms` (Must exceed `keepAliveTimeout`) |
| **Nginx `keepalive_timeout`** | `65s`–`75s` (or misconfigured lower) | `65s`–`75s` + `upstream keepalive` |

## Wrong Fix vs. Production Fix

Lowering the AWS ALB `idle_timeout` to `4` seconds (the **Wrong Fix**) to stay below Node.js's 5-second default destroys connection pooling efficiency, triggers excessive TLS/TCP handshakes, and can prematurely abort legitimate slow API responses that take longer than 4 seconds to generate headers.

Instead, AWS guidance is explicit: **every downstream target hop must maintain a keep-alive timeout strictly longer than the load balancer's idle timeout** so the ALB always initiates the `FIN` cleanly first.

For Node.js (`10.12.0+` / `12+`), you must raise **both** `keepAliveTimeout` and `headersTimeout` (ensuring `headersTimeout > keepAliveTimeout` to prevent Node.js from dropping keep-alive requests with `408 Request Timeout` or socket resets):

```diff
--- a/src/server.js
+++ b/src/server.js
@@ -4,4 +4,9 @@ const app = express();
 const server = http.createServer(app);
+
+// Exceed AWS ALB default 60s idle_timeout so ALB closes idle sockets first
+server.keepAliveTimeout = 65000;
+server.headersTimeout = 66000;
+
 server.listen(3000, () => {
   console.log('API server listening on 3000');
 });
```

If Nginx sits between the ALB and Node.js, align `keepalive_timeout 65s;` on the listener and enable HTTP/1.1 upstream keepalive connections by clearing the `Connection` header:

```nginx
http {
    keepalive_timeout 65s;

    upstream node_backend {
        server 127.0.0.1:3000;
        keepalive 32;
    }

    server {
        listen 80;
        location / {
            proxy_pass http://node_backend;
            proxy_http_version 1.1;
            proxy_set_header Connection "";
        }
    }
}
```

## Verification & Monitoring

After deploying the aligned timers (`65000ms` / `66000ms`), verify the ALB idle timeout attribute via AWS CLI, confirm live socket lifetimes, and track `HTTPCode_ELB_502_Count` via CloudWatch/Prometheus metrics:

```bash
aws elbv2 describe-load-balancer-attributes \
  --load-balancer-arn "arn:aws:elasticloadbalancing:us-east-1:123456789012:loadbalancer/app/prod-api-alb/7f3c912b81a904e2" \
  --query "Attributes[?Key=='idle_timeout.timeout_seconds'].Value" --output text

curl -sI https://api.example.com/healthz | grep -iE "HTTP/|keep-alive"
```

```promql
sum by (load_balancer) (rate(aws_applicationelb_httpcode_elb_502_count_sum[5m]))
```

## When NOT to Raise Keep-Alive Timers Blindly (Trade-offs)

- **ALB idle timeout customized upward**: If operations raised ALB `idle_timeout.timeout_seconds` to `120s` or `300s` for slow exports, leaving Node.js at `65000ms` re-introduces the exact same `502` race condition. Always verify the live ALB attribute first.
- **Memory & socket limits on small targets**: Holding idle connections longer increases open file descriptors and TLS session memory per pod. Check `ulimit -n` and `LimitNOFILE` when raising timeouts across hundreds of targets.
- **Malformed upstream headers vs. `502` races**: Not all ALB `502` errors are keep-alive races—check CloudWatch `target_status_code` and `error_reason` to separate protocol parse errors or crashed targets (`OOMKilled`) from `FIN`/`RST` collisions.

## References

- [Source: AWS Elastic Load Balancing Documentation — Application Load Balancers Idle Timeout & Target Keep-Alive Alignment]
- [Source: Node.js Official HTTP API Documentation — `server.keepAliveTimeout` and `server.headersTimeout`]
