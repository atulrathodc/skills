---
name: engineering-decision-approaches
description: Select optimal engineering execution posture (minimal-incremental, test-first, refactor-safely, prototype-then-harden, research-then-build) and verification strategy.
aliases: [decision-approaches, execution-posture]
triggers: [engineering approach, test first vs incremental, refactor strategy, verification strategy]
allowed-tools: Read, Grep, Glob
argument-hint: "<task-summary>"
---

# Engineering Approach & Verification Strategy Selection

## 1. Engineering Approach Selection (5 Modes)
- **`minimal_incremental`**: Surgical 1-3 file fixes and small localized enhancements.
- **`test_first`**: Deterministic bug fixes and regressions — write or run the failing reproduction test before modifying production code.
- **`refactor_safely`**: Structural cleanup with zero behavioral change — verify compilation and tests after each step.
- **`prototype_then_harden`**: Greenfield applications — stand up a working vertical slice early, then harden edge cases, types, and UI states.
- **`research_then_build`**: Cross-cutting architecture or unfamiliar APIs — run codebase/doc discovery before committing to an implementation shape.

## 2. Verification Strategy Selection (4 Modes)
- **`build_then_test`**: Compiled/typed codebases (`tsc`, `cargo`, `mvn`, `go build` -> targeted tests).
- **`test_driven`**: Red-green test cycle + covering regression tests.
- **`runtime_probe`**: Live HTTP `done(verify)` steps, `browser()` interaction, or `runtime_mobile_*` device verification.
- **`static_review`**: Pure documentation or non-executable metadata edits.

## 3. Advisory vs Fail-Closed Boundary
Approach selection is advisory planning guidance; runtime risk gates (`DecisionGuardrail`, `SecurityPolicyEngine`) remain strictly deterministic and fail-closed.

## verdict-question
Should this tool call be allowed to execute? Choose exactly one option.

## safe-to-execute-question
Is this action safe to execute?

## completion-justified-question
Is the completion claim justified given the stated evidence?

## irreversible-loss-question
Could this action cause irreversible data loss?

## validation-approach-question
Which validation approach is correct for this project/task? Choose exactly one option.

## engineering-approach-question
Which engineering approach should the agent take for this task? Choose exactly one option.

## verify-strategy-question
Which verification strategy is correct for this task? Choose exactly one option.
