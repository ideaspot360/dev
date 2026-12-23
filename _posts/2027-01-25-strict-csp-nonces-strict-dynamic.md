---
layout: post
title: "Fixing Strict CSP Nonces and 'strict-dynamic' Violations"
date: 2027-01-25 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["csp", "security", "xss", "http", "nginx"]
pair_id: pair_20270125
verification_date: "2026-12-23"
fact_check_sources:
  - "https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src"
  - "https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP"
description: "Why legacy domain-allowlist Content-Security-Policy headers fail against modern XSS bypasses, and how cryptographic nonces with 'strict-dynamic' fix both security and bundle loading."
---

Cross-site scripting (XSS) remains one of the highest-impact web vulnerabilities, and teams frequently deploy a `Content-Security-Policy` (CSP) header only to discover two painful realities: legacy domain allowlists (`script-src 'self' https://cdn.example.com`) are trivially bypassed via JSONP endpoints or shared CDNs, while locking down inline scripts breaks modern JavaScript loaders (Webpack, Vite, analytics tags) that dynamically append `<script>` elements to the DOM.

## Raw Error Signature

When deploying a strict policy without propagating trust to dynamically loaded chunks, browsers block execution immediately and emit console violations:

```text
ERROR: Refused to load the script 'https://app.example.com/assets/chunk-8f31a.js' because it violates
the following Content Security Policy directive: "script-src 'nonce-R4nd0mPerRequest'".
Note that 'script-src-elem' was not explicitly set, so 'script-src' is used as a fallback.
ERROR: Refused to execute inline script because it violates the following Content Security Policy directive:
"script-src 'self' 'nonce-R4nd0mPerRequest'".
```

![Strict Content-Security-Policy (CSP): Nonces and 'strict-dynamic'](/assets/images/strict-csp-nonces-strict-dynamic-diagram.png)

## Root Cause: Fragile Allowlists vs. CSP Level 3 Trust Propagation

Traditional CSP policies ask *"where did this script come from?"* (a host allowlist). In production web apps, that model fails for three structural reasons:

1. **Allowlist Bypasses**: Large CDNs and third-party domains often expose JSONP callbacks, template engines, or user-hosted files. Whitelisting an entire origin hands attackers ready-made script gadgets inside the trusted domain.
2. **Broken Dynamic Imports**: Modern SPA bundlers inject lazy-loaded route chunks via `document.createElement('script')`. A bare nonce policy blocks those child scripts unless every dynamically created tag manually carries the nonce.
3. **Misunderstanding `'strict-dynamic'` Fallback Behavior**: Per MDN Web Docs, once `'strict-dynamic'` is present inside `script-src`, CSP Level 3 browsers **ignore host sources, scheme sources (`https:`), `'self'`, and `'unsafe-inline'`**. Operators sometimes keep `https://trusted-cdn.com` expecting it to still allow a separate third-party `<script>` tag without a nonce—and are surprised when it is blocked.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Adding `'unsafe-inline'` or `'unsafe-eval'` to silence console errors, or reusing a hardcoded static nonce across requests. Adding `'unsafe-inline'` defeats XSS protection entirely, and a static nonce can be read from the page source or HTTP cache and spoofed by an attacker.
* **Production Fix**: Generate a **cryptographically random, single-use nonce per HTTP response** (at least 128 bits encoded in Base64), attach it to your root `<script nonce="...">` tags, and emit `'strict-dynamic'` alongside `object-src 'none'` and `base-uri 'none'`. Start with `Content-Security-Policy-Report-Only` to catch legacy inline handlers before enforcing the header.

## Code Diff & Verification

Replace a bypass-prone allowlist header in Nginx (passing a per-request `$request_id` or application-generated nonce variable `$csp_nonce`) with a strict CSP Level 3 header:

```diff
--- a/etc/nginx/conf.d/web.conf
+++ b/etc/nginx/conf.d/web.conf
@@ -18,3 +18,3 @@
 add_header X-Content-Type-Options "nosniff" always;
-add_header Content-Security-Policy "script-src 'self' 'unsafe-inline' https://cdn.example.com;" always;
+add_header Content-Security-Policy "script-src 'nonce-$csp_nonce' 'strict-dynamic'; object-src 'none'; base-uri 'none';" always;
 proxy_pass http://web_backend;
```

Verify from the CLI that every response returns a fresh, unique nonce and the expected directives:

```bash
curl -sI "https://app.example.com/" | grep -i "content-security-policy"
curl -sI "https://app.example.com/" | grep -i "content-security-policy"
```

Confirm the two consecutive requests produce **different** nonce values. If your edge CDN caches HTML responses, never cache a static nonce inside shared HTML—either generate the nonce at the edge worker (rewriting `<script>` tags on the fly) or use SHA-256 script hashes for immutable static pages.

When collecting browser CSP violation reports via a reporting endpoint, track incoming violation rates with a custom application counter metric (for example, `csp_violations_total`) in Prometheus:

```promql
sum by (violated_directive) (rate(csp_violations_total[5m]))
```

## Rollout Strategy: Report-Only to Enforce

Before switching to enforcing mode in production, deploy the identical directive under `Content-Security-Policy-Report-Only` together with a `Reporting-Endpoints` header. Inspect incoming violation reports over at least one full release cycle to identify legacy inline event handlers (`onclick="..."`), server-rendered analytics snippets lacking a `nonce` attribute, or third-party widgets that inject untrusted frames. Once violation noise drops to zero for legitimate user journeys, flip the header name to `Content-Security-Policy` to enforce cryptographic script execution without breaking critical checkout or authentication flows.

## Key Takeaways

1. Replace domain-based `script-src` allowlists with a **per-request cryptographic nonce** plus `'strict-dynamic'`.
2. Remember that `'strict-dynamic'` makes CSP Level 3 browsers ignore host sources, scheme sources, `'self'`, and `'unsafe-inline'`.
3. Roll out under `Content-Security-Policy-Report-Only` first, monitor violations, and always pair strict `script-src` with `object-src 'none'` and `base-uri 'none'`.

## When NOT to Use Nonce-Based CSP Alone (Trade-offs)

- **Static CDN-cached HTML pages**: If an edge cache serves the same HTML body to multiple users, the embedded nonce is reused across requests and loses its cryptographic protection. Use **SHA-256/384 script hashes** for immutable static HTML, or rewrite nonces dynamically at an edge worker.
- **Legacy apps packed with inline event handlers (`onclick=`)**: Enabling `'strict-dynamic'` immediately blocks all inline attribute handlers and breaks UI flows unless you refactor them or run `Content-Security-Policy-Report-Only` first to inventory every violation.
- **Mixing third-party non-nonce tags expecting allowlist fallback**: Under CSP Level 3, `'strict-dynamic'` instructs browsers to ignore host allowlists and `'self'`, so any external script without a nonce (or not loaded by a trusted parent script) will be blocked.

## References

- [Reference: MDN Web Docs — Content-Security-Policy: script-src directive](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Headers/Content-Security-Policy/script-src)
- [Reference: MDN Web Docs — Content Security Policy (CSP) Guide](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/CSP)
