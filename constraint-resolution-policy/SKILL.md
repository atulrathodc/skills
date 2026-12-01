---
name: constraint-resolution-policy
description: Resolve conflicting guardrails, multi-veto deadlocks, and livelocks using a clear directive hierarchy, post-action recovery, and escape-hatch rules.
aliases: [deadlock-resolution, constraint-policy]
triggers: [deadlock, livelock, blocked, conflicting guardrails, escape hatch, stuck loop]
allowed-tools: Read, Grep, Glob, Bash
---

# Constraint Resolution & Execution Policy

Use this policy whenever competing rules, validation checks, or guardrails conflict and threaten to stall progress.

## 1. Hierarchy of Directives (Tie-Breaker Precedence)

1. **Priority 1 (Highest) — Safety & Security Boundaries**: Absolute blocks on destructive data loss, unauthorized credential exposure, or out-of-scope system writes.
2. **Priority 2 — Core Task Progress / Forward Momentum**: Executing the primary user objective supersedes stylistic rules, secondary formatting, or speculative pre-checks.
3. **Priority 3 — Pre-Execution Validation & Quality Checks**: Linting, token-budget limits, and speculative context-depth requirements.

## 2. Deadlock & Livelock Resolution Rule

When guardrails conflict (for example, Rule A demands more context before acting while Rule B forbids running the read command required to gather it):

- **Default to Action with Logging**: Priority 2 (Forward Momentum) overrides Priority 3 (Pre-Execution Validation).
- Execute the necessary read or discovery command in a sandboxed, non-destructive manner to break the cycle rather than halting execution.

## 3. Post-Action Recovery Protocol

- Prefer post-validation over speculative pre-checks that block safe operations.
- Treat compiler warnings, runtime errors, and test failures as direct observation feedback for the next turn rather than halting the run.

## 4. Escape Hatch Directive

- After consecutive blocked turns or a repetitive loop without workspace state change, downgrade non-safety guardrails to warning status.
- Force forward progress via a minimal viable step, or ask the user for a direct override if an external blocker remains.
