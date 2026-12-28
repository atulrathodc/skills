---
name: task-decomposition
description: Break complex coding tasks into independently executable work units.
allowed-tools: Read, Grep, Glob
---

# Task Decomposition

Break the task into:

1. Understanding
2. Constraints
3. Dependencies
4. Implementation units
5. Tests
6. Verification

Each work unit should have:

- clear objective
- relevant files
- dependencies
- expected result
- verification method

Prefer small independently verifiable units.

Avoid creating artificial subtasks when the change is naturally atomic.

## Mini 5-Phase Milestone & Complexity Tiers
Structure multi-domain builds across Mini's five canonical milestones (`src/execution/complexTaskEngine.ts`):
1. **Discovery & Architecture Grounding** — inspect manifests, existing conventions, and contracts.
2. **Domain Core & Data Contracts** — define schemas, types, migrations, and pure domain logic.
3. **Service Logic & Processing Engine** — implement business services, API endpoints, and error handling.
4. **Surface & Client Integration** — wire UI components, CLI commands, or API consumers.
5. **Verification & Quality Hardening** — run build, unit/integration tests, and live browser/runtime flows.

Scale execution budgets by complexity tier: `low` (`1.0x`, concurrency `4`), `medium` (`1.4x`, concurrency `6`), `high` (`1.8x`, concurrency `10`), `extreme` (`2.5x`, concurrency `16`).
