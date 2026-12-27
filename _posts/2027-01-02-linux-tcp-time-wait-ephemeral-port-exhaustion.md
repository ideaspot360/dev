---
date: 2027-01-02 10:15:39 +0900
layout: post
title: "Fixing Linux TCP TIME_WAIT Port Exhaustion (EADDRNOTAVAIL)"
category: Systems & Networking
tags: [Linux, TCP, TIME_WAIT, EADDRNOTAVAIL, sysctl, ip_local_port_range, tcp_tw_reuse, Troubleshooting]
pair_id: "pair_20270102"
fact_check_sources:
  - "https://docs.kernel.org/networking/ip-sysctl.html"
  - "https://man7.org/linux/man-pages/man2/connect.2.html"
verification_date: "2026-12-23"
---

High-throughput API gateways, Nginx reverse proxies, and load generators often hit a wall around 450-500 requests per second to a single upstream IP:port. Outbound `connect()` calls suddenly fail with `EADDRNOTAVAIL` (`Cannot assign requested address`), even though CPU, memory, and file descriptors (`ulimit -n`) still have plenty of headroom.

> Reference: Linux kernel Official Docs `ip-sysctl.rst` (https://docs.kernel.org/networking/ip-sysctl.html) and `connect(2)` manual

```text
connect(2) failed (99: Cannot assign requested address) while connecting to upstream, client: 127.0.0.1, server: gateway.internal, upstream: "http://10.0.2.15:8080/v1/items"
Error: connect EADDRNOTAVAIL 10.0.2.15:8080 - Local (0.0.0.0:0)
```

## 1. Root Cause Analysis: `TIME_WAIT` + `ip_local_port_range`

Every outbound TCP connection is uniquely identified by a 4-tuple: `(src_ip, src_port, dst_ip, dst_port)`. When a proxy connects to a single upstream backend (`10.0.2.15:8080`) from a single source IP without HTTP Keep-Alive pooling, the only varying field in that 4-tuple is the client's **ephemeral `src_port`**.

1. **Limited Ephemeral Port Pool**: Linux selects `src_port` from `net.ipv4.ip_local_port_range` (commonly `32768 60999` by default—only **28,232** ports).
2. **60-Second `TIME_WAIT` Retention**: When the proxy initiates the active TCP close (`FIN`), Linux holds that 4-tuple in the `TIME_WAIT` state for **60 seconds** (`2 * MSL` in Linux) to absorb delayed duplicate packets from the network.
3. **Math of Exhaustion**: `28,232 ports / 60 seconds = approx. 470.5 connections/sec`. As soon as outbound connection creation exceeds around 470 short-lived connections/sec to the same upstream `(dst_ip, dst_port)`, all 28,232 ephemeral ports sit in `TIME_WAIT`, and `connect()` fails with `EADDRNOTAVAIL`.

## 2. Why Naive Fixes Fail (Wrong Fix)

When `EADDRNOTAVAIL` strikes production proxies, two outdated or misplaced workarounds cause trouble:

1. **Setting `net.ipv4.tcp_tw_recycle = 1`**: `tcp_tw_recycle` was **completely removed from the Linux kernel in 4.12** because it broke NAT clients sharing a public IP. On modern Linux distributions, `sysctl` rejects it as an unknown key (`cannot stat /proc/sys/net/ipv4/tcp_tw_recycle`).
2. **Raising `ulimit -n` (file descriptors) alone**: Ephemeral port exhaustion is a TCP 4-tuple limit, not a file descriptor (`EMFILE`) limit. Even with `ulimit -n 1048576`, a single `(src_ip, dst_ip, dst_port)` tuple still cannot exceed 65,535 ports.

## 3. Production Fix: Connection Pooling + `sysctl` Tuning

### Step 1: Fix the Application/Proxy Layer First (HTTP Keep-Alive)

The real cure for `TIME_WAIT` storms is **reusing persistent TCP sockets** instead of opening a fresh socket per request. In Nginx reverse proxies, configure `keepalive 64;` inside the `upstream` block together with `proxy_http_version 1.1` and `proxy_set_header Connection ""` so Nginx pools persistent sockets rather than closing them after every response:

```nginx
upstream backend_api {
    server 10.0.2.15:8080;
    keepalive 64;
}

location / {
    proxy_pass http://backend_api;
    proxy_http_version 1.1;
    proxy_set_header Connection "";
}
```

### Step 2: Widen `ip_local_port_range` and Enable `tcp_tw_reuse`

For bursty short-lived outbound workloads (or load generators where Keep-Alive is intentionally disabled), widen `net.ipv4.ip_local_port_range` to `1024 65535` (providing **64,512** ports) and set `net.ipv4.tcp_tw_reuse = 1` (global enable; modern Linux kernels default to `2` for loopback-only). Together with `net.ipv4.tcp_timestamps = 1` (enabled by default), the kernel safely recycles `TIME_WAIT` sockets for new outbound connections instead of failing with `EADDRNOTAVAIL`:

```diff
--- a/etc/sysctl.d/99-network-tuning.conf
+++ b/etc/sysctl.d/99-network-tuning.conf
@@ -1,1 +1,4 @@
 net.core.somaxconn = 4096
+net.ipv4.ip_local_port_range = 1024 65535
+net.ipv4.tcp_tw_reuse = 1
+net.ipv4.tcp_timestamps = 1
```

Apply the kernel parameters live without rebooting:

```bash
sudo sysctl --system
```

### Verification Commands

Inspect socket counts by state (`TIME-WAIT`, `ESTAB`) and verify the active `sysctl` port range. After enabling `keepalive 64`, `TIME-WAIT` counts should drop sharply while `ESTAB` upstream connections remain steady:

```bash
ss -s
ss -tan state time-wait | wc -l
sysctl net.ipv4.ip_local_port_range net.ipv4.tcp_tw_reuse net.ipv4.tcp_timestamps
```

## 4. When NOT to Use `tcp_tw_reuse = 1` Blindly (Trade-offs)

- **Do not confuse with inbound server sockets**: `tcp_tw_reuse` applies to **outbound** client `connect()` calls (like a proxy talking to an upstream). It does not fix slow application handlers leaving thousands of inbound connections stuck in `CLOSE_WAIT`.
- **Disabled `tcp_timestamps`**: `tcp_tw_reuse` depends on `net.ipv4.tcp_timestamps = 1`. If a security hardening script forced `tcp_timestamps = 0`, `tcp_tw_reuse` has no effect.
- **Conflicting listening ports in `ip_local_port_range`**: Widening the ephemeral range down to `1024` can collide with services that bind high fixed ports (e.g., `3000`, `5432`, `6379`, `8080`). Protect fixed ports with `net.ipv4.ip_local_reserved_ports` or start the range at `10000`–`15000`.

*(Note: Sysctl semantics follow Linux kernel `ip-sysctl.rst` documentation; `tcp_tw_recycle` was removed in Linux 4.12.)*

## 5. Summary

1. `EADDRNOTAVAIL` under high outbound QPS means `TIME_WAIT` sockets (`60s` Linux hold) exhausted `net.ipv4.ip_local_port_range`.
2. Never attempt `tcp_tw_recycle` (removed since Linux 4.12); enable HTTP Keep-Alive connection pooling first.
3. Widen `net.ipv4.ip_local_port_range = 1024 65535` and enable `net.ipv4.tcp_tw_reuse = 1` alongside `tcp_timestamps = 1` for outbound resilience. If a single proxy still exceeds around 1,000 non-Keep-Alive connections/sec to one backend IP:port, scale out across multiple source IPs (SNAT) or multiple backend listeners so the 4-tuple space `(src_ip, src_port, dst_ip, dst_port)` multiplies proportionally.

---

## Related Troubleshooting Guides

- [Linux TCP TIME_WAIT Saturation & EADDRNOTAVAIL: Why tcp_tw_recycle Fails and How tcp_tw_reuse Solves Port Exhaustion](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/06/linux-tcp-timewait-port-exhaustion-eaddrnotavail.html)
- [Production Post-Mortem: Linux TCP TIME_WAIT Socket Exhaustion, 2MSL Mechanics, and tcp_tw_reuse Pitfalls](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/18/linux-tcp-tw-reuse-timewait-socket-exhaustion.html)
- [Resolving Linux Page Cache Dirty Memory Writeback Throttling: High I/O Wait, D-State Thread Freezes, and vm.dirty_ratio Sizing](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/13/linux-page-cache-dirty-writeback-throttling.html)
