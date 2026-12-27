---
date: 2026-12-23 09:47:23 +0900
layout: post
title: "Preventing Go OOMKilled (137) with GOMEMLIMIT and cgroup v2"
category: Cloud & DevOps
tags: [Go, GOMEMLIMIT, GOGC, Kubernetes, OOMKilled, cgroupv2, Garbage Collection, Troubleshooting]
pair_id: "pair_20261223"
fact_check_sources:
  - "https://pkg.go.dev/runtime#hdr-Environment_Variables"
  - "https://tip.golang.org/doc/gc-guide"
  - "https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-interface-files"
verification_date: "2026-12-23"
---

Go microservices running inside Kubernetes often crash with `OOMKilled` (`Exit Code 137`) during traffic spikes even when `pprof` heap profiles look normal seconds before the crash. No panic stacktrace is written to stdout because the Linux kernel terminates the process abruptly with `SIGKILL`.

> Reference: Go Official GC Guide(https://tip.golang.org/doc/gc-guide) and Linux kernel cgroup v2 Official Docs(https://docs.kernel.org/admin-guide/cgroup-v2.html#memory-interface-files)

```text
State:          Terminated
  Reason:       OOMKilled
  Exit Code:    137
Last State:     Terminated
kernel: Memory cgroup out of memory: Killed process 12 (api-server) total-vm:1482912kB, anon-rss:521400kB, file-rss:18432kB
```

## 1. Root Cause Analysis: Why Go Ignores `memory.max`

By default, the Go runtime **does not read Linux `cgroup v1` or `cgroup v2` memory limits** (`memory.max`). Instead, Go's Garbage Collector relies solely on `GOGC` (default `100`), which triggers the next GC cycle only after new heap allocations reach `100%` of the live heap size from the previous cycle.

If a pod has a `512Mi` memory limit (`memory.max = 536870912` bytes) and `live_heap` sits at `260 MiB`, `GOGC=100` allows the heap to grow toward `520 MiB` before starting the next GC cycle. Combined with goroutine stacks, runtime metadata, and OS page tables, total RSS crosses `512 MiB` and triggers the kernel OOM killer.

Under the hood, Go's GC pacer targets a total heap size given by:

```text
target_heap = live_heap + (live_heap + GC_roots_overhead) * (GOGC / 100)
```

During a sudden burst of concurrent JSON/Protobuf unmarshaling, `live_heap` jumps faster than background mark workers can reclaim short-lived buffers. Because the Go runtime sees no cgroup boundary, it keeps requesting anonymous `mmap` pages from Linux (`sbrk` / `mmap`) until `memory.current` hits `memory.max` in `/sys/fs/cgroup/`, at which point the kernel synchronously reaps the highest `oom_score` process inside the container.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams hit `OOMKilled`, two common knee-jerk changes backfire in production:

1. **Setting `GOGC=20` globally without `GOMEMLIMIT`**: Lowering `GOGC` aggressively shrinks the heap target even when idle traffic is low (`50 MiB` live heap), forcing continuous GC cycles and burning unnecessary CPU at low utilization.
2. **Setting `GOMEMLIMIT` equal to 100% of `memory.max` (e.g., `512MiB`)**: `GOMEMLIMIT` (introduced in Go 1.19) is a **soft memory limit** covering Go-managed heap and runtime memory, **excluding** binary mappings, Cgo allocations, and OS kernel overhead. Setting it to `100%` leaves zero headroom and still triggers `OOMKilled`.

## 3. Production Fix: `GOMEMLIMIT` with 15-20% Headroom

Reserve **15% to 20% headroom** below your container's cgroup v2 `memory.max` for non-Go overhead. For a `512Mi` Kubernetes container limit, configure `GOMEMLIMIT=420MiB` (or use `automemlimit` at `0.8` ratio) while keeping `GOGC=100` so GC stays lazy during quiet periods and aggressively reclaims memory near the ceiling.

If you prefer programmatic initialization inside `main.go` (for example, when reading cgroup limits dynamically across heterogeneous node pools), `runtime/debug.SetMemoryLimit` applies the same soft ceiling at startup:

```go
package main

import (
	"log"
	"os"
	"runtime/debug"
)

func initMemoryLimit() {
	// If GOMEMLIMIT is not explicitly injected via Kubernetes env,
	// apply a safe 420 MiB fallback for 512 MiB containers.
	if os.Getenv("GOMEMLIMIT") == "" {
		const mib = 1024 * 1024
		prev := debug.SetMemoryLimit(420 * mib)
		log.Printf("configured runtime soft memory limit: 420MiB (previous=%d)", prev)
	}
}
```

Note that `GOMEMLIMIT` is a **soft** limit, not a hard cap. If your application has a genuine memory leak or `live_heap` itself grows past `420 MiB`, the Go runtime will run GC back-to-back in a desperate attempt to stay below the threshold—causing CPU thrashing before eventually hitting `OOMKilled`. For that reason, Go's official GC guide warns against setting `GOGC=off` blindly without monitoring GC CPU overhead (`go_gc_duration_seconds` and `go_memstats_heap_inuse_bytes`).

```diff
--- a/deploy/k8s/deployment.yaml
+++ b/deploy/k8s/deployment.yaml
@@ -1,6 +1,8 @@
         env:
           - name: GOGC
             value: "100"
+          - name: GOMEMLIMIT
+            value: "420MiB"
         resources:
           limits:
             memory: 512Mi
```

### Verification Commands

Verify that the container sees the cgroup v2 ceiling and that Go runtime memory stays bounded under load:

```bash
kubectl exec -it deploy/api-server -- cat /sys/fs/cgroup/memory.max
kubectl exec -it deploy/api-server -- printenv GOMEMLIMIT
kubectl top pod -l app=api-server
```

## 4. When NOT to Rely on `GOMEMLIMIT` (Failure Conditions & Trade-offs)

- **True memory leaks (unbounded goroutines or global maps)**: `GOMEMLIMIT` only asks the GC to work harder. If `live_heap` legitimately exceeds `420 MiB`, Go enters near-continuous GC cycles (`CPU thrashing`), driving p99 latency through the roof before the kernel still sends `SIGKILL`.
- **Heavy Cgo or mmap allocations**: Memory allocated by C libraries (`libvips`, `sqlite3`, OpenSSL) or read-only file mappings is invisible to the Go garbage collector and counts against `memory.max`. Leave **30%+ headroom** instead of 15-20% in Cgo-heavy services.
- **Unmonitored `GOGC=off`**: Disabling `GOGC` forces all GC triggering onto `GOMEMLIMIT`. Without alerting on `go_gc_duration_seconds` and CPU throttling, a slow leak turns into a silent outage.

*(Note: Diagnostic commands and Kubernetes YAML snippets in this article are based on Go official GC documentation and Linux kernel cgroup v2 specifications, not a live production cluster trace.)*

## 5. Summary

1. Go's `GOGC=100` scales relative to live heap, not container limits.
2. Always pair `GOGC=100` with `GOMEMLIMIT` set to roughly `80%` of Kubernetes `resources.limits.memory` (`420MiB` for `512Mi`).
3. Leave `15-20%` headroom for binary mappings, Cgo, and kernel overhead so the Go GC steps in before the Linux OOM killer sends `SIGKILL`.

---

## Related Troubleshooting Guides

- [Resolving Docker Exit Code 137 (OOMKilled) in Production](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/resolving-docker-exit-code-137-oomkilled.html)
- [Resolving Kubernetes CFS CPU Throttling and p99 Latency Spikes](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/21/kubernetes-cfs-cpu-throttling-p99-latency.html)
- [Resolving Go net/http EOF and Connection Reset Errors Under Keep-Alive](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/22/go-net-http-keepalive-eof-race-condition.html)
- [Fixing Go Goroutine Leaks and Unbuffered Channel Deadlocks](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/19/go-goroutine-leak-unbuffered-channel-deadlock.html)
