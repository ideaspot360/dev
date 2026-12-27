---
date: 2026-12-25 10:14:29 +0900
layout: post
title: "Fixing Python asyncio Event Loop Blocking with to_thread"
category: Systems & Networking
tags: [Python, asyncio, Event Loop, asyncio.to_thread, PYTHONASYNCIODEBUG, FastAPI, Troubleshooting]
pair_id: "pair_20261225"
fact_check_sources:
  - "https://docs.python.org/3/library/asyncio-task.html#asyncio.to_thread"
  - "https://docs.python.org/3/library/asyncio-dev.html#debug-mode"
verification_date: "2026-12-23"
---

Asynchronous Python services built with `FastAPI`, `aiohttp`, or `asyncio` are designed to handle thousands of concurrent I/O-bound connections on a single OS thread. Yet in production, a single endpoint calling a synchronous library can freeze the entire server—causing Kubernetes liveness probes to time out and `/healthz` checks to stall for seconds even when CPU utilization looks low.

> Reference: Python 3 Official Docs `asyncio.to_thread` and `Developing with asyncio` Debug Mode (https://docs.python.org/3/library/asyncio-dev.html#debug-mode)

```text
WARNING:asyncio:Executing <Task pending name='Task-14' coro=<generate_report() running at app/api.py:42> wait_for=<Future ...>> took 4.182 seconds
ERROR:uvicorn.error:Healthcheck /healthz timed out after 3000ms (ConnectionResetError)
```

## 1. Root Cause Analysis: Cooperative Multitasking Starvation

Python's `asyncio` relies on **cooperative multitasking** inside a single-threaded event loop. Coroutines only yield control back to the event loop when they hit an `await` expression on a non-blocking `Awaitable` (such as `await httpx_client.get(...)` or `await asyncpg_conn.fetch(...)`).

If an `async def` handler calls a synchronous blocking function—such as `requests.get()`, `time.sleep()`, `hashlib.pbkdf2_hmac()`, or synchronous `boto3` S3 uploads—that function **never yields** to the event loop until it finishes. While that single call blocks:

1. No other coroutine in the same worker process can resume or accept new sockets.
2. Timers, heartbeats, and `/healthz` endpoints stall behind the blocked thread.
3. Because only one OS thread is stuck waiting on a socket or disk, aggregate CPU usage often sits below `15%`, hiding the bottleneck from standard CPU dashboards.

## 2. Why Naive Fixes Fail (Wrong Fix)

When teams see `/healthz` timeouts on an async service, two common workarounds fail to fix the root cause:

1. **Wrapping a synchronous call in `async def` without offloading**: Simply adding `async def` to a function that calls `requests.post()` does **not** make it asynchronous; it still blocks the event loop thread synchronously.
2. **Multiplying Uvicorn/Gunicorn worker processes blindly (`--workers 16`)**: Adding more OS processes masks occasional stalls at low traffic, but consumes 16x memory and still leaves each worker vulnerable to total freeze whenever multiple requests hit the blocking endpoint simultaneously.

## 3. Detecting and Fixing Blocking Calls (`PYTHONASYNCIODEBUG` + `asyncio.to_thread`)

### Step 1: Catch Slow Callbacks with `PYTHONASYNCIODEBUG=1`

Python's built-in asyncio debug mode (enabled via `PYTHONASYNCIODEBUG=1` or `-X dev`) instruments the event loop and emits a `WARNING` whenever any callback or task step blocks the loop longer than `loop.slow_callback_duration` (default `0.1` seconds, i.e., 100 ms).

```bash
PYTHONASYNCIODEBUG=1 uvicorn app.main:app --host 0.0.0.0 --port 8000
```

You can also tune the threshold programmatically during staging diagnostics:

```python
import asyncio

async def configure_debug_threshold() -> None:
    loop = asyncio.get_running_loop()
    loop.set_debug(True)
    loop.slow_callback_duration = 0.05  # Warn on any blocking step > 50ms
```

### Step 2: Offload Blocking Code with `asyncio.to_thread` (Python 3.9+)

Whenever replacing a synchronous SDK (like `boto3` or legacy `pyodbc`) with a native async client is not immediately feasible, offload the blocking function to the default `ThreadPoolExecutor` using `asyncio.to_thread()`. It preserves `contextvars` automatically and keeps the event loop responsive while the OS thread waits.

```diff
--- a/app/api.py
+++ b/app/api.py
@@ -1,5 +1,6 @@
+import asyncio
 import requests
 
 async def fetch_partner_status(url: str) -> dict:
-    resp = requests.get(url, timeout=5)
+    resp = await asyncio.to_thread(requests.get, url, timeout=5)
     return resp.json()
```

Note that `asyncio.to_thread` is ideal for **blocking I/O** (because Python releases the GIL during network/disk syscalls). For heavy **CPU-bound** work (such as PDF rendering or image compression), use `loop.run_in_executor(process_pool, ...)` with `concurrent.futures.ProcessPoolExecutor` instead so CPU work bypasses the GIL.

### Local Reproducible Benchmark (Blocking vs `asyncio.to_thread`)

We reproduced event-loop starvation locally on Python 3 with a heartbeat coroutine waking every `50 ms` alongside a `250 ms` blocking `time.sleep(0.25)` call:

```text
use_thread=False max_lag_ms=213.2 delays_ms=[213.2, 9.4, 4.1, 54.3, 37.1]
use_thread=True  max_lag_ms=14.4  delays_ms=[14.4, 13.0, 10.7, 11.2, 11.4]
```

Moving the blocking call into `asyncio.to_thread` reduced peak heartbeat stall from **`213.2 ms` to `14.4 ms`** (roughly a `14.8x` reduction) without adding extra worker processes.

### When NOT to Use `asyncio.to_thread` (Failure Conditions & Trade-offs)

- **CPU-bound computation**: Because of CPython's GIL, offloading tight Python loops, PDF rendering, or JSON serialization to threads still contends on the GIL. Use `ProcessPoolExecutor` or native C/Rust extensions instead.
- **Unbounded concurrency against slow upstreams**: The default executor has a finite worker pool (`min(32, os.cpu_count() + 4)` in Python 3.8+). If hundreds of slow calls flood `to_thread`, thread pool exhaustion becomes the new bottleneck—always bound concurrency with `asyncio.Semaphore` and strict timeouts.
- **Cancelling in-flight calls**: Cancelling an `asyncio` task waiting on `to_thread` does **not** kill the underlying OS thread. A hung `requests.get()` without a `timeout` keeps holding a worker thread indefinitely.

### Verification Commands

Confirm that `/healthz` stays sub-10ms even while `/partner-status` executes a slow blocking external call, and verify zero slow-callback warnings in logs:

```bash
curl -s -w "healthz_time=%{time_total}\n" http://127.0.0.1:8000/healthz
PYTHONASYNCIODEBUG=1 pytest tests/test_event_loop_responsiveness.py -v
```

## 4. Summary

1. An `async def` function calling synchronous I/O (`requests`, `time.sleep`, `boto3`) freezes the entire `asyncio` event loop thread.
2. Enable `PYTHONASYNCIODEBUG=1` (default `slow_callback_duration = 0.1` seconds) to pinpoint exact blocking coroutines in staging.
3. Offload unavoidable blocking I/O via `await asyncio.to_thread(...)` (Python 3.9+) or migrate to native async clients (`httpx.AsyncClient`), and route CPU-heavy tasks to `ProcessPoolExecutor`.

---

## Related Troubleshooting Guides

- [Fixing Docker /dev/shm Exhaustion: Python PyTorch DataLoader Bus Error (SIGBUS)](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/11/docker-dev-shm-exhaustion-pytorch-dataloader-sigbus.html)
- [Kubernetes Node NotReady & PLEG (Pod Lifecycle Event Generator) Is Not Healthy](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/06/kubernetes-node-notready-pleg-unhealthy-containerd.html)
- [Preventing Infinite Tool-Calling Loops & Runaway Cost Spikes in LLM Autonomous Agents](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/26/langchain-llamaindex-infinite-tool-calling-loop.html)
