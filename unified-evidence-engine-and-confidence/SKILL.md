---
name: unified-evidence-engine-and-confidence
description: Ground verification, debugging, and completion claims in Mini's 12-provider Unified Evidence Engine with Bayesian corroboration/contradiction scoring and semantic deduplication (`src/evidence/*`).
aliases: [evidence-engine, bayesian-confidence, evidence-providers]
triggers: [evidence engine, confidence score, corroboration, contradiction, evidence provider]
allowed-tools: Read, Grep, Glob
---

# Unified Evidence Engine & Confidence Scoring (`src/evidence/*`)

Mini treats agent claims as hypotheses until backed by typed, timestamped evidence items collected across 12 specialized providers (`src/evidence/{engine,schema,types,confidence,dedup,debugMode,exporter,wiring}.ts` + `src/evidence/providers/*`).

## 1. The 12 Evidence Providers (`src/evidence/providers/*`)
1. `agent.ts` — Agent tool-call intent, self-critique, and explicit summary claims.
2. `compiler.ts` — Typecheck, `tsc`, `javac`, `cargo check`, and build diagnostics (`COMPILE` / `BUILD`).
3. `execution.ts` — Command exit codes, stdout/stderr signatures, and process lifecycle facts.
4. `git.ts` — Working-tree diff hashes, modified paths against `HEAD`, and phantom-edit checks (`gitChangeEvidence`).
5. `patch.ts` — Transactional `Write`/`Edit` pre/post content hashes and line-delta verification.
6. `planning.ts` — Approved plan requirements, `LargePlan` sub-goal dependencies, and deliverable mappings.
7. `recovery.ts` — Loop-guard diagnoses, strategy blocks, and recovery-ladder transitions.
8. `repository.ts` — Indexed codebase structure, manifest detection, and workspace state (`EMPTY` vs populated).
9. `runtime.ts` — Live HTTP probes, dev-server PID/port freshness (`STALE_RUNTIME`), mobile `adb`/`simctl` launches, and browser DOM/screenshot captures.
10. `symbol.ts` — Tree-sitter / AST symbol definitions and 1-hop blast-radius reference checks (`IMPLEMENTATION` nature — proves code exists, never substitutes for runtime verification).
11. `test.ts` — Unit, integration, regression, and mutation-testing verdicts plus covering-test relevance.
12. `verification.ts` — Independent Verification Engine (IVE) gate results, UI Verification Specialist verdicts, and WebGL verifier checks.

## 2. Confidence Algebra, Semantic Dedup & Monotonicity
- **Implementation vs. Verification Separation**: `symbol`, `patch`, `git`, and `repository` evidence can elevate a requirement to `IMPLEMENTED`, never `VERIFIED`; only post-edit runtime/test/build execution elevates to `VERIFIED`.
- **Corroboration & Contradiction (`confidence.ts`)**: Independent passing providers corroborate confidence sub-additively, while a newer failing observation or stale-edit timestamp invalidates prior passing evidence on the same target.
- **Semantic Deduplication (`dedup.ts`)**: Collapses repeated identical command/read outputs into a single canonical evidence record with occurrence counts, preventing re-running `echo ok` or duplicate builds from inflating confidence.
- **Debug Mode & Export (`debugMode.ts`, `exporter.ts`)**: Serializes the full evidence graph for post-mortem audit when `MINI_EVIDENCE_DEBUG=1`.
