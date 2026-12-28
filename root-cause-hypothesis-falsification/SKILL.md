---
name: root-cause-hypothesis-falsification
description: Formulate, score, and falsify 2-3 competing root-cause hypotheses from compiler, test, static, security, and runtime evidence before patching.
aliases: [hypothesis-engine, falsification-debugging]
triggers: [competing hypotheses, falsify root cause, repair thrashing, repeated test failure]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "<error-summary>"
---

# Root-Cause Hypothesis Falsification Playbook

When a build, test, or runtime failure is non-trivial or survived an initial fix attempt:
1. **Generate 2-3 Competing Hypotheses**: Never anchor on the first guess. State distinct candidate causes with exact `affectedFiles`, `affectedSymbols`, and a falsifiable prediction.
2. **Rank by Evidence Reliability**: Trust compiler/typecheck diagnostics (`0.94`), security/SAST (`0.92`), and deterministic test assertions (`0.90`) over git-blame recency (`0.58`).
3. **Falsify Before Editing**: Run one targeted `Read` or minimal probe that disproves weak hypotheses before mutating source files.
4. **Cross-Attempt Refutation**: If a patch did not eliminate the target error signature, mark that hypothesis refuted, restore clean state if needed, and test the next ranked hypothesis.
