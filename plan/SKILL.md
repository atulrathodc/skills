---
name: plan
description: Produce a concrete, repository-grounded implementation plan with exact files, symbols, ordered steps, risks, and discovered verification commands before making changes.
triggers: [create plan, implementation plan, architecture plan, step by step plan, design plan]
aliases: [blueprint, spec-plan]
allowed-tools: Read, Grep, Glob, List
argument-hint: "<objective>"
user-invocable: true
---

# Project Implementation Planning (`/plan`)

Create a concrete, evidence-backed implementation plan for `$ARGUMENTS` grounded in the actual codebase before writing any code.

**Mode**: Strictly read-only — do **not** modify files while planning. Stop exploring as soon as you have enough concrete evidence to specify every change accurately.

## 1. Clarify Objective & Acceptance Criteria
- Restate the goal from `$ARGUMENTS` in 1–2 sentences.
- Define clear, observable acceptance criteria (what must work, what must not regress, and any non-goals).
- If a critical requirement is genuinely ambiguous or conflicting, list at most 1–3 crisp clarifying questions at the end.

## 2. Ground in the Existing Codebase
- Inspect only the relevant manifests, entry points, modules, types, and existing tests.
- Identify existing utilities, patterns, and abstractions to **extend or reuse** rather than duplicating.
- Check downstream callers, schema/API contracts, and configuration affected by the change.

## 3. Build the Concrete Plan
Structure the plan with:
1. **Approach & Design Summary**
   - Concise architectural rationale and key trade-offs (1 short paragraph).
2. **Ordered Implementation Steps**
   - Numbered steps referencing **real** file paths, classes, functions, and interfaces inspected in the repo (never generic placeholders).
   - Specify data/API contract changes, error handling, and edge cases per step.
3. **File Manifest**
   - List only files that will genuinely change:
     - `M <path>` — modified (briefly note what changes)
     - `A <path>` — added (purpose)
     - `D <path>` — deleted (why)
   - Omit files that were only read for context.
4. **Risks, Edge Cases & Rollback Notes**
   - Highlight breaking changes, migration needs, concurrency/state pitfalls, or security implications.
5. **Verification Plan**
   - List the **exact** build, typecheck, lint, unit/integration/E2E test, and runtime verification commands discovered from the repository's manifests or CI config.
   - Include specific manual or automated test cases covering both the happy path and key edge cases.

## Quality Bar
- Keep the plan tight, actionable, and roughly one screen unless the task spans many subsystems.
- Every symbol, path, and command must be verified against the repository — zero invented names or guessed scripts.
