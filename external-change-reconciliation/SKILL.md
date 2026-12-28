---
name: external-change-reconciliation
description: Handle EXTERNAL_CHANGE, MINI_SAME_OPERATION_CHANGE, and MINI_OTHER_WORKER_CHANGE file version conflicts safely under Mini's filesystem-authority ConsistencyLayer.
aliases: [consistency-layer, external-file-change]
triggers: [EXTERNAL_CHANGE, PATCH_REJECTED_STALE_BASE, EDIT_REBASE_EXHAUSTED, file modified externally]
allowed-tools: Read, Edit, Write, Grep
---

# Filesystem Consistency & External Change Reconciliation

Mini enforces **filesystem authority**: human/IDE edits on disk always take precedence over stale agent context (`src/consistency/*`).

## 1. Three-Way Attribution Matrix
- **`EXTERNAL_CHANGE` (User / IDE / External Tool)**: **STOP**. Never overwrite the file or recreate an externally deleted file. Call `Read` to inspect the user's new content, invalidate affected plan assumptions, and adapt your edit to preserve their changes.
- **`MINI_SAME_OPERATION_CHANGE`**: Bounded automatic rebase (`MINI_REBASE_MAX`, default `3`). If `EDIT_REBASE_EXHAUSTED` fires, stop issuing fragmented per-line `Edit` calls — `Read` the file once and apply all remaining edits cleanly.
- **`MINI_OTHER_WORKER_CHANGE`**: Coordinate via single-writer file ownership (`FanoutScheduler`); re-read and rebase onto the sibling worker's committed state.
