---
name: project-effort-estimation
description: Produce calibrated 6-phase engineering effort, story-point, risk, deliverable, and ROM cost breakdowns (/estimate) grounded in actual repository complexity.
aliases: [effort-estimate, project-wbs]
triggers: [/estimate, story points, engineering effort estimate, phased roadmap]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "<initiative-description>"
---

# Phased Engineering Effort & Risk Estimation (`/estimate`)

Decompose initiatives across six phases (`Architecture`, `Database`, `Backend`, `Frontend`, `Testing`, `DevOps`):
1. **Ground in Repo Reality First**: Inspect actual workspace file counts, existing test infrastructure, and coupled callers (`/graph`) instead of relying on keyword-only heuristics — omit `Database` or `Frontend` phases when the repository/task genuinely does not touch them.
2. **Risk Multipliers**: Flag `HIGH` risk and add buffer for auth/crypto/payments, concurrent/streaming pipelines, stateful data migrations, and cross-service contract changes.
3. **Transparent Rollup**: Report phase deliverables, complexity (`LOW`/`MEDIUM`/`HIGH`), estimated hours, story points, duration (`totalHours / 40` weeks), and explicit rate assumptions (Mini's `ProjectEstimator` defaults to `120 USD/hr` as a coarse ROM baseline, not a fixed bid).
