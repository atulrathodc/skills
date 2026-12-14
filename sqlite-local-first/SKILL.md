---
name: sqlite-local-first
description: Configure high-concurrency SQLite with WAL mode, busy timeouts, prepared statements, FTS5, and safe migrations.
triggers: [sqlite, better-sqlite3, sqlite_busy, wal mode, fts5]
aliases: [sqlite, better-sqlite3]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# SQLite Local-First & High-Concurrency Patterns

Configure SQLite properly on connection open so it stays fast, durable, and free of `SQLITE_BUSY` errors.

## Connection Baseline PRAGMAs

Set immediately on every opened connection:
- `PRAGMA journal_mode = WAL;` — concurrent readers alongside a writer.
- `PRAGMA busy_timeout = 5000;` — wait gracefully on write contention instead of throwing `SQLITE_BUSY` immediately.
- `PRAGMA synchronous = NORMAL;` — safe and fast in WAL mode.
- `PRAGMA foreign_keys = ON;` — enforce referential integrity (off by default in SQLite!).
- `PRAGMA temp_store = MEMORY;` — keep temporary B-trees in RAM.

## Engineering Rules

- **Batch writes in transactions**: Wrap multi-row inserts/updates in `BEGIN IMMEDIATE ... COMMIT` (orders of magnitude faster and prevents mid-transaction upgrade deadlocks).
- **Parameterized prepared statements**: Never interpolate values into SQL strings; reuse prepared statements in hot loops.
- **Schema migrations**: Track schema version via `PRAGMA user_version` or a `schema_migrations` table, running each migration atomically inside a transaction.
- **Clean shutdown**: Close connections cleanly (and checkpoint WAL if needed) on process exit so `-wal`/`-shm` files stay bounded.
