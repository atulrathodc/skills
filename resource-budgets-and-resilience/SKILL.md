---
name: resource-budgets-and-resilience
description: Coordinate Mini's multi-axis execution budgets — turn budget, tool-call backstop, discovery budget, phase token compression thresholds, ResourceGovernor limits, and typed GeniusError resilience (`src/resilience/*`, `src/execution/budgets/*`).
aliases: [resource-governor, phase-budgets, step-budget, genius-error]
triggers: [ResourceGovernor, phaseBudget, stepBudget, runBudget, GeniusError, budget exhausted]
allowed-tools: Read, Grep, Glob, Edit
---

# Resource Budgets & Resilience (`src/resilience/*`, `src/execution/budgets/*`)

Mini separates **five distinct resource axes** so exhausting one resource never produces a false diagnostic claiming another ceiling was hit:

## 1. Five Orthogonal Budget Axes
1. **Turn Budget (`src/execution/stepBudget.ts`)**:
   - Starts at `BASE_MAX_STEPS` (`40`, or `MINI_MAX_STEPS` base) for root autonomous runs and scales dynamically (`+10` per justified grant: multi-component generation, test suite obligation, real verification failure) up to `HARD_MAX_STEPS` (`80`), gated strictly on `hasLandedDeliverable && progressSinceGrant` (pure file-reading never buys extra implementation turns). Caller-explicit `opts.maxSteps` is **pinned**.
2. **Tool-Call Backstop (`ExecutionBudget` / `MINI_MAX_TOOL_CALLS_FACTOR`)**:
   - Set to `maxSteps * MINI_MAX_TOOL_CALLS_FACTOR` (default `2x`, floor `60`) so batching parallel `Read`/`Grep`/`Edit` calls in a single turn is rewarded rather than penalized. Reports `tool_budget_exhausted` (never `hard_ceiling`).
3. **Phase Token Budget (`src/execution/budgets/phaseBudget.ts`)**:
   - Tracks per-phase prompt/completion token spend with progressive watermarks (`WARN_AT`, `COMPRESS_AT`) feeding `PromptGovernor` and `decideCompaction` before hitting hard context-window overflow.
4. **Wall-Clock & Token Run Budget (`src/execution/runBudget.ts`)**:
   - Enforces `MINI_MAX_RUN_MINUTES` and `MINI_MAX_RUN_TOKENS` across main + subagent workers via shared `TokenLedger`, persisting `.mini/loop-resume.json` and `.mini/handoff.md` on `run_budget_exhausted`.
5. **System Resource Governor & Typed Errors (`src/resilience/{budgets,errors}.ts`)**:
   - `ResourceGovernor` enforces `DEFAULT_BUDGETS` over concurrent child processes, memory pressure, payload sizes, and network retries.
   - `GeniusError` provides structured, machine-classified error codes (`retryable`, `category`, `remedy`) so transport blips (`429`/`5xx`/`ECONNRESET`) trigger bounded backoff or resumable checkpoints while configuration/policy errors fail closed immediately.

## budget-warn
⚠ {{phase}} budget {{pct}}% used ({{used}}/{{allocated}} tokens). Be economical: stop re-deriving what you already know and move to the decisive action.

## budget-compress
⚠⚠ {{phase}} budget {{pct}}% used. Compress: summarise what you have, drop exploratory work, act on the strongest evidence you hold.

## budget-transition
⛔ {{phase}} budget exhausted ({{used}}/{{allocated}} tokens). Do NOT repeat the current approach — state what you learned and take a MATERIALLY DIFFERENT next step.
