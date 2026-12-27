---
date: 2026-12-31 10:28:13 +0900
layout: post
title: "Preventing Node.js Heap OOM and OOMKilled in cgroup v2"
category: Systems & Networking
tags: [Node.js, V8, max-old-space-size, cgroupv2, OOMKilled, Kubernetes, Troubleshooting]
pair_id: "pair_20261231"
fact_check_sources:
  - "https://nodejs.org/api/cli.html#--max-old-space-sizesize-in-mib"
  - "https://nodejs.org/api/process.html#processmemoryusage"
verification_date: "2026-12-23"
---

Node.js services running inside Kubernetes or Docker containers with Linux `cgroup v2` memory limits (`memory.max`) often fail in two confusing ways: either V8 crashes mid-request with `FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory`, or the pod vanishes silently with `OOMKilled` (`Exit Code 137`) before V8 ever throws an exception.

> Reference: Node.js Official CLI Docs `--max-old-space-size` (https://nodejs.org/api/cli.html#--max-old-space-sizesize-in-mib) and `process.memoryUsage()` specification

```text
<--- Last few GCs --->
[18:0x62b4a10]    48219 ms: Mark-Compact 714.2 (741.8) -> 712.9 (742.3) MB, 412.5 / 0.0 ms  (average mu = 0.091) allocation failure; scavenge might not succeed

FATAL ERROR: Ineffective mark-compacts near heap limit Allocation failed - JavaScript heap out of memory
```

## 1. Root Cause Analysis: V8 Heap vs. Total Container RSS

Although Node.js 12+ inspects container cgroup limits (`memory.max` on cgroup v2 or `memory.limit_in_bytes` on cgroup v1) to scale V8's default heap ceiling downward, **V8's old-space heap is only a fraction of a Node.js process's total RSS (Resident Set Size)**:

1. **Non-heap memory lives outside `--max-old-space-size`**: V8 new-space/code-space, `libuv` thread pools, native C++ addons, and especially off-heap **`Buffer`** allocations (like streaming uploads or `zlib` buffers) all count toward the container's `memory.current` in cgroup v2, even though they do not appear in `heapUsed`.
2. **Heuristic gap**: On a `1024 MiB` container, if V8 sets its old-space ceiling too close to `1024 MiB`, native buffers plus V8 heap push total RSS past `memory.max` and trigger the kernel OOM killer (`Exit Code 137`). Conversely, if a developer hardcodes `--max-old-space-size=256` on a `1024 MiB` pod for "safety", V8 triggers premature `JavaScript heap out of memory` crashes during legitimate bursts.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams see heap or OOM errors in Node.js pods, two common reactions make reliability worse:

1. **Setting `--max-old-space-size=4096` inside a `1024 MiB` pod**: Raising the V8 ceiling above the Kubernetes container limit disables V8's early GC pressure and guarantees the Linux kernel kills the pod abruptly with `SIGKILL` (`OOMKilled`) instead of allowing clean diagnostics or graceful shutdown.
2. **Hardcoding `--max-old-space-size=716` in `package.json` for all environments**: If operations later scales the Kubernetes deployment from `1024 MiB` to `2048 MiB`, the hardcoded `716 MiB` flag leaves half the newly paid RAM unusable by V8.

## 3. Production Fix: Budget 70% of `cgroup v2` `memory.max` Dynamically

As recommended in the official Node.js CLI documentation (for example, setting `1536 MiB` on a `2048 MiB` system—roughly **70% to 75%** of total memory), reserve **25% to 30% headroom** for `Buffer` allocations, V8 non-old spaces, and OS overhead.

For a `1024 MiB` container (`1024 * 70 / 100 = 716 MiB`), compute `--max-old-space-size` dynamically from `/sys/fs/cgroup/memory.max` at container startup:

```diff
--- a/docker/entrypoint.sh
+++ b/docker/entrypoint.sh
@@ -1,2 +1,11 @@
 #!/usr/bin/env bash
-exec node dist/server.js
+set -euo pipefail
+if [ -r /sys/fs/cgroup/memory.max ]; then
+  MEM_MAX=$(cat /sys/fs/cgroup/memory.max)
+  if [ "$MEM_MAX" != "max" ]; then
+    MEM_MIB=$((MEM_MAX / 1024 / 1024))
+    HEAP_MIB=$((MEM_MIB * 70 / 100))
+    exec node --max-old-space-size="$HEAP_MIB" dist/server.js
+  fi
+fi
+exec node dist/server.js
```

### Runtime Diagnostics Inside Node.js

Log `process.memoryUsage()` periodically during load tests to verify the gap between `heapUsed` / `heapTotal` and `rss` + `arrayBuffers`:

```javascript
setInterval(() => {
  const m = process.memoryUsage();
  const toMiB = (bytes) => Math.round(bytes / 1024 / 1024);
  console.log({
    rssMiB: toMiB(m.rss),
    heapTotalMiB: toMiB(m.heapTotal),
    heapUsedMiB: toMiB(m.heapUsed),
    externalMiB: toMiB(m.external),
  });
}, 30000).unref();
```

### Verification Commands

Verify the cgroup v2 limit and the computed Node.js `--max-old-space-size` flag inside the running pod:

```bash
kubectl exec -it deploy/web-api -- cat /sys/fs/cgroup/memory.max
kubectl exec -it deploy/web-api -- node -e "console.log(require('v8').getHeapStatistics().heap_size_limit / 1024 / 1024)"
```

## 4. When NOT to Rely on `--max-old-space-size` Alone (Trade-offs)

- **Off-heap `Buffer` or native C++ addon leaks**: Streaming uploads, `sharp`/`libvips`, `zlib`, and WebAssembly allocations sit outside V8 old-space (`external` / `arrayBuffers`). Lowering `--max-old-space-size` will not stop native memory leaks from triggering `OOMKilled` (`Exit Code 137`).
- **Tiny containers (`<= 256 MiB`)**: On very small pods, reserving 30% headroom leaves too little V8 old-space for modern frameworks (Next.js/NestJS). Either raise the container limit or inspect heap snapshots (`--heapsnapshot-near-heap-limit=1`).
- **Fixed `NODE_OPTIONS` overriding entrypoint scripts**: Verify no Kubernetes `env` var hardcodes a stale `--max-old-space-size`, because CLI flags and `NODE_OPTIONS` precedence can silently override dynamic calculations.

*(Note: Ratios and APIs follow Node.js official CLI and `process.memoryUsage()` documentation.)*

## 5. Summary

1. Node.js `rss` includes `Buffer` allocations and C++ overhead outside V8's `--max-old-space-size`.
2. Budget `--max-old-space-size` at **70% to 75%** of your cgroup v2 `memory.max` (e.g., `716 MiB` for `1024 MiB`, `1536 MiB` for `2048 MiB`).
3. Compute the flag dynamically in `entrypoint.sh` from `/sys/fs/cgroup/memory.max` (or export it via `NODE_OPTIONS`) so Kubernetes resource changes take effect automatically without rebuilding your container image.

---

## Related Troubleshooting Guides

- [Fixing PyTorch CUDA OOM: Allocator Memory Fragmentation & max_split_size_mb Tuning](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/23/pytorch-cuda-oom-memory-fragmentation.html)
- [Preventing Go OOMKilled (137) with GOMEMLIMIT and cgroup v2](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/23/go-gomemlimit-cgroup-v2-oomkilled.html)
- [Preventing Linux Memory Thrashing Lockups with systemd-oomd and cgroup v2 PSI: Why Swapless Hosts Freeze Before Kernel OOM Fires](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/19/linux-systemd-oomd-psi-cgroup-v2-thrashing-prevention.html)
