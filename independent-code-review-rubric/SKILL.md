---
name: independent-code-review-rubric
description: Six-dimension independent code review rubric (correctness, security, performance, architecture, testing, maintainability) with N+1, FD-leak, and transaction checks.
aliases: [ive-review, six-dimension-review]
triggers: [independent review, review rubric, review staged diff, pre-merge audit]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[--staged|--branch <base>]"
---

# Independent 6-Dimension Code Review Rubric (`/review`)

Evaluate diffs with equal per-file attention across all modified modules (`ReviewEngine` / `IndependentCodeReviewer`):
1. **Correctness**: Null/boundary handling, async error propagation, type soundness, requirement completeness.
2. **Security**: Hardcoded secrets, SQL/command/template injection, path traversal, SSRF, missing authz checks.
3. **Performance**: Database/HTTP calls inside loops (`N+1`), unclosed file handles/streams, unbounded memory growth, render-loop allocations.
4. **Architecture**: Layer violations, circular imports, leaked internal types, breaking public/API changes.
5. **Testing**: Presence of targeted regression and negative/edge-case tests (not happy-path mocks alone).
6. **Maintainability**: Minimal focused diff, clear identifiers, zero dead code or swallowed exceptions (`catch {}`).

Emit verdict `APPROVED`, `CHANGES_REQUESTED`, or `REJECTED` with exact `file:line` citations and concrete fix patches.

## Enterprise Reviewer Agent Integration
For the pre-verification 8-dimension Staff/Principal JSON gate (`src/review/reviewerAgent.ts` -> `APPROVED` | `CHANGES_REQUESTED` | `REJECTED`) and `RequirementReviewer` (`REQ-NO-CHANGES`), see `enterprise-reviewer-agent`. For IVE's 6-dimension weighted scoring gate (`src/verification/reviewers/IndependentCodeReviewer.ts`), enforce `BLOCKER`/`CRITICAL` fail-closed vetoes with zero dimension averaging.
