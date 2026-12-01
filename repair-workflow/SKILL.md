---
name: repair-workflow
description: Execute bug fixes and build/test repairs using a disciplined reproduce-first, surgical root-cause edit, and re-verification workflow without collateral changes.
aliases: [bugfix-workflow, repair]
triggers: [fix, bug, broken, repair, regression, failing test, build error, crash]
allowed-tools: Bash, Read, Edit, Write, Grep, Glob
---

# Repair & Bugfix Workflow

Follow this three-stage discipline for every bug fix, regression, or build/test failure:

## 1. Reproduce First
- Run the failing test, build, typecheck, or reproduction command immediately to observe the real error output before editing any files.
- Read the actual compiler error, failing assertion, or stack trace (`file:line`) — do not guess from reading code alone.

## 2. Surgical Root-Cause Fix
- Isolate the exact root-cause file and symbol from the failure output.
- Do not re-read files already in context or re-search symbols whose location you already know.
- Apply minimal, targeted edits with `Edit` (never rewrite entire existing files unnecessarily).
- Do not modify unrelated components, configuration files, or internal tooling metadata (`.mini/`, `.git/`, `node_modules/`).

## 3. Verify & Guard Against Regressions
- Re-run the exact reproduction command to prove the defect is resolved.
- Run the relevant unit/integration test suite and build check to confirm zero regressions before finishing.
- Never claim a fix is complete based on compilation alone when tests exist.
