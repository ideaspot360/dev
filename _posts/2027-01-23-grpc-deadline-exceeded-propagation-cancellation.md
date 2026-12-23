---
layout: post
title: "Fixing gRPC DEADLINE_EXCEEDED (Code 4) Context Leaks"
date: 2027-01-23 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["grpc", "http2", "microservices", "timeout", "troubleshooting"]
pair_id: pair_20270123
verification_date: "2026-12-23"
fact_check_sources:
  - "https://grpc.io/docs/guides/deadlines/"
  - "https://grpc.io/docs/guides/status-codes/"
description: "Why gRPC calls fail with DEADLINE_EXCEEDED (Code 4), how HTTP/2 grpc-timeout propagates across services, and how to stop zombie downstream writes via context cancellation."
---

In microservice architectures built on gRPC over HTTP/2, transient latency spikes often trigger cascading `DEADLINE_EXCEEDED` (Status Code `4`) failures. What makes these outages especially dangerous is not just the timeout returned to the caller—it is **zombie server work**. When intermediate services break context propagation (for example, by calling downstream RPCs with `context.Background()` instead of the incoming request context), downstream services keep executing expensive database writes long after the client has already timed out and retried.

## Raw Error Signature

In Go, Java, or Python gRPC clients and gateway logs, the failure surfaces with status code `4` (`DeadlineExceeded`) and HTTP/2 stream cancellation:

```text
rpc error: code = DeadlineExceeded desc = context deadline exceeded
[order-service] upstream call failed: peer=payment-service:50051 status=DEADLINE_EXCEEDED(4) elapsed=2001ms
[payment-service] ERROR: client canceled stream (HTTP/2 RST_STREAM), yet DB charge transaction committed 1.4s later
```

Notice the critical warning in the final log line: per the official gRPC specification, for state-changing RPCs, `DEADLINE_EXCEEDED` **may be returned even if the operation succeeded on the server**—making idempotency keys and context propagation mandatory.

![gRPC DEADLINE_EXCEEDED Code 4 Propagation and Context Cancellation](/assets/images/grpc-deadline-exceeded-propagation-diagram.png)

## Root Cause: Broken Deadline Propagation & Unchecked `ctx.Done()`

When a gRPC client specifies a deadline, the runtime serializes the remaining budget as an absolute timestamp converted into the HTTP/2 header `grpc-timeout` (for example, `2000m` for 2,000 milliseconds):

1. **Missing Outgoing Context Propagation**: If Service A receives an RPC with `1,650ms` remaining but calls Service B using a fresh `context.Background()`, Service B never receives the `grpc-timeout` header. It runs with no deadline or a longer default timeout, starving worker pools and causing duplicate work after retries.
2. **Server Ignores Cancellation**: Even when the deadline arrives intact and HTTP/2 delivers `RST_STREAM`, the gRPC server cannot forcibly kill arbitrary application threads. If Service B never passes `ctx` into SQL drivers (`QueryContext`, `ExecContext`) or never checks `ctx.Err()` / `ctx.Done()`, the database transaction still completes after the caller gave up.
3. **Unrealistic Timeout Budgets**: Retrying aggressively with short fixed timeouts amplifies load on an already congested downstream service, turning a brief GC pause into a self-inflicted retry storm.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Raising every client timeout blindly to `60s` or retrying `DEADLINE_EXCEEDED` without backoff/idempotency keys. Raising timeouts holds HTTP/2 streams and threads open during outages, exhausting concurrency limits faster. Blind retries on non-idempotent writes risk double-charging users.
* **Production Fix**: Always set an explicit deadline at the edge, **propagate the incoming `ctx`** through every downstream gRPC and database call (clamping sub-calls to a shorter sub-budget if needed), pass idempotency keys on mutating RPCs, and use bounded retries with exponential backoff and jitter only for idempotent operations.

## Code Diff & Verification

Fix broken context propagation in a Go gRPC handler so the caller's remaining deadline cascades to downstream services and aborts cleanly on expiration:

```diff
--- a/internal/order/handler.go
+++ b/internal/order/handler.go
@@ -42,5 +42,7 @@
 func (s *OrderServer) CreateOrder(ctx context.Context, req *pb.OrderReq) (*pb.OrderResp, error) {
-    payResp, err := s.paymentClient.Charge(context.Background(), &pb.ChargeReq{
+    payCtx, cancel := context.WithTimeout(ctx, 1200*time.Millisecond)
+    defer cancel()
+    payResp, err := s.paymentClient.Charge(payCtx, &pb.ChargeReq{
         OrderId: req.OrderId,
         Amount:  req.Amount,
     })
```

Passing `ctx` as the parent of `context.WithTimeout` guarantees that `payCtx` inherits whichever deadline is **sooner**: the caller's remaining budget or `1200ms`. Inside `payment-service`, pass that same `ctx` to `db.ExecContext(ctx, ...)` so canceled HTTP/2 streams immediately abort pending database queries.

Verify deadline enforcement and status codes directly using `grpcurl`:

```bash
grpcurl -plaintext -max-time 0.1 -d '{"order_id":"test-1"}' localhost:50051 order.OrderService/CreateOrder
curl -s "http://localhost:9090/metrics" | grep -E "grpc_server_handled_total.*DeadlineExceeded"
```

For continuous observability in Prometheus (`go-grpc-prometheus` or OpenTelemetry metrics), monitor the `DeadlineExceeded` error ratio per RPC method:

```promql
sum by (grpc_service, grpc_method) (
  rate(grpc_server_handled_total{grpc_code="DeadlineExceeded"}[5m])
)
/
clamp_min(sum by (grpc_service, grpc_method) (rate(grpc_server_handled_total[5m])), 1)
```

Alerting on rising `DeadlineExceeded` ratios per method—alongside verifying `ctx.Done()` propagation in distributed traces—catches downstream latency regressions and zombie RPC work before they cascade across the fleet.

## When NOT to Propagate Caller Context Blindly (Trade-offs)

- **Must-complete post-commit side effects**: Audit logs, outbox events, or compensating rollback transactions should **not** be abruptly canceled just because the client's HTTP/2 stream timed out right after a commit. Run those inside a detached context with its own bounded timeout (e.g., `context.WithoutCancel(ctx)` plus `context.WithTimeout` in Go 1.21+).
- **Shared connection warmups or background cache refreshes**: Passing a short request deadline into a shared singleflight cache loader lets one impatient caller abort a refresh needed by dozens of concurrent requests.
- **Non-idempotent retries on `DEADLINE_EXCEEDED`**: Because status code `4` may return even when the server already committed the write, never enable automatic retries without server-side idempotency keys.

## References

* [gRPC Official Docs — Deadlines](https://grpc.io/docs/guides/deadlines/)
* [gRPC Official Docs — Status Codes (`DEADLINE_EXCEEDED = 4`)](https://grpc.io/docs/guides/status-codes/)
