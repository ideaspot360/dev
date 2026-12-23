---
layout: post
title: "Fixing Dead TCP Connections with Linux Keepalive Tuning"
date: 2027-01-27 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["linux", "tcp", "keepalive", "sysctl", "networking"]
pair_id: pair_20270127
verification_date: "2026-12-23"
fact_check_sources:
  - "https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html"
  - "https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/usingkeepalive.html"
description: "Why idle database, RPC, and message-broker sockets silently hang behind cloud NAT gateways and load balancers, and how to tune Linux tcp_keepalive_time, tcp_keepalive_intvl, and tcp_keepalive_probes."
---

In cloud environments with stateful NAT gateways, firewalls, or load balancers, long-lived TCP connections to databases, Kafka brokers, or Redis often hang silently after periods of inactivity. The application thread blocks waiting for a reply that will never arrive, exhausting worker pools even though the network looks quiet. The root cause is usually that **Linux's default TCP keepalive timer waits more than 2 hours (`7,875 seconds`)** before concluding a peer is dead—far longer than typical cloud NAT idle timeouts (for example, `350 seconds` on AWS NAT Gateway).

## Raw Error Signature

When a connection pool finally writes to a dead socket whose NAT mapping was silently evicted, or when a keepalive probe sequence eventually expires, applications log `ETIMEDOUT` or `EPIPE` errors after prolonged stalls:

```text
ERROR: psycopg2.OperationalError: server closed the connection unexpectedly
[worker-12] ERROR: write tcp 10.0.4.18:52194->10.0.10.22:5432: read: connection timed out (ETIMEDOUT)
[kernel] TCP socket stayed in ESTABLISHED for 7875s before probe exhaustion
```

![Linux TCP Keepalive Tuning: Detecting Silent Dead Connections](/assets/images/linux-tcp-keepalive-dead-connections-diagram.png)

## Root Cause: The Three Kernel Keepalive Parameters

Linux controls dead-peer detection on idle TCP sockets with three `sysctl` parameters:

1. **`net.ipv4.tcp_keepalive_time`** (default: **`7200` seconds / 2 hours**): How long a socket must remain completely idle (no data packets) before the kernel sends its very first keepalive probe.
2. **`net.ipv4.tcp_keepalive_intvl`** (default: **`75` seconds**): How often subsequent probes are sent if no acknowledgment arrives.
3. **`net.ipv4.tcp_keepalive_probes`** (default: **`9`**): How many unacknowledged probes are sent before declaring the connection dead and surfacing `ETIMEDOUT` to the application.

Using the official formula:

```text
Total Time = 7200 + (75 * 9) = 7875 seconds (2 hours 11 minutes 15 seconds)
```

**Critical caveat**: Setting these kernel parameters does **not** automatically enable TCP keepalive on every socket. Keepalive is **opt-in**: the application or client library must explicitly enable `SO_KEEPALIVE` via `setsockopt()` on the socket. If a database driver or HTTP client disables `SO_KEEPALIVE`, tuning `sysctl` alone has no effect on that connection.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Setting `tcp_keepalive_time = 5` globally with `probes = 1`. Aggressive 5-second probes waste bandwidth across thousands of idle sockets and cause false disconnects during brief network blips or GC pauses.
* **Production Fix**: Choose values shorter than your shortest intermediate NAT/firewall idle timeout (for example, comfortably under 350 seconds) while allowing multiple retries: `time = 60`, `intvl = 10`, `probes = 5` (`60 + 10 × 5 = 110 seconds`). Confirm that critical drivers (PostgreSQL `keepalives=1`, Go `net.Dialer.KeepAlive`, gRPC keepalive) actually enable `SO_KEEPALIVE` or application-level pings.

## Code Diff & Verification

Create or update `/etc/sysctl.d/99-tcp-keepalive.conf` so dead peers are detected in `110 seconds` instead of `7,875 seconds`:

```diff
--- a/etc/sysctl.d/99-tcp-keepalive.conf
+++ b/etc/sysctl.d/99-tcp-keepalive.conf
@@ -1,3 +1,3 @@
-net.ipv4.tcp_keepalive_time = 7200
-net.ipv4.tcp_keepalive_intvl = 75
-net.ipv4.tcp_keepalive_probes = 9
+net.ipv4.tcp_keepalive_time = 60
+net.ipv4.tcp_keepalive_intvl = 10
+net.ipv4.tcp_keepalive_probes = 5
```

Apply the configuration immediately and verify both the kernel parameters and active sockets that actually have the keepalive timer enabled (`ss -to` displays timers):

```bash
sudo sysctl --system
sysctl net.ipv4.tcp_keepalive_time net.ipv4.tcp_keepalive_intvl net.ipv4.tcp_keepalive_probes
ss -to state established '( dport = :5432 )'
```

In the `ss -to` output, look for `timer:(keepalive,...)`. If no `keepalive` timer appears on a long-lived connection, your client library did not enable `SO_KEEPALIVE`—enable it in the driver connection options (or override per socket via `TCP_KEEPIDLE`, `TCP_KEEPINTVL`, and `TCP_KEEPCNT`).

To track overall established TCP connection counts in Prometheus using the standard `node_exporter` Gauge metric (which per RFC 4022 counts both `ESTABLISHED` and `CLOSE-WAIT` sockets):

```promql
node_netstat_Tcp_CurrEstab
```

A sharp drop in permanently stuck `ESTABLISHED` connections after rolling out keepalive tuning confirms stale sockets are being reclaimed instead of accumulating silently.

## Key Takeaways

1. Linux default TCP keepalive takes **`7,875 seconds`** (`7200 + 75 × 9`) to detect a dead idle peer.
2. Kernel keepalive tuning only applies to sockets that explicitly opt in via **`SO_KEEPALIVE`**.
3. Tune `tcp_keepalive_time` comfortably below your cloud NAT gateway or firewall idle timeout (e.g., `60s` with `10s × 5` probes = `110s`), and verify active timers with `ss -to`.

## When NOT to Tune TCP Keepalive Aggressively Globally (Trade-offs)

- **Battery-sensitive mobile clients or metered cellular networks**: Frequent keepalive probes wake radios continuously and drain battery/data; keep global defaults conservative and apply shorter per-socket timers only on server-to-server links.
- **High-latency or lossy WAN links during brief congestion**: Combining a very short `tcp_keepalive_time` with `probes = 1` or `2` tears down healthy connections during transient packet loss or GC pauses. Always retain multiple retry probes (e.g., `5`).
- **Applications that do not enable `SO_KEEPALIVE`**: Modifying `sysctl` alone has zero effect on sockets that never opt in via `SO_KEEPALIVE`—verify actual timers with `ss -to` and prefer application-level heartbeats where exact framing control matters.

## References

- [Reference: Linux Kernel Documentation — IP Sysctl](https://www.kernel.org/doc/html/latest/networking/ip-sysctl.html)
- [Reference: TLDP — TCP Keepalive HOWTO](https://tldp.org/HOWTO/TCP-Keepalive-HOWTO/usingkeepalive.html)
