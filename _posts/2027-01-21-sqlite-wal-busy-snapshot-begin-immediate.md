---
layout: post
title: "Fixing SQLite SQLITE_BUSY_SNAPSHOT with BEGIN IMMEDIATE"
date: 2027-01-21 10:21:08 +0900
categories: ["Database & Storage"]
category: "Database & Storage"
tags: ["sqlite", "wal", "sqlite-busy", "concurrency", "troubleshooting"]
pair_id: pair_20270121
verification_date: "2026-12-23"
fact_check_sources:
  - "https://www.sqlite.org/wal.html"
  - "https://www.sqlite.org/lang_transaction.html"
description: "Why enabling WAL mode and PRAGMA busy_timeout alone still throws SQLITE_BUSY_SNAPSHOT in SQLite, and how BEGIN IMMEDIATE resolves write-upgrade deadlocks."
---

Many engineering teams enable Write-Ahead Logging (`PRAGMA journal_mode = WAL;`) and configure `PRAGMA busy_timeout = 5000;` on SQLite expecting concurrent web requests to stop failing with `database is locked`. Yet under moderate write concurrency, applications still intermittently throw immediate `SQLITE_BUSY` errors—often in under 1 millisecond, seemingly ignoring `busy_timeout` completely.

## Raw Error Signature

In Python (`sqlite3`), Node.js (`better-sqlite3`), or Go (`database/sql`), the failure surfaces as an abrupt exception during an `INSERT`, `UPDATE`, or `DELETE` inside a transaction:

```text
sqlite3.OperationalError: database is locked
[SQLITE_BUSY_SNAPSHOT (517)] Error: cannot start or upgrade a transaction within a stale snapshot
[app-worker-2] Failed write on order_id=891042 after 0.4ms (configured busy_timeout=5000ms)
```

Notice the elapsed time (`0.4ms`) despite a `5000ms` timeout. That signature proves SQLite did **not** wait on the busy handler—it aborted immediately to prevent snapshot corruption.

![SQLite SQLITE_BUSY_SNAPSHOT and BEGIN IMMEDIATE Recovery Flow](/assets/images/sqlite-wal-busy-snapshot-diagram.png)

## Root Cause: Deferred Read-to-Write Transaction Upgrade

In SQLite, a plain `BEGIN` statement (and the implicit transaction started by most ORMs and drivers) defaults to **`BEGIN DEFERRED`**:

1. **Snapshot Pinned on First Read**: Connection A starts a deferred transaction and executes a `SELECT`. SQLite acquires a **read** lock and pins Connection A to snapshot `S1`.
2. **Concurrent Commit Advances DB**: Connection B starts a write transaction, modifies a row, and commits, advancing the WAL database state to snapshot `S2`.
3. **Stale Snapshot Upgrade Failure**: Connection A now runs `UPDATE` inside the same deferred transaction. SQLite cannot safely upgrade a read transaction on snapshot `S1` to a write transaction on snapshot `S2` because Connection A's earlier reads are already stale.
4. **`busy_timeout` Is Bypassed**: Retrying would not fix a stale snapshot, so SQLite **immediately** returns `SQLITE_BUSY_SNAPSHOT` (extended error code `517`, primary code `SQLITE_BUSY`) without invoking the `busy_timeout` handler. Unlike lock contention at transaction start, waiting 5 seconds or 60 seconds cannot undo the fact that Connection A already observed an older database revision.
5. **WAL Checkpoint & Connection Hygiene**: In addition, `PRAGMA busy_timeout` is strictly a **per-connection** pragma—if a worker pool opens a new connection without re-applying it, writes fail immediately on ordinary lock contention too. Pairing `PRAGMA synchronous = NORMAL;` with WAL mode reduces `fsync` overhead on every commit while remaining crash-safe against application crashes (only a sudden OS/power loss can roll back the very last un-synced transactions).

## Wrong Fix vs. Production Fix

* **Wrong Fix**: Raising `PRAGMA busy_timeout` from `5000` to `60000` or wrapping writes in a blind sleep loop. Because `SQLITE_BUSY_SNAPSHOT` never enters the busy handler, a `60-second` timeout still fails in `<1ms`.
* **Production Fix**: Combine all three SQLite concurrency pillars together:
  * Enable **`PRAGMA journal_mode = WAL;`** so readers never block writers and writers never block readers.
  * Set **`PRAGMA busy_timeout = 5000;`** on **every** connection upon open (it is a per-connection setting, not persisted in the database header).
  * Start every read-then-write transaction with **`BEGIN IMMEDIATE;`** so the connection acquires the reserved write lock **before** reading any snapshot, allowing `busy_timeout` to cleanly serialize concurrent writers.

## Code Diff & Verification

Update database transaction initialization from implicit deferred transactions to explicit `BEGIN IMMEDIATE` with per-connection pragmas:

```diff
--- a/app/db.py
+++ b/app/db.py
@@ -14,9 +14,10 @@
 def open_conn(path: str) -> sqlite3.Connection:
     conn = sqlite3.connect(path, isolation_level=None)
     conn.execute("PRAGMA journal_mode = WAL;")
     conn.execute("PRAGMA busy_timeout = 5000;")
+    conn.execute("PRAGMA synchronous = NORMAL;")
     return conn
 
 def update_balance(conn, user_id, delta):
-    conn.execute("BEGIN")
+    conn.execute("BEGIN IMMEDIATE")
     bal = conn.execute("SELECT bal FROM wallets WHERE id=?", (user_id,)).fetchone()[0]
```

Keep write transactions as short as possible—never perform external HTTP calls or slow CPU work between `BEGIN IMMEDIATE` and `COMMIT`. If your application still catches extended error code `517` (`SQLITE_BUSY_SNAPSHOT`), always execute an explicit `ROLLBACK` and retry the entire transaction from the start (in Go drivers, passing `_txlock=immediate` in the DSN enforces immediate locking consistently).

Verify WAL mode, `busy_timeout`, and write-lock behavior directly with the `sqlite3` CLI and service health endpoint:

```bash
sqlite3 app.db "PRAGMA journal_mode; PRAGMA busy_timeout; PRAGMA wal_checkpoint(PASSIVE);"
curl -s "http://localhost:8080/healthz/db"
```

Confirm `journal_mode` returns `wal` (persisted in the DB file), `busy_timeout` matches your application connection initialization, and `/healthz/db` stays `200 OK` under concurrent write load. Also note that SQLite WAL relies on shared memory files (`-wal` and `-shm`) on a local POSIX filesystem—do **not** place WAL-mode SQLite databases on NFS or network filesystems without specialized locking support, because shared-memory coordination breaks across hosts. For continuous observability in Prometheus (via custom application metrics exported by your Go/Python/Node service), monitor SQLite busy retry/error rates by transaction outcome:

```promql
sum by (instance, op) (rate(app_sqlite_errors_total{code=~"SQLITE_BUSY.*"}[5m]))
/
clamp_min(sum by (instance, op) (rate(app_sqlite_queries_total[5m])), 1)
```

A drop in `SQLITE_BUSY_SNAPSHOT` errors to zero alongside bounded p99 write latency confirms that writers are cleanly serializing through `BEGIN IMMEDIATE` and `busy_timeout`.

## When NOT to Use `BEGIN IMMEDIATE` on Every Transaction (Trade-offs)

- **Read-only queries and reporting scans**: Starting read-only work with `BEGIN IMMEDIATE` needlessly acquires the single writer lock, serializing pure readers against genuine writers even though WAL mode allows unlimited concurrent reads.
- **High-fan-out multi-writer workloads across hosts**: `BEGIN IMMEDIATE` only coordinates writers on a **single local host** with a shared POSIX filesystem; if multiple pods or servers need concurrent writes over network storage, migrate to PostgreSQL or a client-server database instead of forcing SQLite WAL over NFS.
- **Long-running interactive transactions**: Holding the reserved write lock across user input or external API calls blocks every other writer until `busy_timeout` expires, turning rare snapshot conflicts into global write stalls.

## References

* [SQLite Official Docs — Write-Ahead Logging (WAL)](https://www.sqlite.org/wal.html)
* [SQLite Official Docs — Transactions (`DEFERRED`, `IMMEDIATE`, `EXCLUSIVE`)](https://www.sqlite.org/lang_transaction.html)
