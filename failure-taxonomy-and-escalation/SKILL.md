---
name: failure-taxonomy-and-escalation
description: Classify runtime, build, tool, and capability failures into Mini's deterministic failure taxonomy and L0-L7 recovery/escalation ladder (`src/execution/failures/taxonomy.ts`, `src/execution/failureRecovery.ts`, `src/engine/escalator.ts`, `src/runtime/recovery.ts`).
aliases: [failure-taxonomy, recovery-ladder, tier-escalation]
triggers: [FAILURE_META, RecoveryStrategy, Escalator, EscalationLevel, RECOVERY_LEVELS, RuntimeRecovery]
allowed-tools: Read, Grep, Glob
---

# Failure Taxonomy & L0–L7 Escalation Ladder

Mini never treats all errors with a generic "retry" loop. Every failure is deterministically fingerprinted and routed to the exact recovery rung (`L0`–`L7`) or model tier (`L1` -> `L2` -> `L3`) warranted by its failure class.

## 1. Deterministic Failure Taxonomy (`src/execution/failures/taxonomy.ts` & `failureRecovery.ts`)
- `FAILURE_META` maps each `FailureClass` to a bounded `RecoveryStrategy`, max attempts, and whether retrying on the same state is permitted:
  - **Transient Transport / Rate-Limit (`429`, `5xx`, `ECONNRESET`)**: Exponential backoff / `Retry-After` at transport (`withRetry`) or AIMD concurrency throttle in `swarmEngine`; never mutates workspace code.
  - **Malformed Tool / Schema / Truncation**: Immediate parameter repair or JSON-mode tool fallback (`shouldUseJsonToolMode`), or split-write guidance on `finishReason: "length"`.
  - **Edit Disambiguation (`OLD_STRING_NOT_FOUND`, `AMBIGUOUS`, `STALE_BASE`, `NOOP_EDIT`)**: Tool-level `EditRecoveryController` serves targeted line-numbered context and drops stale `ToolCallDedup` read caches.
  - **Environment Collision (`MISSING_DEPENDENCY`, `PORT_CONFLICT`, `STALE_RUNTIME`)**: Answered deterministically with the exact lockfile install command, nearest free port (`PORT=<free>`), or stale server restart.
  - **Implementation / Test / Build Failure**: Enters `DiagnosisBudget` -> Hypothesis Engine RCA (`L1`–`L5`) and, in multi-tier fan-out (`src/engine/escalator.ts` & `tierRouter.ts`), escalates `L1 -> L2 -> L3` with `buildEscalationContext` carrying prior attempt diffs and compiler output.
  - **Terminal Verification Capability (`TERMINAL_VERIFICATION_CAPABILITY`)**: Empty recovery ladder — bypasses `L0..L6` directly to **`L7` (honest terminal report)** when required hardware/simulator/emulator infrastructure does not exist on the host (`recoveryBypassed > 0`, `replansAfterCapabilityBlock === 0`).

## 2. Environment-Aware Recovery Identity
- `recoveryKey` folds the active `capabilityFingerprint(blockingCapabilities)` into the failure identity so if an operator boots a missing simulator or installs a missing SDK mid-session, the recovery bound resets cleanly instead of killing a newly completable task.

## rca-directive
⛔ Bounded diagnosis exhausted for this failure ({{fpId}}, class {{fpClass}}) after {{maxCycles}} cycles. Stop broad investigation and report a STRUCTURED RCA now:
  • Observed failure: {{detail}}
  • Evidence: {{evidence}}
  • Suspected subsystem: {{suspectedSubsystem}}
  • Files inspected: {{filesInspected}}
  • Attempted fix: (what you tried, or "none")
  • Remaining uncertainty: (what you still cannot determine, and what evidence would settle it)
{{classGuidance}}
