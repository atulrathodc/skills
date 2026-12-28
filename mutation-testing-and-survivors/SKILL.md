---
name: mutation-testing-and-survivors
description: Run Mini's isolated AST mutation testing gate (/mutate), remediate untrustworthy test baselines, and kill surviving mutants with targeted boundary and negative assertions.
aliases: [mutate-survivors, ast-mutation-gate]
triggers: [/mutate, surviving mutants, mutation score, baseline untrustworthy, zero-tests]
allowed-tools: Bash, Read, Edit, Grep, Glob
argument-hint: "[files...] [--test "<cmd>"] [--max N]"
paths: ["**/*.ts", "**/*.tsx"]
---

# AST Mutation Testing & Survivor Triage (`/mutate`)

## 1. Running Mini's Isolated Mutation Pipeline
- Use `/mutate [files...]` (or configure `MINI_MUTEST_ENABLED=1`, `MINI_MUTEST_MIN_SCORE`, `MINI_MUTEST_MAX_MUTATIONS`).
- Mini copies/sandboxes mutations outside your live working tree and runs `verifyUnchanged` after completion so interrupted runs never corrupt source files.

## 2. Default AST Operators (`src/mutesting/operators.ts`)
- `CONDITIONAL_BOUNDARY`: `<` <-> `<=`, `>` <-> `>=` (exposes off-by-one boundary bugs).
- `EQUALITY_NEGATION`: `===` <-> `!==`, `==` <-> `!=` (exposes unverified branch guards).
- `LOGICAL_CONNECTIVE`: `&&` <-> `||` (exposes compound condition short-circuit gaps).
- `RETURN_BOOLEAN`: `return true` <-> `return false` (exposes unasserted boolean return values).

## 3. Baseline Failure Remedies (5 Kinds — Never Treat as 0% Score!)
If `baselineIsTrustworthy` fails, fix the baseline first (`src/mutesting/report.ts`):
- **`red`**: Unmutated baseline tests already fail -> fix failing tests before mutating.
- **`zero-tests`**: Runner exited 0 but executed 0 tests (`ranZeroTests`) -> pass explicit `--test "<cmd>"` targeting real covering tests.
- **`timeout`**: Baseline exceeded timeout -> scope to covering unit tests (`resolveCoveringTests`) instead of full E2E suites.
- **`sandbox-unfaithful`**: Sandbox lacks native symlinks/env -> check `node_modules` resolution or temp path assumptions.
- **`infrastructure`**: Missing runner binary or compile crash -> fix toolchain config first.

## 4. Killing Surviving Mutants
For each `SURVIVED` mutant (`file:line`, operator, original vs mutated token), read the exact branch and add a focused unit test asserting the exact boundary value or negative branch outcome.
