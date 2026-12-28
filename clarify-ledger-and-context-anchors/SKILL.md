---
name: clarify-ledger-and-context-anchors
description: Prevent duplicate user clarification loops and post-compaction amnesia using Mini's ClarifyLedger, ContextAnchors, and RepositorySnapshot (`src/execution/clarifyLedger.ts`, `src/execution/contextAnchors.ts`, `src/execution/repositorySnapshot.ts`).
aliases: [clarify-ledger, context-anchors, repository-snapshot]
triggers: [ClarifyLedger, clarifyFingerprint, buildContextAnchors, mergeContextAnchors, repositorySnapshot]
allowed-tools: Read, Grep, Glob
---

# Clarify Ledger & Post-Compaction Context Anchors

Long-horizon runs fail in two classic ways: re-asking the user a question that was already answered (or declined), and losing capability/verification/budget state after context compaction. Mini eliminates both deterministically.

## 1. Run-Scoped Clarify Ledger (`src/execution/clarifyLedger.ts`)
- Computes a normalized semantic `clarifyFingerprint` for every proposed `question()` or approval modal.
- Enforces **four hard invariants**:
  1. **Settled-Question Non-Reopen**: Once a question is answered, declined, timed out, or settled by non-interactive policy, it can **never reopen** in the same run (eliminating infinite runtime-verify modal loops on `done()` retries).
  2. **Unresolved Duplicate Dedupe**: Identical pending questions collapse to one ledger entry.
  3. **Progress Gate Between Questions**: Forbids asking back-to-back clarifying questions when zero workspace/evidence progress occurred in between.
  4. **Waiting-vs-Active Liveness Accounting**: Suspends stall timers while awaiting human input and settles cleanly on cancellation or budget wall.

## 2. Post-Compaction Context Anchors & Snapshots (`src/execution/contextAnchors.ts`, `repositorySnapshot.ts`)
- Every semantic AND heuristic compaction path calls `injectContextAnchors`, folding three durable execution facts into `## CONTEXT ANCHORS` (merged monotonically via `mergeContextAnchors`) plus `### LIVE EXECUTION STATE (DO NOT REDO)`:
  1. **Capability State**: Probed `AVAILABLE` / `UNAVAILABLE` runtimes (e.g. missing iOS simulator) so the post-compaction turn never re-attempts impossible verification.
  2. **Verification Evidence**: Categories already `PASS`ed since the last edit + active background server shell IDs so running servers are never restarted blindly.
  3. **Budget & Modified File Inventory**: Exact `stepsUsed/maxSteps`, `tokensUsed`, and reconciled `filesModified` backed by `repositorySnapshot.ts` content hashes.
