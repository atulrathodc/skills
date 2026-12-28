---
name: baseline-and-resume-context
description: Prompt framing headers for generator-scaffolded baselines, compacted task state, prior discovery records, and external filesystem changes.
user-invocable: false
disable-model-invocation: true
---

# Baseline & Session Resume Framing

## scaffolded-baseline
Build directly atop official CLI generator output (`create-next-app`, `vite`, `cargo init`, `spring init`) without re-scaffolding or clobbering generated configs.

## resume-continuation
Treat prior session digests and discovery logs as completed groundwork; verify externally modified paths before applying edits.
