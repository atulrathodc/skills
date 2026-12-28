---
name: tier-escalation-and-recovery-handoff
description: Classify subagent failures (capability vs infrastructure vs implementation) and structure L1->L2->L3 model escalation and recovery handoff packages.
aliases: [tier-escalation, failure-handoff]
triggers: [L1 L2 L3 escalation, capability failure, oscillating failure, subagent handoff]
allowed-tools: Read, Grep, Bash
---

# Model Tier Escalation & Failure Recovery Handoff

## 1. Failure Classification Precedence (Mandatory Order)
Always classify failures in strict order (`src/fanout/execution/tierRouter.ts`):
1. **`CAPABILITY` (Check First)**: Missing binary, missing credential/permission, unsupported OS hardware, blocked port/sandbox. **Action**: Stop retrying immediately — escalating model tiers cannot install missing system capabilities.
2. **`INFRASTRUCTURE`**: Transient HTTP 429/502/503, connection reset, endpoint timeout. **Action**: Retry with exponential backoff + jitter or failover transport; mark unavailable endpoints on cooldown.
3. **`IMPLEMENTATION`**: Compile error, test assertion failure, bad edit, stagnation. **Action**: Escalate along `L1 -> L2 -> L3` with a structured handoff package.

## 2. Escalation Handoff Package Rules
Include: original objective, exact current working-tree state (`"already applied on disk — do NOT re-apply"`), prior attempt commands + exact errors, and detected failure pattern (`same_error_loop`, `oscillating`, or `progressive`).
