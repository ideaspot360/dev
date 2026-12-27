---
date: 2026-12-28 10:34:51 +0900
layout: post
title: "Fixing gRPC RESOURCE_EXHAUSTED MaxRecvMsgSize Errors"
category: Systems & Networking
tags: [gRPC, Go, RESOURCE_EXHAUSTED, MaxRecvMsgSize, Envoy, Protobuf, Troubleshooting]
pair_id: "pair_20261228"
fact_check_sources:
  - "https://pkg.go.dev/google.golang.org/grpc#MaxRecvMsgSize"
  - "https://pkg.go.dev/google.golang.org/grpc#MaxCallRecvMsgSize"
verification_date: "2026-12-23"
---

A gRPC microservice works flawlessly in staging for months, then suddenly fails in production when a batch endpoint returns a larger Protobuf payload. Instead of a timeout or HTTP `413`, callers receive `code = ResourceExhausted` with `grpc: received message larger than max (6291456 vs. 4194304)`.

> Reference: gRPC-Go Official Docs `MaxRecvMsgSize` and `MaxCallRecvMsgSize` (https://pkg.go.dev/google.golang.org/grpc#MaxRecvMsgSize)

```text
rpc error: code = ResourceExhausted desc = grpc: received message larger than max (6291456 vs. 4194304)
```

## 1. Root Cause Analysis: The 4 MiB Default Ceiling

In `google.golang.org/grpc` (and across official gRPC implementations), the default maximum receive message size is strictly **4 MiB (`4,194,304` bytes)**.

Crucially, **both ends** of an RPC enforce independent limits:

1. **Server receive limit (`grpc.MaxRecvMsgSize`)**: Caps incoming request Protobuf frames at `4,194,304` bytes by default.
2. **Client receive limit (`grpc.MaxCallRecvMsgSize`)**: Caps incoming response Protobuf frames at `4,194,304` bytes by default.
3. **Send limits (`MaxSendMsgSize` / `MaxCallSendMsgSize`)**: By default, gRPC-Go sets no restrictive send cap (or defaults to `math.MaxInt32` on server send), meaning a server may happily serialize and transmit a `6 MiB` response—only for the receiving client to reject it with `RESOURCE_EXHAUSTED`!

Furthermore, if an Envoy sidecar, AWS ALB, or Kubernetes NGINX Ingress sits between client and server, intermediate proxies also enforce HTTP/2 frame or body limits that can truncate large unary payloads before they reach your Go binary. For example, NGINX Ingress rejects request bodies above `1m` by default (`nginx.ingress.kubernetes.io/proxy-body-size`) with HTTP `413` before gRPC ever sees the frame, while Envoy filters and gRPC-Web gateways enforce their own buffer caps. Aligning your Go server/client options without checking the proxy layer leaves half the pipeline broken.

To prevent memory spikes when raising limits to `16 MiB` or `32 MiB` under concurrent traffic, also avoid allocating giant slices in every handler: reuse `sync.Pool` buffers where appropriate, enforce strict request timeouts (`context.WithTimeout`), and tune HTTP/2 flow-control windows (`grpc.InitialWindowSize` and `grpc.InitialConnWindowSize`) if high-latency links throttle large transfers.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams see `received message larger than max`, two common mistakes leave the incident unresolved:

1. **Raising `grpc.MaxRecvMsgSize` only on the server**: If the failure happens on a **large response** (`6 MiB` returned from server to client), raising the server's `MaxRecvMsgSize` has zero effect because the **client** is the side rejecting the incoming response.
2. **Setting limits to `math.MaxInt32` (`2 GiB`) blindly**: Unbounded Protobuf allocation lets a single malformed or abusive RPC allocate gigabytes of heap before validation, turning a harmless `RESOURCE_EXHAUSTED` rejection into a pod-wide `OOMKilled` (`Exit Code 137`) crash.

## 3. Production Fix: Symmetric Limits + Streaming Alternative

First, decide whether the payload truly belongs in a single unary message. For exports or bulk syncs above 10-20 MiB, **gRPC server-side streaming** (`stream ExportChunk`) keeps memory constant per chunk and avoids head-of-line blocking on HTTP/2 connections.

When unary messages legitimately reach 16-32 MiB, configure **matching** bounded limits on both the Go gRPC server and client (`16 * 1024 * 1024` = `16 MiB`):

```diff
--- a/cmd/server/main.go
+++ b/cmd/server/main.go
@@ -1,1 +1,5 @@
-s := grpc.NewServer()
+const maxMsgBytes = 16 * 1024 * 1024 // 16 MiB bounded ceiling
+s := grpc.NewServer(
+	grpc.MaxRecvMsgSize(maxMsgBytes),
+	grpc.MaxSendMsgSize(maxMsgBytes),
+)
```

And align the Go client using `grpc.WithDefaultCallOptions` in `grpc.NewClient`:

```go
package client

import (
	"google.golang.org/grpc"
	"google.golang.org/grpc/credentials/insecure"
)

func NewAlignedConn(target string) (*grpc.ClientConn, error) {
	const maxMsgBytes = 16 * 1024 * 1024 // 16 MiB
	return grpc.NewClient(
		target,
		grpc.WithTransportCredentials(insecure.NewCredentials()),
		grpc.WithDefaultCallOptions(
			grpc.MaxCallRecvMsgSize(maxMsgBytes),
			grpc.MaxCallSendMsgSize(maxMsgBytes),
		),
	)
}
```

### Verification Commands

Test the updated unary RPC with `grpcurl` using a payload larger than `4 MiB` (`4194304` bytes) and confirm `OK` instead of `RESOURCE_EXHAUSTED`:

```bash
grpcurl -plaintext -max-msg-sz 16777216 -d @ localhost:50051 orders.v1.OrderService/BatchImport < large_payload.json
kubectl logs deploy/orders-grpc --tail=50 | grep -i "ResourceExhausted"
```

## 4. When NOT to Raise `MaxRecvMsgSize` (Failure Conditions & Trade-offs)

- **Unbounded bulk exports or file uploads**: Raising unary limits to `100 MiB+` ties up HTTP/2 streams, causes head-of-line blocking, and inflates per-request heap allocation—increasing GC pressure and OOM risk. Use **gRPC streaming** or presigned object storage URLs instead.
- **Memory-constrained sidecars or small pods**: A `32 MiB` limit with 50 concurrent RPCs can buffer over `1.6 GiB` of decoded Protobuf payloads in flight. Always size limits against worst-case concurrency and container `GOMEMLIMIT`.
- **Upstream proxy mismatch**: Raising Go limits alone fails when Envoy, ALB, or NGINX Ingress (`proxy-body-size` default `1m`) enforces a smaller cap in front of the service.

*(Note: Default `4 MiB` limits and option signatures follow official `google.golang.org/grpc` GoDoc specifications.)*

## 5. Summary

1. gRPC-Go enforces a **4 MiB (`4,194,304` bytes)** default `MaxRecvMsgSize` on servers and `MaxCallRecvMsgSize` on clients.
2. Always configure matching, bounded limits (such as `16 MiB` or `32 MiB`) on **both** sender and receiver—and check any Envoy/Ingress body limits in between.
3. For unbounded bulk transfers, prefer **gRPC streaming** over raising unary message limits to hundreds of megabytes.

---

## Related Troubleshooting Guides

- [Resolving gRPC HTTP/2 Flow Control Window Exhaustion and Stream Deadlocks Under High-Throughput Streaming](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/30/grpc-http2-flow-control-window-exhaustion-stream-deadlock.html)
- [About](https://dev.ideaspot360.com/about.html)
- [Contact](https://dev.ideaspot360.com/contact.html)
