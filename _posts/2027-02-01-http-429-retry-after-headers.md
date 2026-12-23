---
layout: post
title: "Fixing HTTP 429 Loops with Retry-After and Jitter"
date: 2027-02-01 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["http", "429", "ratelimit", "retry-after", "api"]
pair_id: pair_20270201
verification_date: "2026-12-23"
fact_check_sources:
  - "https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429"
  - "https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3"
description: "How HTTP 429 Too Many Requests and the RFC 9110 Retry-After header (delay-seconds vs HTTP-date) work, why naive retries prolong outages, and how to parse Retry-After safely with jitter."
---

When a downstream SaaS API or internal gateway enforces rate limits, it rejects excess traffic with **`HTTP 429 Too Many Requests`** (standardized in RFC 6585). Yet many production outages get **worse** right after a `429` spike because clients ignore the **`Retry-After`** header and immediately retry on a fixed timer—keeping the server pinned above its quota window continuously.

## Raw Error Signature

In HTTP client logs and API gateway metrics, ignored `Retry-After` headers produce tight loops of consecutive `429` failures:

```text
ERROR: httpx.HTTPStatusError: Client error '429 Too Many Requests' for url 'https://api.example.com/v1/events'
[client] response headers: HTTP/1.1 429 Too Many Requests | Retry-After: 60
[client] Retrying in 1.0s (attempt 1/5) -> HTTP 429 Too Many Requests
[client] Retrying in 1.0s (attempt 2/5) -> HTTP 429 Too Many Requests
```

![HTTP 429 Too Many Requests & Retry-After (RFC 6585 / 9110)](/assets/images/http-429-retry-after-headers-diagram.png)

## Root Cause: Two `Retry-After` Formats and Herd Synchronization

Under **RFC 9110 §10.2.3** (*HTTP Semantics*), the `Retry-After` header can be sent with `429`, `503`, and `3xx` responses in **two valid formats**:

1. **`delay-seconds`**: A non-negative decimal integer indicating how many seconds to wait starting from when the response was received (for example, `Retry-After: 60`).
2. **`HTTP-date`**: An absolute timestamp formatted as an IMF-fixdate in GMT/UTC (for example, `Retry-After: Fri, 31 Dec 1999 23:59:59 GMT`). Clients that only call `int(header)` crash with `ValueError` or silently fall back to `0` seconds when an API switches to `HTTP-date`.
3. **Synchronized Retry Waves**: Even when clients parse `Retry-After: 60` correctly, if `500` workers all hit the rate limit during the same second and wait **exactly** `60.0s`, they wake up in lockstep and trigger another `429` wave sixty seconds later.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Retrying `429` with `time.sleep(1.0)`, raising client concurrency, or assuming `Retry-After` is always an integer. Fixed 1-second retries burn through your retry budget before the quota window even resets, and integer-only parsers fail on `HTTP-date` responses.
* **Production Fix**: Parse **both** `delay-seconds` and `HTTP-date` (`email.utils.parsedate_to_datetime` in Python, clamping negative deltas caused by clock skew to `0`), cap maximum wait time so worker threads do not hang indefinitely, fall back to exponential backoff when `Retry-After` is omitted, and add **jitter** (for example, ±20%) to break synchronized herd wake-ups.

## Code Diff & Verification

Replace a hardcoded `1.0s` retry sleep with an RFC 9110-compliant `Retry-After` parser plus jitter:

```diff
--- a/src/api_client.py
+++ b/src/api_client.py
@@ -24,3 +24,9 @@
 if resp.status_code == 429:
-    time.sleep(1.0)
+    delay = parse_retry_after(resp.headers.get("Retry-After"))
+    if delay is None:
+        delay = min(60.0, 1.0 * (2 ** attempt))
+    else:
+        delay = min(delay, 60.0)
+    delay = random.uniform(delay * 0.8, delay * 1.2)
+    time.sleep(delay)
     return retry()
```

Verify the live response status code and `Retry-After` header directly from the CLI:

```bash
curl -sI "https://api.example.com/v1/events" | grep -iE "^HTTP/|retry-after"
```

When handling `HTTP-date` values in Python, ensure you compare against `datetime.now(timezone.utc)` so timezone-naive arithmetic never throws `TypeError` or miscalculates offsets by hours. Also check your HTTP client library's default timeout: if `Retry-After: 120` exceeds a synchronous request budget, fail fast and push the job onto an asynchronous retry queue instead of blocking a web worker thread for two minutes.

In Prometheus, monitor `429` response rates from your gateway or Ingress controller (using standard `nginx_ingress_controller_requests` metrics when running Ingress-Nginx):

```promql
sum by (exported_service) (rate(nginx_ingress_controller_requests{status="429"}[5m]))
```

## Server-Side Guidance: When to Emit `Retry-After`

API producers should always include `Retry-After` alongside `429` responses whenever the reset window is known (for example, the remaining seconds in a fixed or sliding quota window). Without that header, well-behaved clients are forced to guess using blind exponential backoff, which delays recovery for legitimate callers and generates unnecessary retry traffic on your edge load balancer.

## Key Takeaways

1. Always parse **both** `Retry-After` formats defined by RFC 9110 §10.2.3: **`delay-seconds`** and **`HTTP-date`** (GMT/UTC).
2. Guard against local clock skew (clamping past `HTTP-date` values to `0`) and cap synchronous waits with a strict maximum ceiling.
3. Add **jitter** even when obeying `Retry-After` so hundreds of clients do not wake up simultaneously at the exact start of the next quota window.

## When NOT to Block on `Retry-After` Synchronously (Trade-offs)

- **User-facing HTTP request threads with short SLOs**: Sleeping for `Retry-After: 60` inside an API worker thread exhausts server concurrency and cascades `504` timeouts upstream. Return a fast fallback or enqueue the work onto an asynchronous queue when the delay exceeds your request budget.
- **Non-idempotent requests without idempotency keys**: Even on `429`, verify the gateway rejected the request before execution; never retry ambiguous timeouts blindly on payment or mutation endpoints.
- **Omitting an upper cap**: A misconfigured upstream server sending `Retry-After: 86400` will freeze clients for 24 hours unless you clamp the maximum sleep duration.

## References

- [Source: MDN Web Docs — 429 Too Many Requests](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/429)
- [Source: IETF RFC 9110 §10.2.3 — Retry-After](https://www.rfc-editor.org/rfc/rfc9110#section-10.2.3)
