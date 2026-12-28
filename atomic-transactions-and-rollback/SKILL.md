---
name: atomic-transactions-and-rollback
description: Execute multi-file workspace edits inside ACID-style snapshots with 7 built-in verification plugins and automatic rollback on failure (src/transaction/*).
aliases: [edit-transactions, workspace-rollback]
triggers: [atomic transaction, rollback edits, batch transaction, snapshot rollback]
allowed-tools: Read, Edit, Write, Bash
paths: ["src/transaction/**"]
---

# Atomic Workspace Transactions & Rollback Playbook

## 1. Transaction Lifecycle (`TransactionEngine`)
Mutating file tools (`Write`, `Edit`) run inside pre-edit snapshots (`SnapshotManager`) with explicit state transitions (`PENDING -> ACTIVE -> VERIFYING -> COMMITTED | ROLLED_BACK`). Use `executeBatchTransaction` when coordinated multi-file refactors must either all pass verification or roll back atomically.

## 2. Seven Built-In Verification Plugins (`src/transaction/plugins/builtin.ts`)
`syntaxPlugin` (tree-sitter), `jsonPlugin`, `typescriptPlugin`, `eslintPlugin`, `formatterPlugin`, `buildPlugin`, and `unitTestPlugin`.

## 3. Snapshot Exclusions & Ownership Rules
- Build/dependency directories (`dist`, `build`, `out`, `target`, `.next`, `node_modules`) are excluded from file snapshots — re-run `npm run build` after a rollback if compiled outputs were regenerated.
- Rollback checks post-write content hashes (`ConsistencyLayer`) and refuses to clobber files modified externally by the user after Mini's write.
