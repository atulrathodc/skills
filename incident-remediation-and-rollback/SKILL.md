---
name: incident-remediation-and-rollback
description: Plan and execute governed operational remediations (restart, scale, config fix, rollback, IVE-verified code patch) under autonomy tiers and circuit-breaker limits (/recover).
aliases: [auto-remediation, ops-rollback]
triggers: [/recover, RemediationPlanner, autonomy level, post-deploy rollback]
allowed-tools: Read, Bash, Grep
---

# Operational Remediation & Rollback Governance (`/recover`)

## 1. Action Taxonomy & Autonomy Levels (`src/remediation/*`)
- **Actions**: `RESTART`, `SCALE_RESOURCES`, `CONFIG_FIX`, `ROLLBACK`, `CODE_FIX` (requires full `VerificationCoordinator` IVE pass before `PATCH_CODE`), `MANUAL_ESCALATION`.
- **Autonomy Tiers**: `ADVISORY` (propose only), `CONTROLLED` (human approval required for mutating ops), `AUTONOMOUS` (bounded safe execution).

## 2. Hard Circuit Breakers & Destructive Blocks
- **Forbidden Ops**: `dropVolume`, `dropTable`, and `destructiveMigration` are permanently blocked from automated execution.
- **Circuit Breaker**: Caps automated remediation at `MAX_ATTEMPTS = 3` within `15` minutes (`WINDOW_MS`); automatically triggers `RollbackEngine` if post-redeploy health probes fail.
