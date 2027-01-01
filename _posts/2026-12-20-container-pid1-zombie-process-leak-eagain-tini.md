---
date: 2026-12-20 11:34:47 +0900
layout: post
title: "Resolving Container PID 1 Zombie Process Leaks (EAGAIN): Why Raising pids.max Fails and How tini, --init, and waitpid() Reaping Work"
category: Systems & Networking
tags: [Docker, Kubernetes, Linux, PID1, Zombie, EAGAIN, tini, SRE, Troubleshooting]
pair_id: pair_20261220
fact_check_sources:
  - "https://docs.docker.com/engine/reference/run/#specify-an-init-process"
  - "https://github.com/krallin/tini"
  - "https://man7.org/linux/man-pages/man2/waitpid.2.html"
verification_date: "2026-12-03"
---

Long-running Docker containers and Kubernetes Pods that invoke short-lived subprocesses—such as PDF renderers, FFmpeg workers, Git CLI runners, or Python `subprocess` pipelines—frequently degrade over days until every `fork()` or `exec()` call crashes with `EAGAIN: Resource temporarily unavailable`. Even `docker exec` and `kubectl exec` fail to attach a debugging shell, while memory and CPU dashboards look completely healthy. The hidden culprit is **PID 1 zombie accumulation**: an application or shell running as PID 1 inside the container PID namespace never calls `waitpid()` on reparented orphans, exhausting the cgroup `pids.max` or host `kernel.pid_max` ceiling.

## 1. Raw Error Logs & Incident Symptoms

During sustained document-conversion traffic, the worker runtime began throwing `EAGAIN` errors across stderr and health-check probes:

```text
[ERROR] Error: spawn /usr/bin/pdftoppm EAGAIN (Resource temporarily unavailable)
[ERROR] bash: fork: retry: Resource temporarily unavailable
[ERROR] OCI runtime exec failed: exec failed: unable to start container process: fork/exec /bin/sh: resource temporarily unavailable: unknown
```

Inspecting the container PID table from the host node revealed thousands of `<defunct>` zombie processes and a saturated cgroup `pids.current`:

```bash
$ cat /sys/fs/cgroup/system.slice/docker-9f81c2.scope/pids.current
4096
$ cat /sys/fs/cgroup/system.slice/docker-9f81c2.scope/pids.max
4096

$ ps -ef | grep defunct | head -n 5
appuser  18204     1  0 01:14 ?        00:00:00 [pdftoppm] <defunct>
appuser  18209     1  0 01:14 ?        00:00:00 [pdftoppm] <defunct>
appuser  18215     1  0 01:15 ?        00:00:00 [gs] <defunct>
```

Notice the parent PID (`PPID`) column: every zombie was reparented to `1` (the Node.js worker running as PID 1 inside the container namespace).

## 2. Wrong Fix & Failed Initial Attempt: Raising `pids.max` Without Fixing PID 1

An initial workaround doubled the container cgroup limit from `pids.max=4096` to `8192` and bumped `kernel.pid_max` on the host. While the worker survived slightly longer, zombie processes continued accumulating linearly at ~120 per hour until the new `8192` ceiling also saturated with `EAGAIN`. Worse, `docker stop` consistently hung for the full 10-second grace period before sending `SIGKILL`, because the kernel ignores default `SIGTERM` actions for PID 1 unless an explicit handler is registered.

Raising `pids.max` only delays the outage; it never reaps orphaned child descriptors from the kernel process table.

## 3. Root Cause: Linux PID 1 Signal & `waitpid(2)` Semantics

Per the Linux `waitpid(2)` specification and Docker Engine init documentation, PID 1 (`init`) carries two non-negotiable kernel responsibilities inside any PID namespace:

> Source: [Docker Engine --init Reference](https://docs.docker.com/engine/reference/run/#specify-an-init-process) & [waitpid(2) Manual Page](https://man7.org/linux/man-pages/man2/waitpid.2.html)

![Container PID 1 Zombie Leak (EAGAIN) vs tini / --init Reaping](/assets/images/diagram_container_pid1_zombie_tini.png)

1. **Orphan Reparenting & Zombie Reaping**: Whenever an intermediate process exits before its children, the kernel reparents those orphaned children to PID 1. When those children eventually terminate, they remain in the `<defunct>` zombie state—occupying a PID slot in the kernel process table—until PID 1 calls `wait()` or `waitpid()` to read their exit status.
2. **Default Signal Immunity**: The Linux kernel suppresses default `SIGTERM` and `SIGINT` termination behavior for PID 1. Unless the application explicitly traps those signals, `docker stop` waits 10 seconds and resorts to an ungraceful `SIGKILL`.
3. **Why `tini` Fixes Both**: Running `tini` as PID 1 spawns the application as PID 2, forwards `SIGTERM`/`SIGINT` cleanly for zero-delay shutdowns, and runs a dedicated `waitpid()` loop to reap all orphaned children automatically.

## 4. Production Remediation (Before / After Diff)

For standalone containers, pass `--init` (`docker run --init`) or set `init: true` in `compose.yaml`. To make the container image self-contained across Kubernetes and Docker without relying on runtime flags, bake `tini` directly into the `Dockerfile`:

```diff
--- a/Dockerfile
+++ b/Dockerfile
@@ -1,4 +1,6 @@
 FROM node:20-alpine
+RUN apk add --no-cache tini
 WORKDIR /app
 COPY . /app
+ENTRYPOINT ["/sbin/tini", "--"]
 CMD ["node", "server.js"]
```

*(Note: In Kubernetes Pods with multiple containers that share process trees, you can also enable `shareProcessNamespace: true` in the Pod spec so the Kubernetes `pause` container acts as PID 1 and reaps orphaned zombies.)*

## 5. Verification & Prometheus Alerting

Rebuild and start the container, then confirm `tini` holds PID 1, the application runs as PID 2, `docker stop` exits immediately, and `<defunct>` counts remain zero:

```bash
$ docker exec worker-app ps -ef
PID   USER     TIME  COMMAND
    1 appuser   0:00 /sbin/tini -- node server.js
    2 appuser   0:02 node server.js

$ kubectl -n prod get pods -l app=worker-app && docker exec worker-app sh -c "ps -ef | grep -c '[d]efunct' || true"
0
```

Monitor cgroup PID saturation in Prometheus via `cAdvisor` metrics using explicit aggregation:

```promql
# Alert when container PID usage exceeds 80% of cgroup pids.max
(
  sum by (namespace, pod, container) (container_processes)
  /
  sum by (namespace, pod, container) (container_spec_pids_limit > 0)
) > 0.80
```

Baking `tini` into container entrypoints eliminates silent PID 1 zombie leaks and guarantees graceful `SIGTERM` propagation in production.

---

## Related Troubleshooting Guides

- [JVM Metaspace OutOfMemoryError & ClassLoader Leaks: Why Jacking Up MaxMetaspaceSize Fails and How Native Memory Tracking Fixes It](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/08/jvm-metaspace-oom-classloader-leaks.html)
- [PostgreSQL Connection Exhaustion & 53300 'sorry, too many clients already': Why Increasing max_connections Fails and How PgBouncer Fixes It](https://dev.ideaspot360.com/database%20&%20storage/2026/11/06/postgres-connection-pool-exhaustion-pgbouncer.html)
- [Resolving Kubernetes etcd 'mvcc: database space exceeded' (NOSPACE Alarm): Why Raising Quota Alone Fails and How Compact, Defrag, & Disarm Recover Writes](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/18/kubernetes-etcd-mvcc-database-space-exceeded-nospace.html)
