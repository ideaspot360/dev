---
date: 2026-12-22 10:43:17 +0900
layout: post
title: "Resolving Go net/http EOF and Connection Reset Errors Under Keep-Alive Idle Timeout Races"
category: Cloud & DevOps
tags: [Go, net/http, Keep-Alive, EOF, AWS ALB, Nginx, Connection Pool, Troubleshooting]
pair_id: "pair_20261222"
fact_check_sources:
  - "https://pkg.go.dev/net/http#Transport"
  - "https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#connection-idle-timeout"
  - "https://nginx.org/en/docs/http/ngx_http_core_module.html#keepalive_timeout"
verification_date: "2026-12-14"
---

Intermittent `EOF` and `read: connection reset by peer` errors in Go microservices often appear without any CPU spike, memory leak, or application crash on the upstream server. When traffic drops slightly or bursts unevenly, `POST` and `PATCH` calls suddenly fail while `GET` endpoints seem mostly unaffected.

In almost every production case involving AWS Application Load Balancers (ALB), Nginx, or Envoy in front of an HTTP/1.1 backend, the root cause is a **Keep-Alive idle timeout race** between the Go client's `http.Transport` and the server-side proxy.

> Reference: Go standard library `net/http` Official Docs(https://pkg.go.dev/net/http#Transport) and AWS Elastic Load Balancing Official Docs(https://docs.aws.amazon.com/elasticloadbalancing/latest/application/application-load-balancers.html#connection-idle-timeout)

## 1. Why the Idle Timeout Race Happens

HTTP/1.1 persistent connections (Keep-Alive) reuse TCP sockets across requests to avoid repeated TCP 3-way and TLS handshakes. However, both sides of the connection maintain independent timers for how long an idle socket may remain open:

| Component | Parameter / Setting | Default Value | Behavior on Expiry |
| :--- | :--- | :--- | :--- |
| **Go `http.Transport`** | `IdleConnTimeout` | `90s` | Closes idle client socket |
| **AWS ALB** | `idle_timeout.timeout_seconds` | `60s` | Sends TCP `FIN` (or `RST`) to client |
| **Nginx (`ngx_http_core_module`)** | `keepalive_timeout` | `75s` (often `65s` in templates) | Closes idle keep-alive connection |

Because Go's default `IdleConnTimeout` (`90s`) is **longer** than AWS ALB (`60s`) and Nginx (`65s` or `75s`), a socket sitting idle for 60 seconds is closed by the proxy while Go's `http.Transport` still considers it healthy in its idle connection pool.

When a new goroutine borrows that pooled socket at the exact millisecond the proxy's `FIN` packet is in flight across the network:

1. The Go client writes the HTTP request bytes into its local kernel socket buffer and succeeds immediately (`write()` returns no error because the `FIN` has not been processed yet).
2. The proxy receives data on a socket it already closed and replies with a TCP `RST`, or closes the stream before sending a response.
3. Go's `bufio.Reader` attempts to read the HTTP status line and receives `io.EOF` or `ECONNRESET` (`read: connection reset by peer`).

## 2. Why `GET` Survives While `POST` Fails

You may wonder why health checks or `GET` requests rarely surface this race condition in logs.

Go's `net/http` `Transport` checks `Request.isReplayable()` before retrying a failed request on a reused idle connection. Standard idempotent methods without a body (`GET`, `HEAD`, `OPTIONS`, `TRACE`) are automatically retried on a fresh TCP connection when an idle connection returns `EOF`.

By contrast, `POST`, `PUT`, and `PATCH` requests—or any request where bytes from the request body have already been written to the wire—cannot be safely retried automatically unless the request is explicitly marked idempotent (for example, via `Idempotency-Key` or `X-Idempotency-Key` headers with a `GetBody` function). Otherwise, `net/http` aborts and surfaces the `EOF` directly to your caller.

## 3. Why Naive Fixes Fail (Wrong Fix)

When `EOF` errors first appear, two tempting workarounds frequently make production incidents worse:

1. **Disabling Keep-Alive (`DisableKeepAlives: true`)**: Opening a fresh TCP and TLS connection on every request eliminates stale pooled sockets, but immediately spikes p99 latency and exhausts ephemeral ports (`TIME_WAIT` saturation) under moderate QPS.
2. **Blindly retrying `POST` in application middleware**: Wrapping `http.Client.Do` in a generic retry loop when the server actually processed the first request before the socket reset causes duplicate payments, duplicate orders, or non-idempotent state corruption.

## 4. Hidden Bottleneck: `MaxIdleConnsPerHost = 2`

Even when you tune timeouts, Go's `http.DefaultTransport` has a second major trap for microservice-to-microservice communication:

```go
// Standard library defaults in net/http (DefaultMaxIdleConnsPerHost = 2)
var DefaultTransport RoundTripper = &Transport{
    MaxIdleConns:          100,
    IdleConnTimeout:       90 * time.Second,
    TLSHandshakeTimeout:   10 * time.Second,
    ExpectContinueTimeout: 1 * time.Second,
    // MaxIdleConnsPerHost defaults to 2 when unset (0)
}
```

If `MaxIdleConnsPerHost` is left at `0`, `net/http` falls back to `DefaultMaxIdleConnsPerHost`, which is **2**. Under 100 concurrent goroutines calling the same upstream host:

- Only 2 connections are kept in the idle pool after a burst finishes.
- The other 98 connections are closed immediately after each response (`TIME_WAIT` accumulation), forcing constant TCP/TLS handshakes and increasing tail latency.

## 5. Production Fix: Client Transport Alignment

The rule of thumb for HTTP/1.1 Keep-Alive pools is simple: **the client's `IdleConnTimeout` must always be strictly shorter than the shortest upstream proxy timeout** (with a 10 to 15 second safety margin for network jitter).

```diff
--- a/httpclient/client.go
+++ b/httpclient/client.go
@@ -1,5 +1,5 @@
 transport := &http.Transport{
 	MaxIdleConns:        100,
-	MaxIdleConnsPerHost: 2,
-	IdleConnTimeout:     90 * time.Second,
+	MaxIdleConnsPerHost: 100,
+	IdleConnTimeout:     45 * time.Second,
 }
```

```go
package httpclient

import (
	"net"
	"net/http"
	"time"
)

// NewAlignedClient returns an http.Client whose idle pool expires before
// typical 60s (AWS ALB) or 65s-75s (Nginx) upstream idle timeouts.
func NewAlignedClient() *http.Client {
	dialer := &net.Dialer{
		Timeout:   5 * time.Second,
		KeepAlive: 30 * time.Second,
	}

	transport := &http.Transport{
		Proxy:                 http.ProxyFromEnvironment,
		DialContext:           dialer.DialContext,
		ForceAttemptHTTP2:     true,
		MaxIdleConns:          200,
		MaxIdleConnsPerHost:   100,
		MaxConnsPerHost:       0,
		IdleConnTimeout:       45 * time.Second, // Strictly < 60s ALB / 65s Nginx
		TLSHandshakeTimeout:   5 * time.Second,
		ExpectContinueTimeout: 1 * time.Second,
		ResponseHeaderTimeout: 15 * time.Second,
	}

	return &http.Client{
		Transport: transport,
		Timeout:   30 * time.Second,
	}
}
```

### Key Configuration Checklist

1. **Always create a dedicated `http.Client` and `http.Transport` per service**: Never mutate `http.DefaultTransport` globally if third-party SDKs share it, and never allocate a new `http.Client` per request (which leaks file descriptors and disables connection pooling).
2. **Set `IdleConnTimeout` below the upstream limit**: Use `45s` against a `60s` AWS ALB or `65s` Nginx upstream.
3. **Raise `MaxIdleConnsPerHost`**: Match `MaxIdleConnsPerHost` to your expected steady-state concurrency per downstream host (such as `50` or `100`) so sockets are reused cleanly without `TIME_WAIT` port exhaustion.
4. **Always drain and close `resp.Body`**: A connection is only returned to Go's idle pool if the response body is read to `EOF` and closed (`io.Copy(io.Discard, resp.Body)` followed by `resp.Body.Close()`).

### Verification After Deployment

Confirm that `TIME_WAIT` socket churn drops and persistent connections are reused cleanly on the client host:

```bash
ss -tan state time-wait | wc -l
curl -sI -w "time_connect=%{time_connect} time_starttransfer=%{time_starttransfer}\n" https://api.example.internal/healthz
```

## 6. Summary

Random `EOF` errors on Go HTTP calls are rarely mysterious network flakiness—they are almost always deterministic Keep-Alive timer races combined with a 2-connection-per-host default pool limit. By aligning `IdleConnTimeout` strictly below your load balancer's idle timeout and sizing `MaxIdleConnsPerHost` for your concurrency profile, you eliminate both stale-socket races and unnecessary TCP/TLS churn.

---

## Related Troubleshooting Guides

- [Preventing Go OOMKilled (137) with GOMEMLIMIT and cgroup v2](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/23/go-gomemlimit-cgroup-v2-oomkilled.html)
- [Fixing Go Goroutine Leaks and Unbuffered Channel Deadlocks](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/19/go-goroutine-leak-unbuffered-channel-deadlock.html)
- [Resolving Linux TCP TIME_WAIT Port Exhaustion (EADDRNOTAVAIL)](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/06/linux-tcp-timewait-port-exhaustion-eaddrnotavail.html)
- [Resolving Linux Too Many Open Files (EMFILE & ENFILE) with systemd LimitNOFILE](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/15/linux-fd-exhaustion-emfile-systemd-limitnofile.html)
