---
name: context-management
description: Keep agent context focused and prevent unnecessary context growth.
allowed-tools: Read, Grep, Glob
---

# Context Management

- Prefer a small, relevant code and context over a large historical context.
- Keep only task-relevant information in active context.
- Prefer summaries for completed exploration.
- Avoid repeatedly injecting the same file contents.
- Reference previously discovered files instead of rereading them unnecessarily.
- Preserve decisions, constraints, failures, and progress.
- Compact when context becomes unnecessarily large.
- Never discard information required to resume execution.

## scaffolded-baseline
When an official generator scaffolded the baseline workspace, build directly on top of the generated structure rather than re-initializing or overwriting config files.

## resume-continuation
When continuing from compacted task state or a prior session digest, treat `completedWork` and `discoveryAlreadyAttempted` as authoritative baseline context and focus token budget on unresolved requirements.

## filesystem-changed-notice
When files changed externally on disk since the last run, re-read the affected paths before editing so user modifications are never clobbered.
