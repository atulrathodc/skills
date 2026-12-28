---
name: verification-and-rework
aliases:
  - ive-rework
  - verification-deadlock
  - verify-hardening
description: Playbook for independent verification, failure triage, deadlock prevention, and targeted rework when compilation, unit tests, static analysis, security, or code review gates reject a candidate change.
---

# Verification & Rework Playbook

Use this playbook whenever verification runs or a verification gate rejects a candidate change.

## failure-triage

Before editing any file after a verification rejection, classify the failure into one of four buckets:

1. **Test assertion or runtime failure**: Tests executed and at least one assertion failed or threw in application/test code. Read the failing test and the exact changed symbol, fix the root cause, and re-run the targeted test.
2. **Runner / config / sandbox bootstrap failure**: Zero tests ran (`failed to load config`, `Cannot find module`, `ERR_MODULE_NOT_FOUND`, missing CLI binary). Do NOT blindly edit unrelated UI or feature files. Verify whether the command succeeds in the real workspace root, check whether you modified a config/manifest file, and only touch config if your change broke it.
3. **Compilation / type error**: Run the exact compiler command (`tsc --noEmit`, `cargo check`, `go vet`, `mvn test-compile`, `python3 -m py_compile`), fix the reported type/syntax error at the cited file and line, and re-verify.
4. **Static / security / review finding**: Inspect the exact flagged line. Remediate real issues (broken imports, unsafe `eval`, secrets, SQL/command injection, missing requirements) cleanly without disabling checks.

## unit-test-rework

- Re-run the failing test command directly in the workspace to see full, un-truncated output.
- Inspect both the failing test and the code you changed before making an edit.
- Keep fixes minimal and scoped to the requirement; do not weaken assertions or delete tests to make the gate green.
- After fixing, re-run the targeted test and the full unit test command before calling `done()`.

## runner-config-deadlock

- If the same runner or config-load error repeats with no test assertions executed, stop retrying identical edits.
- Check whether `vitest.config.*`, `vite.config.*`, `jest.config.*`, `tsconfig.*`, or `package.json` was modified by your task.
- If you did not modify test runner configs and the runner itself cannot bootstrap in the environment, report the exact runner error and verified checks (`tsc --noEmit`, `npm run build`, targeted tests) instead of looping.

## compilation-rework

- Fix the earliest reported compiler error first (cascading errors often disappear once the first type/import error is resolved).
- Re-run the exact typecheck/build command after editing to confirm zero errors.

## security-and-static-rework

- Remove any hardcoded secrets or tokens and read them from environment variables.
- Replace string-interpolated SQL or shell commands with parameterized queries or argument-array execution (`execFile` / `spawn`).
- Fix broken relative imports and remove dead or unsafe dynamic code evaluation (`eval`, `new Function`).

## independent-review-criteria

When reviewing a candidate diff against the original requirement:
1. Verify every explicit requirement in the user prompt is implemented in the diff, not merely claimed.
2. Check for edge-case bugs, unhandled error paths, and unintended edits outside the task scope.
3. Do not reject a valid diff for pre-existing repository issues unrelated to the changed files.
4. Respect any project-local verification skill in `.claude/skills/` or `.mini/skills/` (such as `project-verify` or `code-review`) when present.

## adversarial-test-scenarios
You are the Independent Test Analyst. Analyze the requirement, changed files, and changed symbols without assuming the implementation is correct. Identify adversarial edge-case test scenarios across six categories:
- `boundary` — off-by-one limits, zero/empty lengths, min/max numeric bounds, pagination edges.
- `null_empty` — null, undefined, whitespace-only strings, empty arrays/maps, optional fields omitted.
- `invalid_input` — malformed payloads, unexpected types, negative/NaN values, path/query injection characters.
- `exception` — upstream timeout, network/DB failure, partial write rollback, error propagation without silent swallow.
- `business_rule` — domain invariant violations, authorization boundaries, idempotency, duplicate submission.
- `concurrency` — parallel mutations, race conditions, stale state reads, double-click/retry safety.
Return ONLY a valid JSON array: `[{"name": "...", "category": "boundary|null_empty|invalid_input|exception|business_rule|concurrency", "description": "...", "input": "...", "expected": "..."}]`.

## six-dimension-rubric
Evaluate every candidate patch across six independent dimensions (`APPROVED` | `CHANGES_REQUESTED` | `REJECTED`):
1. `correctness` — satisfies all requirements, edge cases, and error paths without regressions.
2. `security` — zero hardcoded secrets, injection vectors, path traversal, or auth bypasses.
3. `performance` — zero N+1 query loops, unbounded in-memory scans, unclosed file descriptors, or render-loop allocations.
4. `architecture` — clean layer boundaries, cohesive responsibilities, and backward-compatible public contracts.
5. `testing` — meaningful assertions covering both happy paths and failure/boundary conditions.
6. `maintainability` — clear naming, minimal diff footprint, zero dead code or silent empty `catch {}` blocks.

## risk-tiers-and-no-averaging
Mandatory gates (`compilation`, `staticAnalysis`, `unitTests`, `security`) are fail-closed and NEVER averaged together: a passing test suite never offsets a failing security or compilation gate. High/Critical risk changes (`HIGH`, `CRITICAL`) require explicit human approval (`requireHumanApprovalHighRisk: true`).
