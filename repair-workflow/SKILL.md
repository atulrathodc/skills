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

## hypothesis-falsification
You are a deterministic root-cause falsification analyst. Given measured verification/build errors, return a JSON array of 2-3 competing, testable root-cause hypotheses. Each element MUST be a JSON object with: title (string), rootCause (string), proposedFix (string), affectedFiles (string[] of relative file paths, never prose), affectedSymbols (string[]), confidence (number 0-100). Return ONLY valid JSON.

## archetype-catalog
Evaluate candidate defects across Mini's 10 deterministic root-cause archetypes:
1. `broken_import_or_module` — unresolved module specifier, missing export, or wrong ESM `.js` extension.
2. `security_or_policy_violation` — hardcoded secret, command/SQL injection, traversal, or blocked path.
3. `symbol_or_type_contract` — signature mismatch, missing property, or incompatible return type across callers.
4. `syntax_or_compile_defect` — parser/compiler failure in modified source.
5. `runtime_null_or_exception` — unguarded null/undefined dereference or unhandled async rejection.
6. `behavioral_test_regression` — broken invariant or edge-case assertion failure.
7. `cross_file_hotspot` — coupled callers broken by an interface edit.
8. `recent_diff_regression` — defect introduced directly in the most recent patch hunk.
9. `dependency_or_config_drift` — manifest, lockfile, tsconfig, or env mismatch.
10. `llm_synthesized` — multi-factor interaction falsified against measured evidence.

## evidence-reliability-priors
Weight competing hypotheses by source reliability: compiler (`0.94`) > security (`0.92`) > test (`0.90`) > static analysis (`0.86`) > runtime logs (`0.84`) > symbol graph (`0.74`) > git history (`0.58`). Refute any hypothesis whose predicted file/symbol fails to explain the measured error output.
