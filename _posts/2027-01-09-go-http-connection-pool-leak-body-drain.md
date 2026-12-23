---
pair_id: pair_20270109
layout: post
title: "Fixing Go net/http Pool Leaks: Body Drain & Transport"
date: 2027-01-09 10:21:38 +0900
category: "Systems & Networking"
tags: ["Go", "HTTP", "ConnectionPool", "Networking", "TIME_WAIT", "Performance"]
verification_date: "2026-12-23"
fact_check_sources: ["https://pkg.go.dev/net/http", "https://pkg.go.dev/io#Discard"]
---

In high-throughput Go microservices, calling `defer resp.Body.Close()` is widely assumed to be sufficient for HTTP/1.1 keep-alive connection reuse. Yet under sustained concurrency, pods routinely exhaust ephemeral ports (`EADDRNOTAVAIL`), pile up thousands of `TIME_WAIT` sockets, and suffer recurring TLS handshake latency spikes. The hidden culprit is a combination of two `net/http` behaviors: `http.DefaultTransport` caps `MaxIdleConnsPerHost` at **2**, and `http.Transport` **refuses to return a TCP connection to the idle pool unless the response body is drained to `io.EOF`** before `Close()`.

![Go net/http Connection Pool Leak and Reuse Lifecycle](/assets/images/go_http_connection_pool_leak.png)

## Raw Production Incident Log

During a webhook fan-out surge in a Go notification worker calling an internal partner gateway over HTTP/1.1, kernel socket counts surged past 25,000 `TIME_WAIT` entries and outbound calls failed with `cannot assign requested address`:

```text
2026-12-14T15:44:08.312Z ERROR worker/dispatcher.go:118 failed to dispatch webhook:
  Post "https://partner-gw.internal:8443/v1/events":
  dial tcp 10.24.41.19:8443: connect: cannot assign requested address
2026-12-14T15:44:08.590Z WARN  runtime/metrics: goroutines=412 open_fds=1984
  tcp_time_wait=26410 tls_handshakes_per_sec=1420
```

Notice that `tls_handshakes_per_sec` reached `1,420` even though all requests targeted a single upstream host (`partner-gw.internal:8443`). Instead of reusing persistent TLS connections, the Go worker was opening and closing a brand-new TCP socket on nearly every request.

## Root Cause Analysis: Two Traps in Go's `http.DefaultTransport`

Two independent mechanisms prevented connection pooling from working:

1. **Unread Response Body Prevents Connection Recycling**: In Go's `net/http` HTTP/1.1 transport, calling `resp.Body.Close()` without reading the entire payload leaves unread bytes sitting on the TCP stream. Because returning a dirty socket to the pool would corrupt the next HTTP request on that connection, `http.Transport` immediately closes the underlying socket instead of caching it. Even when the caller only needs `resp.StatusCode` (for instance, checking `200 OK` vs `500`), skipping `io.Copy(io.Discard, resp.Body)` forces a full TCP teardown (`FIN` -> `TIME_WAIT`).
2. **`http.DefaultTransport` Limits `MaxIdleConnsPerHost` to `2`**: Go's global `http.DefaultTransport` sets `MaxIdleConns: 100` across all hosts, but `MaxIdleConnsPerHost` defaults to just **2**. When 200 concurrent goroutines call the same downstream service and finish their requests within milliseconds of each other, 198 of those 200 connections are immediately closed rather than pooled, causing constant TCP + TLS re-dialing and ephemeral port exhaustion.

## Why Simply Raising Linux `ip_local_port_range` Fails (Wrong Fix)

Expanding `/proc/sys/net/ipv4/ip_local_port_range` or enabling `tcp_tw_reuse` only treats the symptom temporarily while keeping 1,400+ redundant TLS handshakes per second active. That wastes CPU on cryptographic handshakes and adds tail latency to every request. Worse, calling `http.Get()` or `http.DefaultClient` leaves requests with zero timeout (`Timeout: 0`), risking permanent goroutine leaks if an upstream hangs.

The proper architectural fix is configuring a dedicated `http.Client` with a tuned `http.Transport` (`MaxIdleConnsPerHost: 100`, `IdleConnTimeout: 90s`, explicit `Timeout`) **and** draining unread response bodies with `io.Copy(io.Discard, resp.Body)` before `resp.Body.Close()`.

### `net/http` Transport Tuning Summary

| Setting | `http.DefaultTransport` | Production Tuned Transport | Why It Matters |
| :--- | :--- | :--- | :--- |
| `MaxIdleConnsPerHost` | `2` | `100` | Retains idle sockets for single-host fan-out |
| `MaxIdleConns` | `100` | `200` | Global idle pool cap across all hosts |
| `IdleConnTimeout` | `90s` | `60s` | Closes idle connections cleanly before LB timeout |
| `Client.Timeout` | `0` (infinite) | `10s` | Prevents hung goroutines on stalled upstreams |
| Body Drain | `resp.Body.Close()` only | `io.Copy(io.Discard, resp.Body)` + `Close()` | Guarantees `io.EOF` so connection re-enters pool |

## Verified Fix: Custom Transport and Body Draining

Below is the Unified Diff replacing `http.DefaultClient` and un-drained `Close()` calls with a shared, pooled `http.Client` and explicit `io.Copy(io.Discard, resp.Body)` draining:

```diff
--- a/pkg/http/client.go
+++ b/pkg/http/client.go
@@ -12,7 +12,14 @@ func FetchStatus(ctx context.Context, url string) (int, error) {
-	resp, err := http.Get(url)
+	req, err := http.NewRequestWithContext(ctx, http.MethodGet, url, nil)
 	if err != nil {
 		return 0, err
 	}
-	defer resp.Body.Close()
+	resp, err := sharedClient.Do(req)
+	if err != nil {
+		return 0, err
+	}
+	defer func() {
+		_, _ = io.Copy(io.Discard, resp.Body)
+		_ = resp.Body.Close()
+	}()
 	return resp.StatusCode, nil
 }
```

In package initialization, `sharedClient` uses a custom `&http.Transport{MaxIdleConns: 200, MaxIdleConnsPerHost: 100, IdleConnTimeout: 60 * time.Second}` and `Timeout: 10 * time.Second`.

## Verification via CLI (`ss`, `curl`, and Go `pprof`)

After deploying the updated transport and body-draining handler, confirm that `TIME_WAIT` socket counts drop sharply, `ESTABLISHED` connections stay pooled, and goroutine counts remain flat under load using `ss` and `curl`:

```bash
# 1. Monitor socket states toward upstream port 8443 (ESTABLISHED reused vs minimal TIME_WAIT)
ss -tan state time-wait '( dport = :8443 )' | wc -l
ss -tan state established '( dport = :8443 )' | wc -l

# 2. Inspect Go runtime goroutine count via pprof debug endpoint
curl -s "http://localhost:6060/debug/pprof/goroutine?debug=1" | head -n 5
```

## When NOT to Drain Unbounded Bodies (Trade-offs)

- **Huge or malicious response payloads**: Calling `io.Copy(io.Discard, resp.Body)` on a 500 MiB download just to reuse a socket wastes network bandwidth and stalls the goroutine. Bound the drain with `io.Copy(io.Discard, io.LimitReader(resp.Body, 1<<20))` (1 MiB) and let oversized bodies close cleanly.
- **No `Timeout` on shared client**: Never share a custom `http.Client` with default `Timeout: 0` against external APIs; a single hung endpoint will exhaust goroutines across the entire service.
- **HTTP/2 multiplexing note**: Over HTTP/2, Go multiplexes concurrent requests over fewer TCP sockets, so tuning `MaxIdleConnsPerHost` matters most for HTTP/1.1 upstreams.

> Reference: [Go net/http Package Documentation (`Transport` & `MaxIdleConnsPerHost`)](https://pkg.go.dev/net/http) and [Go io.Discard Official Spec](https://pkg.go.dev/io#Discard) (2026-12-23 verified)
