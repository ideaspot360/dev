---
pair_id: pair_20270105
layout: post
title: "Fixing gRPC GOAWAY ENHANCE_YOUR_CALM too_many_pings"
date: 2027-01-05 10:22:47 +0900
category: "Systems & Networking"
tags: ["gRPC", "HTTP2", "GOAWAY", "Keepalive", "Go", "Networking"]
verification_date: "2026-12-23"
fact_check_sources: ["https://pkg.go.dev/google.golang.org/grpc/keepalive", "https://grpc.io/docs/guides/keepalive/"]
---

Long-lived gRPC channels in microservice clusters often fail silently under low traffic or idle periods with `ENHANCE_YOUR_CALM` and `too_many_pings` errors. Unlike transient TCP resets, this error is an explicit HTTP/2 protocol-level eviction triggered by the server when a client sends `PING` frames more aggressively than the server's `EnforcementPolicy` allows. When left misconfigured across a fleet of client pods, every eviction triggers an immediate reconnect storm that amplifies load on load balancers and backend listeners.

![gRPC HTTP/2 Keepalive Storm Alignment](/assets/images/grpc_goaway_keepalive_timeline.png)

## Raw Production Incident Log

During a rolling deployment of a Go payment-gateway client fleet talking to an internal gRPC settlement service, client pods logged repeated `UNAVAILABLE` errors alongside HTTP/2 `GOAWAY` frames:

```text
2026-12-14T09:14:22.418Z ERROR grpc/clientconn.go:1384 [core] [Channel #4 SubChannel #9]
  Subchannel picks a new address due to connection closure:
  transport: closing connection: received GoAway with error code ENHANCE_YOUR_CALM,
  debug data: "too_many_pings"
2026-12-14T09:14:22.420Z WARN  settlement/client.go:92 rpc error: code = Unavailable
  desc = transport is closing: received GoAway (ENHANCE_YOUR_CALM / too_many_pings)
2026-12-14T09:14:23.105Z INFO  [core] [Channel #4 SubChannel #11]
  Subchannel Connectivity change to TRANSIENT_FAILURE -> CONNECTING (backoff 1.00s)
```

## Root Cause Analysis: Client Keepalive vs Server EnforcementPolicy

In gRPC (`grpc-go` and `grpc-core`), HTTP/2 keepalive operates asymmetrically between client and server:

1. **Client Keepalive (`keepalive.ClientParameters` / `GRPC_ARG_KEEPALIVE_TIME_MS`)**: Controls how often the client transmits an HTTP/2 `PING` frame to detect dead NAT bindings or silent load balancer drops.
2. **Server Enforcement (`keepalive.EnforcementPolicy` / `GRPC_ARG_HTTP2_MIN_RECV_PING_INTERVAL_WITHOUT_DATA_MS`)**: Protects the server from ping-flood abuse. In `grpc-go`, the default server `EnforcementPolicy.MinTime` is **5 minutes (300 seconds)** and `PermitWithoutStream` defaults to **`false`**.
3. **Ping Strike Eviction**: When a client sets `Time: 10 * time.Second` and `PermitWithoutStream: true`, it fires a `PING` every 10 seconds even on completely idle channels. The server sees pings arriving faster than `MinTime` (300s) with zero active RPC streams, increments its internal `ping_strikes` counter, and after 2 strikes responds with `GOAWAY(ENHANCE_YOUR_CALM, "too_many_pings")` and closes the TCP socket.

Because the client's connection pool immediately enters `CONNECTING` and opens a fresh TCP + TLS + HTTP/2 session, a 200-pod client deployment produces 200 simultaneous TLS handshakes every few minutes—turning a keepalive setting into a self-inflicted reconnect storm.

## Why Naive Workarounds Fail (Wrong Fix)

A common knee-jerk reaction is disabling client keepalive completely (`Time: infinity`) or shortening `MaxConnectionIdle` on the server so connections tear down before strikes accumulate.

- **Disabling client keepalive** leaves clients blind to silent idle connection drops on AWS NLB (350s idle timeout) or NAT gateways, causing the next real RPC to hang for up to TCP retransmission timeout (15+ seconds) before failing.
- **Shortening `MaxConnectionIdle`** forces constant TLS re-handshakes and defeats HTTP/2 multiplexing.

The right fix is aligning **both** sides: keep `ClientParameters.Time >= EnforcementPolicy.MinTime` (with comfortable margin for jitter) and match `PermitWithoutStream` across client, server, and any L7 proxy such as Envoy.

## Verified Fix: Aligning Client and Server Keepalive Policies

Below is the Unified Diff aligning our Go gRPC server and client keepalive configuration so `Client.Time` (`60s`) safely exceeds `Server.MinTime` (`30s`), and pings only fire when active streams exist (`PermitWithoutStream: false`).

```diff
--- a/pkg/grpc/keepalive_config.go
+++ b/pkg/grpc/keepalive_config.go
@@ -14,24 +14,24 @@ func NewServerKeepaliveOptions() []grpc.ServerOption {
 	return []grpc.ServerOption{
 		grpc.KeepaliveEnforcementPolicy(keepalive.EnforcementPolicy{
-			MinTime:             300 * time.Second,
+			MinTime:             30 * time.Second,
 			PermitWithoutStream: false,
 		}),
 		grpc.KeepaliveParams(keepalive.ServerParameters{
 			MaxConnectionIdle:     15 * time.Minute,
 			MaxConnectionAge:      30 * time.Minute,
 			MaxConnectionAgeGrace: 10 * time.Second,
-			Time:                  2 * time.Hour,
+			Time:                  120 * time.Second,
 			Timeout:               20 * time.Second,
 		}),
 	}
 }
 
 func NewClientDialOptions() []grpc.DialOption {
 	return []grpc.DialOption{
 		grpc.WithKeepaliveParams(keepalive.ClientParameters{
-			Time:                10 * time.Second,
+			Time:                60 * time.Second,
 			Timeout:             20 * time.Second,
-			PermitWithoutStream: true,
+			PermitWithoutStream: false,
 		}),
 	}
 }
```

### Parameter Alignment Summary

| Parameter | Misconfigured Value | Aligned Production Value | Why It Matters |
| :--- | :--- | :--- | :--- |
| Server `EnforcementPolicy.MinTime` | `300s` (default) | `30s` | Allows 60s client pings without strike |
| Client `ClientParameters.Time` | `10s` | `60s` | Safely above server `MinTime` (2x margin) |
| `PermitWithoutStream` | `true` (client) / `false` (server) | `false` on both | Eliminates idle-channel ping storms |
| `Timeout` | `20s` | `20s` | Detects dead TCP paths within 20s |

## Verification via CLI and Live Network Inspection

After rolling out the updated keepalive configuration, verify active TCP sockets, confirm zero `ENHANCE_YOUR_CALM` logs, and inspect HTTP/2 `PING` cadence with `kubectl`, `ss`, `tcpdump`, and Prometheus metrics via `curl`:

```bash
# 1. Confirm zero GOAWAY / too_many_pings errors across client pods
kubectl logs -l app=payment-gateway --since=15m | grep -E "ENHANCE_YOUR_CALM|too_many_pings"

# 2. Inspect established gRPC sockets and verify connection stability (no rapid SYN Churn)
ss -tanp | grep 9090

# 3. Verify HTTP/2 PING frames occur only on active streams at >= 60s intervals
tcpdump -i eth0 -nn port 9090 -c 20

# 4. Query gRPC client/server metrics endpoint to confirm zero transport closures
curl -s http://localhost:9102/metrics | grep -E "grpc_client_started_total|grpc_server_handled_total"
```

## When NOT to Use Aggressive Client Keepalive (Trade-offs)

- **Large multi-tenant fleets with uncoordinated servers**: Lowering `ClientParameters.Time` below the server's `EnforcementPolicy.MinTime` (default `5m` in `grpc-go`) triggers immediate `ENHANCE_YOUR_CALM` evictions and reconnect storms across every pod simultaneously.
- **Public APIs or untrusted clients**: Do not set `EnforcementPolicy.MinTime` to `1s` or `PermitWithoutStream: true` on internet-facing servers—attackers can flood idle HTTP/2 `PING` frames and burn server CPU/bandwidth.
- **Proxy layer mismatch**: When Envoy, Istio, or AWS NLB sits between client and server, ensure intermediate HTTP/2 idle timeouts and ping limits align with both endpoints.

> Reference: [gRPC Go Keepalive Package & EnforcementPolicy Documentation](https://pkg.go.dev/google.golang.org/grpc/keepalive) and [gRPC Core Keepalive User Guide](https://grpc.io/docs/guides/keepalive/) (2026-12-23 verified)
