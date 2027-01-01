---
date: 2026-12-17 10:18:37 +0900
layout: post
title: "Resolving Linux df vs du Mismatch: Tracking Deleted Open File Descriptors (lsof +L1), Inode Exhaustion, and Zero-Downtime Reclaim"
category: Systems & Networking
tags: [Linux, Filesystem, lsof, df, du, Inode, ENOSPC, SRE, Troubleshooting]
pair_id: pair_20261217
fact_check_sources:
  - "https://man7.org/linux/man-pages/man8/lsof.8.html"
  - "https://www.kernel.org/doc/html/latest/filesystems/vfs.html"
  - "https://man7.org/linux/man-pages/man1/df.1.html"
  - "https://man7.org/linux/man-pages/man8/logrotate.8.html"
verification_date: "2026-12-03"
---

One of the most disorienting production storage incidents on Linux occurs when `df -h` reports `100%` disk utilization and applications fail with `ENOSPC: No space left on device`, yet `du -sh /*` accounts for only 30% of the volume capacity. When an operator deletes a multi-gigabyte log file with `rm` while a daemon still holds an open file descriptor (FD), the directory entry disappears from `du` while the kernel retains every underlying data block until the last FD closes. This post-mortem dissects the VFS unlink lifecycle, contrasts deleted-open FD leaks against `df -i` inode exhaustion, and documents a zero-downtime remediation runbook.

## 1. Raw Error Logs & Incident Symptoms

During peak ingestion on a stateful log-aggregator node, the systemd journal and application stderr began emitting write failures:

```text
2026-12-03T04:12:08Z ERROR writer: flush batch failed: write /var/log/ingestor/pipeline.log: no space left on device (errno=28, ENOSPC)
systemd-journald[512]: Failed to rotate /var/log/journal/9a4f.../system.journal: No space left on device
```

An initial filesystem check revealed a stark 70 GB discrepancy between `df -h` (superblock accounting) and `du -sh` (directory tree traversal):

```bash
$ df -h /var/log
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme1n1    100G  100G     0  100% /var/log

$ sudo du -sh /var/log/* | sort -hr | head -n 5
24G     /var/log/journal
4.2G    /var/log/nginx
1.8G    /var/log/ingestor
120M    /var/log/audit
```

Checking inode utilization ruled out metadata exhaustion (`df -i` was healthy at 4%):

```bash
$ df -i /var/log
Filesystem     Inodes  IUsed   IFree IUse% Mounted on
/dev/nvme1n1  6553600 262144 6291456    4% /var/log
```

*(Note: If `df -i` shows `IUse% = 100%` despite free gigabytes in `df -h`, the root cause is millions of tiny 0-byte or cache files consuming all inode slots rather than deleted-open FDs.)*

## 2. Wrong Fix & Failed Initial Attempt: Blindly Running `rm -rf` and `kill -9`

Under pressure to restore writes immediately, an operator ran `rm -f /var/log/ingestor/pipeline.log*` expecting 70 GB of space to return instantly. Instead, `df -h` remained pinned at `100% Used`. Worse, a follow-up attempt to `kill -9` the ingestor process without draining its in-memory ring buffer caused 45 seconds of dropped telemetry events and left corrupted partial segments in the write-ahead buffer.

Deleting a path with `rm` only calls `unlink(2)` on the filename; it never revokes an active process's open file descriptor.

## 3. Root Cause: VFS Unlink Semantics & Open File Descriptors

Per the Linux Kernel Virtual Filesystem (VFS) specification and `lsof(8)` documentation, a file's data blocks and inode remain allocated on disk as long as **either** its link count (`nlink`) is greater than zero **or** at least one process holds an open file descriptor referencing that inode.

> Source: [Linux Kernel VFS Documentation](https://www.kernel.org/doc/html/latest/filesystems/vfs.html) & [lsof(8) Manual Page](https://man7.org/linux/man-pages/man8/lsof.8.html)

![Linux df vs du Mismatch and Deleted-Open Files Architecture](/assets/images/diagram_linux_df_du_deleted_open_files.png)

1. **`du` walks directory entries**: `du` recursively calls `stat()` on visible paths in the directory tree. Once `rm` unlinks `/var/log/ingestor/pipeline.log`, `nlink` drops to `0` and `du` can no longer see the 70 GB file.
2. **`df` reads the filesystem superblock**: `df` queries `statfs(2)` directly from the kernel superblock, which counts all blocks still pinned by active inodes—including unlinked inodes held open in `/proc/<PID>/fd/`.
3. **Locating the phantom blocks**: Running `lsof +L1` filters for open files whose link count is less than `1`:

```bash
$ sudo lsof +L1 /var/log
COMMAND    PID     USER   FD   TYPE DEVICE    SIZE/OFF NLINK    NODE NAME
ingestor 18422 ingestor    3w   REG  259,1 75161927680     0 1048592 /var/log/ingestor/pipeline.log (deleted)
```

Here, PID `18422` holds FD `3` (`3w`) open to a 70 GiB (`75161927680` bytes) unlinked inode (`NLINK=0`).

## 4. Production Remediation (Before / After Diff)

### Immediate Zero-Downtime Reclaim

If restarting the service gracefully (`sudo systemctl restart ingestor`) is acceptable, the process closes FD `3` cleanly and the kernel frees all 70 GiB immediately. When a stateful process **cannot** be restarted during peak traffic, truncate the kernel file descriptor in place via `/proc`:

```bash
# Verify the exact PID and FD first via lsof +L1
sudo truncate -s 0 /proc/18422/fd/3

# Confirm superblock blocks are reclaimed immediately
df -h /var/log
```

### Permanent Prevention (`logrotate` Configuration Diff)

The root trigger was a custom `logrotate` rule that rotated `/var/log/ingestor/*.log` without signaling the daemon to reopen its log handle (or using `copytruncate`). Below is the hardened `/etc/logrotate.d/ingestor` configuration:

```diff
--- a/etc/logrotate.d/ingestor
+++ b/etc/logrotate.d/ingestor
@@ -1,7 +1,11 @@
 /var/log/ingestor/*.log {
     daily
     rotate 7
     compress
     missingok
     notifempty
+    delaycompress
+    postrotate
+        /usr/bin/systemctl kill -s HUP ingestor.service >/dev/null 2>&1 || true
+    endscript
 }
```

*(Note: For legacy daemons that do not handle `SIGHUP` or `SIGUSR1` log reopening, replace `postrotate` with `copytruncate`, acknowledging the tiny race window between copy and truncation.)*

## 5. Verification & Prometheus Alerting

After applying `truncate -s 0 /proc/18422/fd/3` and reloading `logrotate`, verify both `df -h` and `lsof +L1`:

```bash
$ df -h /var/log
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme1n1    100G   30G   70G  30% /var/log

$ sudo lsof +L1 /var/log | wc -l
0
```

To catch silent disk or inode exhaustion before `ENOSPC` hits production workloads, configure Prometheus `node_exporter` alerts using explicit label aggregation:

```promql
# Alert when available filesystem space drops below 15% per instance and mountpoint
(
  sum by (instance, mountpoint) (node_filesystem_avail_bytes{fstype!~"tmpfs|overlay"})
  /
  sum by (instance, mountpoint) (node_filesystem_size_bytes{fstype!~"tmpfs|overlay"})
) < 0.15

# Alert when free inodes drop below 15% per instance and mountpoint
(
  sum by (instance, mountpoint) (node_filesystem_files_free{fstype!~"tmpfs|overlay"})
  /
  sum by (instance, mountpoint) (node_filesystem_files{fstype!~"tmpfs|overlay"})
) < 0.15
```

By pairing `lsof +L1` diagnostics with `SIGHUP`-aware `logrotate` hooks and superblock-level Prometheus alerts, operations teams eliminate phantom disk exhaustion without sacrificing stateful process uptime.

---

## Related Troubleshooting Guides

- [Resolving Linux Too Many Open Files (EMFILE & ENFILE): Tuning fs.nr_open, fs.file-max, and systemd LimitNOFILE in Production](https://dev.ideaspot360.com/systems%20&%20networking/2026/12/15/linux-fd-exhaustion-emfile-systemd-limitnofile.html)
- [Linux TCP TIME_WAIT Saturation & EADDRNOTAVAIL: Why tcp_tw_recycle Fails and How tcp_tw_reuse Solves Port Exhaustion](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/06/linux-tcp-timewait-port-exhaustion-eaddrnotavail.html)
- [Production Post-Mortem: Linux TCP TIME_WAIT Socket Exhaustion, 2MSL Mechanics, and tcp_tw_reuse Pitfalls](https://dev.ideaspot360.com/systems%20&%20networking/2026/11/18/linux-tcp-tw-reuse-timewait-socket-exhaustion.html)
