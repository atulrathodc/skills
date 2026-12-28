---
name: independent-adversarial-test-analyst
description: Generate adversarial edge-case test scenarios across boundary, null/empty, invalid input, exception, business rule, and concurrency dimensions from diffs and requirements.
aliases: [adversarial-tests, edge-case-analyst]
triggers: [adversarial tests, edge cases, boundary tests, concurrency test cases]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[changed-files]"
---

# Independent Adversarial Test Analyst

Never assume the candidate implementation is correct. Derive falsifiable test scenarios from the original requirement and changed symbols across 6 categories:
1. **`boundary`** — `0`, `1`, `MAX_SAFE_INTEGER`, empty collections, exact buffer/page limits, off-by-one indices.
2. **`null_empty`** — `null`, `undefined`, `""`, whitespace-only strings, missing optional keys.
3. **`invalid_input`** — wrong types, `NaN`/`Infinity`, negative quantities, malformed JSON/UUIDs, control/Unicode characters.
4. **`exception`** — I/O failure, timeout, rejected promise, partial transaction rollback without corrupting state.
5. **`business_rule`** — unauthorized caller, state-machine illegal transition, duplicate/idempotent replay.
6. **`concurrency`** — simultaneous writes, out-of-order responses, stale optimistic lock versions.
