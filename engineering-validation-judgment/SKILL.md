---
name: engineering-validation-judgment
description: Select the right verification strategy by project type (terminal for CLI/backend/libraries, browser for web/UI, layered for full-stack) using the cheapest authoritative proof first.
aliases: [validation-judgment, verify-strategy]
triggers: [validate, validation strategy, verify project, verification approach]
allowed-tools: Bash, Read, Grep, Glob
---

# Engineering Validation Judgment

Match the validation approach to the **project type**, not to habit:

1. **CLI, Backend, Script, Library, or Terminal Projects**
   - Validate in the **terminal** by running the project's real build, typecheck, test, or CLI entry commands.
   - Do not launch browser automation for non-UI projects.
2. **Web, Frontend, UI, or Visual Projects**
   - Run static build/typecheck first, then validate rendered behavior in the **browser** (checking console errors, failed network requests, layout, and interactive flows).
3. **Full-Stack Projects**
   - Validate the terminal/backend layers first (compile, unit/integration tests, API endpoints), then validate the frontend in the browser.

## Core Principles

- **Cheapest Authoritative Proof First**: Run the actual build, test, or entry command before claiming success — never rely on code reading alone.
- **Targeted Before Exhaustive**: Scope tests to the changed modules first, then run broader regression checks when shared contracts change.
- **Deterministic Fallback**: When an external decision layer is unavailable or ambiguous, fall back deterministically to the project's detected stack and manifest commands.
