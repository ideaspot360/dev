---
layout: post
title: "Fixing CORS Preflight OPTIONS Latency and Credential Errors"
date: 2027-01-24 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["cors", "http", "nginx", "preflight", "troubleshooting"]
pair_id: pair_20270124
verification_date: "2026-12-23"
fact_check_sources:
  - "https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS"
  - "https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Max-Age"
  - "https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Credentials"
description: "Why cross-origin API calls fail with wildcard credential errors or double their latency via repeated OPTIONS preflights, and how to fix and cache them properly."
---

Modern single-page applications (SPAs) calling APIs on a different origin routinely hit two expensive CORS issues in production: sudden request failures when combining `Access-Control-Allow-Credentials: true` with a wildcard origin (`*`), and unexpected tail-latency doubling caused by uncached HTTP **`OPTIONS` preflight requests**. Every uncached preflight adds a full extra round-trip (TLS/TCP or HTTP/2 stream plus edge gateway execution) before the browser even sends the real `POST`, `PUT`, or `DELETE` payload.

## Raw Error Signature

In browser DevTools console logs and gateway access logs, the failure appears immediately during cross-origin requests with cookies or `Authorization` headers:

```text
ERROR: Access to fetch at 'https://api.example.com/api/orders' from origin 'https://app.example.com'
has been blocked by CORS policy: The value of the 'Access-Control-Allow-Origin' header in the response
must not be the wildcard '*' when the request's credentials mode is 'include'.
[nginx-access] "OPTIONS /api/orders HTTP/2.0" 204 0 0.042s rt=0.041s
[nginx-access] "OPTIONS /api/orders HTTP/2.0" 204 0 0.039s rt=0.038s
```

Notice the two back-to-back `OPTIONS` calls in the access log only seconds apart: without `Access-Control-Max-Age`, browsers fall back to a default cache lifetime of just **5 seconds**.

![CORS Preflight OPTIONS Latency and Cache Optimization](/assets/images/cors-preflight-options-latency-diagram.png)

## Root Cause: Preflight Semantics, Credential Rules, and Missing Max-Age

Per the MDN Web Docs CORS specification, browsers issue an automatic `OPTIONS` preflight request whenever a cross-origin request is not a "simple request"—for example, when using `PUT`, `PATCH`, `DELETE`, `Content-Type: application/json`, or custom headers such as `Authorization`.

1. **Credential + Wildcard Conflict**: When a client sends credentials (`fetch(..., { credentials: 'include' })` or cookies), browsers strictly reject `Access-Control-Allow-Origin: *`. The server must validate the incoming `Origin` header against an allowlist and echo the exact matching origin.
2. **Unnecessary Upstream Forwarding**: If Nginx or an ingress proxy forwards `OPTIONS` requests straight to backend application servers, every preflight consumes worker threads, middleware time, and database-backed auth checks even though no payload exists.
3. **Missing `Access-Control-Max-Age` Header**: When `Access-Control-Max-Age` is omitted, browsers default to caching the preflight result for only **5 seconds**. Setting an explicit value lets browsers reuse the preflight approval, up to each engine's internal cap (**7,200 seconds / 2 hours** in Chromium-based browsers since Chrome 76; **86,400 seconds / 24 hours** in Firefox).
4. **Missing `Vary: Origin`**: When echoing a dynamic `Origin` header, omitting `Vary: Origin` lets shared CDNs or proxy caches serve one tenant's `Access-Control-Allow-Origin` response to another origin, causing intermittent CORS failures.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Blindly returning `Access-Control-Allow-Origin: *` alongside `Access-Control-Allow-Credentials: true`, or reflecting any arbitrary `Origin` header without an allowlist check. Wildcard plus credentials fails in every modern browser, while reflecting arbitrary origins introduces a serious cross-origin data exposure vulnerability.
* **Production Fix**: Match `$http_origin` against a strict allowlist map (`$cors_origin`), return `204 No Content` directly at the edge gateway for `OPTIONS` requests, include `Vary: Origin`, and emit `Access-Control-Max-Age: 7200` (or `86400` if targeting Firefox's higher cap while acknowledging Chromium clamps it to `7200`).

## Code Diff & Verification

Update the Nginx location block to reject wildcard-with-credentials, answer `OPTIONS` at the edge with `204`, and cache preflight responses:

```diff
--- a/etc/nginx/conf.d/api.conf
+++ b/etc/nginx/conf.d/api.conf
@@ -14,5 +14,15 @@
 location /api/ {
-    add_header Access-Control-Allow-Origin "*";
-    add_header Access-Control-Allow-Credentials "true";
+    if ($request_method = OPTIONS) {
+        add_header Access-Control-Allow-Origin $cors_origin always;
+        add_header Vary "Origin" always;
+        add_header Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS" always;
+        add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
+        add_header Access-Control-Allow-Credentials "true" always;
+        add_header Access-Control-Max-Age "7200" always;
+        return 204;
+    }
+    add_header Access-Control-Allow-Origin $cors_origin always;
+    add_header Vary "Origin" always;
+    add_header Access-Control-Allow-Credentials "true" always;
     proxy_pass http://api_backend;
 }
```

Note: Define `$cors_origin` in the `http {}` block using a `map $http_origin $cors_origin` allowlist that defaults to `""`. Including `add_header Vary "Origin" always;` inside both the `if` branch and the main location block is intentional because Nginx does not inherit parent `add_header` directives into an `if` block that defines its own `add_header`.

Verify the preflight headers directly from the CLI:

```bash
curl -i -s -X OPTIONS "https://api.example.com/api/orders" \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: PUT" \
  -H "Access-Control-Request-Headers: Authorization, Content-Type"
```

Confirm the response returns `HTTP/2 204` (or `HTTP/1.1 204 No Content`), the exact echoed `Access-Control-Allow-Origin: https://app.example.com`, `Access-Control-Allow-Credentials: true`, and `Access-Control-Max-Age: 7200`.

To monitor the impact of preflight caching in Prometheus (using standard `nginx_ingress_controller_requests` metrics when running Ingress-Nginx, or your gateway's equivalent HTTP request counter by method):

```promql
sum by (exported_service) (rate(nginx_ingress_controller_requests{method="OPTIONS"}[5m]))
/
sum by (exported_service) (rate(nginx_ingress_controller_requests[5m]))
```

After rolling out `Access-Control-Max-Age: 7200` and short-circuiting `OPTIONS` at the edge, the ratio of `OPTIONS` requests to total traffic typically drops sharply for repeat SPA users, removing unnecessary round-trips and backend thread load.

## Key Takeaways

1. Never pair `Access-Control-Allow-Origin: *` with `Access-Control-Allow-Credentials: true`.
2. Always validate incoming `Origin` values against an explicit allowlist and send `Vary: Origin`.
3. Terminate `OPTIONS` preflight requests with `204 No Content` at the edge gateway and set `Access-Control-Max-Age` (remembering Chromium caps it at `7200` seconds and Firefox at `86400` seconds).

## When NOT to Use Long `Access-Control-Max-Age` Values (Trade-offs)

- **Actively rotating CORS allowlists or migrating API headers**: If you frequently revoke partner origins or change permitted `Access-Control-Allow-Headers`, a 2-hour (`7200s`) or 24-hour (`86400s`) browser preflight cache delays propagation until each client's cache expires. Keep `Max-Age` shorter (e.g., `300s`) during migrations.
- **Sensitive cross-origin endpoints without an explicit `Origin` map**: Never echo `$http_origin` dynamically unless it matches a strict allowlist; combining reflected origins with `Access-Control-Allow-Credentials: true` exposes authenticated responses to arbitrary sites.
- **Omitting `Vary: Origin` behind shared CDNs**: If a CDN caches responses across tenants without keying on `Origin`, serving one origin's CORS header to another breaks browsers intermittently.

## References

- [Reference: MDN Web Docs — Cross-Origin Resource Sharing (CORS)](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CORS)
- [Reference: MDN Web Docs — Access-Control-Max-Age](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Max-Age)
- [Reference: MDN Web Docs — Access-Control-Allow-Credentials](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Access-Control-Allow-Credentials)
