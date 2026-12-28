---
name: self-critique-rubric
description: Pre-completion 8-dimension self-critique gate (correctness, completeness, simplicity, safety, architecture, testing, recovery, confidence) with small vs large task thresholds.
aliases: [self-critique, pre-done-audit]
triggers: [self critique, pre-completion check, replan vs approve]
allowed-tools: Read, Grep, Bash
---

# Eight-Dimension Self-Critique Rubric

Before finalizing complex plans or multi-file patches (`src/execution/selfCritique.ts`), score eight dimensions:
1. **`correctness`** (blocking: `>= 75` standard, `>= 85` large tasks)
2. **`completeness`** (every user requirement and named component satisfied)
3. **`simplicity`** (minimal diff without speculative abstractions)
4. **`safety`** (blocking on large tasks `>= 80`: zero destructive side effects or secret leaks)
5. **`architecture`** (blocking on large tasks `>= 70`: clean module boundaries)
6. **`testing`** (real assertions executed after the final edit)
7. **`recovery`** (clean error handling & rollback safety)
8. **`confidence`** (grounded in observed runtime/test output, never assumed)

If any blocking dimension falls below threshold, `REPLAN` or fix the gap before calling `done()`.
