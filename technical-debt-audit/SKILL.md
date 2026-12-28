---
name: technical-debt-audit
description: Audit repository health score, SRP file/method size violations, complexity hotspots, and prioritized refactoring ROI (/debt).
aliases: [tech-debt, repo-health-score]
triggers: [/debt, technical debt report, god file refactor, method length hotspot]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[path|--json]"
---

# Technical Debt & Repository Health Audit (`/debt`)

Evaluate maintainability transparently using `TechnicalDebtEngine` (`src/debt/TechnicalDebtEngine.ts`):
- **Penalty Weights**: `CRITICAL * 12`, `HIGH * 5`, `MEDIUM * 2`, `LOW * 0.5` subtracted from baseline `100`.
- **Structural Thresholds**: Flag files `> 500` lines (`MEDIUM`) or `> 1000` lines (`HIGH` SRP split candidate) and functions/methods `> 120` lines (`HIGH`).
- **Remediation Prioritization**: Rank refactors by `businessImpact` (`CRITICAL > HIGH > MEDIUM > LOW`) combined with git change-frequency (`/graph hotspots`) — split actively modified hotspots first and leave stable generated files untouched. Always redact any detected secret literals.
