---
date: 2026-12-18 10:18:31 +0900
layout: post
title: "Resolving Kubernetes etcd 'mvcc: database space exceeded' (NOSPACE Alarm): Why Raising Quota Alone Fails and How Compact, Defrag, & Disarm Recover Writes"
category: Systems & Networking
tags: [Kubernetes, etcd, NOSPACE, MVCC, bbolt, SRE, DevOps, Troubleshooting]
pair_id: pair_20261218
fact_check_sources:
  - "https://etcd.io/docs/latest/op-guide/maintenance/"
  - "https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/"
verification_date: "2026-12-03"
---

When a Kubernetes control plane suddenly rejects all `kubectl apply`, Pod scheduling, and ConfigMap mutations with `etcdserver: mvcc: database space exceeded`, the underlying `etcd` cluster has hit its backend storage quota (`--quota-backend-bytes`, defaulting to `2 GB`) and locked itself into read-only maintenance mode. Because `etcd` uses Multi-Version Concurrency Control (MVCC) atop `bbolt`, even clusters with modest active object counts can exhaust 2 GB when controllers or operators churn Leases, Events, or Secrets rapidly. This post-mortem explains why raising `--quota-backend-bytes` or running `etcdctl compact` alone leaves the cluster frozen, and documents the exact three-step recovery and auto-compaction fix.

## 1. Raw Error Logs & Incident Symptoms

During a CI/CD deployment storm, `kube-apiserver` began failing all mutating API requests with HTTP 500 errors:

```text
E1203 05:14:09.118204 1 status.go:71] apiserver received an error that is not an error.Reason: etcdserver: mvcc: database space exceeded
Error from server (InternalError): Internal error occurred: failed calling webhook: etcdserver: mvcc: database space exceeded
```

Inspecting `etcdctl alarm list` and `endpoint status` confirmed the `NOSPACE` alarm and a 2.0 GiB `bbolt` database file:

```bash
$ etcdctl alarm list
memberID:8211f1d0f64f3269 alarm:NOSPACE

$ etcdctl endpoint status --write-out=table
+------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
|        ENDPOINT        |        ID        | VERSION | DB SIZE | IS LEADER | IS LEARNER | RAFT TERM | RAFT INDEX | RAFT APPLIED INDEX | ERRORS |
+------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
| https://127.0.0.1:2379 | 8211f1d0f64f3269 |  3.5.15 |  2.1 GB |      true |      false |        42 |    9842110 |            9842110 |        |
+------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
```

## 2. Wrong Fix & Failed Initial Attempt: Running `etcdctl compact` Alone

To restore writes quickly, an operator grabbed the latest revision and ran `etcdctl compact 9842110`. Although the command succeeded, `DB SIZE` stayed pinned at `2.1 GB` and `kubectl apply` continued failing with `mvcc: database space exceeded`.

In `etcd`, compaction only marks historical MVCC revisions as logically free inside `bbolt`—it never shrinks the physical file size on disk, and it never clears an active `NOSPACE` alarm. Likewise, merely bumping `--quota-backend-bytes` and restarting `etcd` without disarming the alarm leaves the cluster locked in maintenance mode.

## 3. Root Cause: MVCC Revision History & `bbolt` Free-List Fragmentation

Per the official `etcd` Maintenance Guide and Kubernetes etcd administration documentation, `etcd` preserves every historical key revision until compaction runs, and `bbolt` retains allocated pages until defragmentation rewrites the file.

> Source: [etcd Maintenance Documentation](https://etcd.io/docs/latest/op-guide/maintenance/) & [Kubernetes etcd Administration](https://kubernetes.io/docs/tasks/administer-cluster/configure-upgrade-etcd/)

![Kubernetes etcd NOSPACE Alarm: Compact, Defrag, and Disarm](/assets/images/diagram_etcd_nospace_compact_defrag_disarm.png)

1. **Logical Compaction (`compact`)**: Discards superseded MVCC revisions older than the target revision so `bbolt` can reuse those pages for future writes, but does not return blocks to the host filesystem.
2. **Physical Defragmentation (`defrag`)**: Rewrites the `bbolt` backend file per member, reclaiming free pages back to the OS filesystem. Because `defrag` temporarily blocks reads and writes on the target member, run it sequentially starting with followers before the leader.
3. **Explicit Alarm Clearance (`alarm disarm`)**: Even after `DB SIZE` drops to a few hundred megabytes, `etcd` refuses writes until `etcdctl alarm disarm` explicitly clears `alarm:NOSPACE`.

## 4. Production Remediation (Before / After Diff)

### Immediate 3-Step Recovery Sequence

```bash
# 1. Fetch current revision and compact MVCC history
REV=$(etcdctl endpoint status --write-out="json" | grep -o '"revision":[0-9]*' | grep -o '[0-9]*' | head -n 1)
etcdctl compact "$REV"

# 2. Defragment backend bbolt database across members (blocks member briefly)
etcdctl defrag --cluster

# 3. Disarm the NOSPACE maintenance lock
etcdctl alarm disarm
```

### Permanent Prevention (Static Pod Manifest Diff)

The root cause was missing `--auto-compaction-retention` alongside the default 2 GB `--quota-backend-bytes` ceiling in `/etc/kubernetes/manifests/etcd.yaml`:

```diff
--- a/etc/kubernetes/manifests/etcd.yaml
+++ b/etc/kubernetes/manifests/etcd.yaml
@@ -12,5 +12,7 @@ spec:
     - --data-dir=/var/lib/etcd
     - --listen-client-urls=https://127.0.0.1:2379
     - --listen-peer-urls=https://127.0.0.1:2380
+    - --auto-compaction-retention=30m
+    - --quota-backend-bytes=8589934592
     image: registry.k8s.io/etcd:3.5.15-0
     name: etcd
```

*(Note: `8589934592` bytes equals `8 GiB`, which is the maximum backend quota recommended by `etcd.io` before memory-mapping overhead degrades performance.)*

## 5. Verification & Prometheus Alerting

Confirm that `DB SIZE` shrank, `alarm list` is empty, and write operations succeed:

```bash
$ etcdctl alarm list
# (empty output)

$ etcdctl endpoint status --write-out=table
+------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
|        ENDPOINT        |        ID        | VERSION | DB SIZE | IS LEADER | IS LEARNER | RAFT TERM | RAFT INDEX | RAFT APPLIED INDEX | ERRORS |
+------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+
| https://127.0.0.1:2379 | 8211f1d0f64f3269 |  3.5.15 |  142 MB |      true |      false |        42 |    9842195 |            9842195 |        |
+------------------------+------------------+---------+---------+-----------+------------+-----------+------------+--------------------+--------+

$ kubectl -n kube-system get pods -l component=etcd && kubectl get nodes
```

Configure Prometheus alerts on `etcd_mvcc_db_total_size_in_bytes` and `etcd_server_quota_backend_bytes` using explicit aggregation so operations teams catch bloat at 75% quota:

```promql
# Alert when etcd DB size exceeds 75% of configured backend quota
(
  sum by (instance) (etcd_mvcc_db_total_size_in_bytes)
  /
  sum by (instance) (etcd_server_quota_backend_bytes)
) > 0.75
```

Enforcing periodic `--auto-compaction-retention` and following the strict `compact -> defrag -> alarm disarm` sequence keeps Kubernetes control-plane writes resilient against MVCC revision churn.

---

## Related Troubleshooting Guides

- [Resolving Kubernetes CFS CPU Throttling and p99 Latency Spikes](https://dev.ideaspot360.com/cloud%20&%20devops/2026/12/21/kubernetes-cfs-cpu-throttling-p99-latency.html)
- [Fixing Kubernetes Pod Eviction from Ephemeral Storage Exhaustion](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/kubernetes-pod-eviction-ephemeral-storage.html)
- [Resolving Linux Too Many Open Files (EMFILE & ENFILE) with systemd LimitNOFILE](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/15/linux-fd-exhaustion-emfile-systemd-limitnofile.html)
- [Resolving Docker Exit Code 137 (OOMKilled) in Production](https://dev.ideaspot360.com/cloud%20&%20devops/2026/11/03/resolving-docker-exit-code-137-oomkilled.html)
