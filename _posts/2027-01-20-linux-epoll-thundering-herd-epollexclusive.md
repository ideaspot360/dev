---
layout: post
title: "Fixing epoll Thundering Herd: EPOLLEXCLUSIVE vs SO_REUSEPORT"
date: 2027-01-20 10:21:08 +0900
categories: ["Systems & Networking"]
category: "Systems & Networking"
tags: ["linux", "epoll", "networking", "kernel", "performance"]
pair_id: pair_20270120
verification_date: "2026-12-23"
fact_check_sources:
  - "https://man7.org/linux/man-pages/man2/epoll_ctl.2.html"
  - "https://man7.org/linux/man-pages/man7/socket.7.html"
description: "How EPOLLEXCLUSIVE (Linux 4.5+) eliminates epoll_wait wakeup storms across multi-process workers without the reload pitfalls of SO_REUSEPORT."
---

When a multi-process network server (such as Nginx, Envoy, or a preforked custom C/Rust daemon) shares a single listening socket across dozens of worker processes, every worker typically registers the same listening file descriptor into its own `epoll` instance. By default, a single incoming TCP connection triggers a thundering herd: the Linux kernel wakes up **every** worker blocked on `epoll_wait()`, even though only one worker can successfully `accept()` the connection.

## Raw Error & Contention Signature

Under high connection churn (`SYN` floods or short-lived HTTP/1.1 bursts), `perf` and `pidstat` expose massive involuntary context switches (`nvcswch/s`) and wasted `EAGAIN` syscalls across idle workers:

```text
[pid 4102] epoll_wait(7, [{EPOLLIN, {u32=1024}}], 512, -1) = 1
[pid 4102] accept4(4, ..., SOCK_NONBLOCK) = 19        <-- Winner
[pid 4103] epoll_wait(8, [{EPOLLIN, {u32=1024}}], 512, -1) = 1
[pid 4103] accept4(4, ..., SOCK_NONBLOCK) = -1 EAGAIN <-- Error: Resource temporarily unavailable
[pid 4104] epoll_wait(9, [{EPOLLIN, {u32=1024}}], 512, -1) = 1
[pid 4104] accept4(4, ..., SOCK_NONBLOCK) = -1 EAGAIN <-- Error: Resource temporarily unavailable
[WARN] nginx worker_connections contention: 63/64 epoll_wait wakeups failed with EAGAIN
```

![Linux epoll Thundering Herd: EPOLLEXCLUSIVE vs SO_REUSEPORT](/assets/images/linux-epollexclusive-vs-reuseport-diagram.png)

## Root Cause: Non-Exclusive Wait Queue Notification

Inside the Linux kernel, each `epoll` instance appends a wait-queue entry to the target socket's wait queue (`sk_wq`). Without an exclusive wakeup flag:

1. When a three-way handshake completes and moves a socket onto the listener's accept queue, the kernel walks the entire wait queue and wakes up **all** registered `epoll` instances simultaneously.
2. On a 64-core host running 64 worker processes, 1 incoming connection triggers 64 wakeups, 63 failed `accept4()` calls returning `EAGAIN`, and heavy spinlock contention on the shared accept queue. Under sudden burst traffic, these spurious wakeups consume measurable kernel CPU time (`%sys` in `mpstat` or `perf top` inside `ep_poll_callback` and `inet_csk_accept`), starving actual request processing and inflating p99 tail latency.
3. Even worse, if a single listening socket is registered across mixed `epoll` instances—some specifying `EPOLLEXCLUSIVE` and others omitting it—`epoll_ctl(2)` documents that events are delivered to **all** non-exclusive `epoll` instances plus at least one exclusive instance. Therefore, every worker process sharing the listening descriptor must consistently set `EPOLLEXCLUSIVE`.

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Enabling user-space `accept_mutex` locking (serializes `accept()` in user space, adding lock-handoff latency) or blindly switching to `SO_REUSEPORT` without handling graceful worker drains. With `SO_REUSEPORT`, each worker owns a separate kernel accept queue; when a worker exits during a rolling reload, queued `SYN`/completed connections sitting in that worker's local accept queue can be dropped with `RST`.
* **Production Fix**: Use **`EPOLLEXCLUSIVE`** (introduced in **Linux Kernel 4.5**, `epoll_ctl(2)`). It preserves a **single shared accept queue** while instructing the kernel to wake only one (or a small subset) of the waiting `epoll` instances per event. Note that `EPOLLEXCLUSIVE` can only be combined with `EPOLLIN`, `EPOLLOUT`, `EPOLLWAKEUP`, and `EPOLLET`.

## Code Diff & Verification

Update custom event-loop registration from default broadcast wakeup to exclusive wakeup mode:

```diff
--- a/src/server_loop.c
+++ b/src/server_loop.c
@@ -24,4 +24,4 @@
 struct epoll_event ev;
-ev.events = EPOLLIN | EPOLLET;
+ev.events = EPOLLIN | EPOLLET | EPOLLEXCLUSIVE;
 ev.data.fd = listen_sock;
 if (epoll_ctl(epfd, EPOLL_CTL_ADD, listen_sock, &ev) == -1) {
```

In Nginx (`1.11.3+` on Linux `4.5+`), disabling `accept_mutex` (`accept_mutex off;`, which is the modern default) lets Nginx automatically attach `EPOLLEXCLUSIVE` on Linux workers without requiring `reuseport` unless multi-queue NIC RSS scaling is explicitly needed.

Verify worker wakeup efficiency and accept-queue health directly from the host shell:

```bash
uname -r
ss -lnt sport = :8080
pidstat -w -C nginx 1 5
```

Confirm that `uname -r` is `4.5` or newer and observe `cswch/s` (voluntary context switches) drop sharply compared to legacy broadcast `epoll_wait` under equivalent connection rates. For continuous Prometheus observability (`node_exporter` + `nginx-prometheus-exporter`), track context-switch rate relative to accepted connections:

```promql
sum by (instance) (rate(node_context_switches_total[1m]))
/
clamp_min(sum by (instance) (rate(nginx_connections_accepted[1m])), 1)
```

A sudden spike in context switches per accepted connection signals either missing `EPOLLEXCLUSIVE` support on an older kernel/container base image or accidental `accept_mutex` contention.

## When NOT to Use `EPOLLEXCLUSIVE` Alone (Trade-offs)

- **Multi-queue NIC RSS scaling at extreme packet rates**: Because `EPOLLEXCLUSIVE` preserves a single shared listening socket and accept queue, lock contention on that single listener can still bottleneck above tens of thousands of connections per second per host. Use `SO_REUSEPORT` (paired with graceful drain or eBPF `SO_REUSEPORT` steering) when per-core accept queues are required.
- **Mixed exclusive and non-exclusive workers**: Registering the same listening fd with `EPOLLEXCLUSIVE` in only a subset of workers still wakes every non-exclusive worker on each event; every worker must opt in uniformly.
- **Unmodified legacy kernels (`< Linux 4.5`)**: Older kernels reject `EPOLLEXCLUSIVE` with `EINVAL`; guard the flag behind a runtime kernel check or compile-time fallback.

## References

* [Linux Manual Page — epoll_ctl(2) EPOLLEXCLUSIVE specification](https://man7.org/linux/man-pages/man2/epoll_ctl.2.html)
* [Linux Manual Page — socket(7) SO_REUSEPORT behavior](https://man7.org/linux/man-pages/man7/socket.7.html)
