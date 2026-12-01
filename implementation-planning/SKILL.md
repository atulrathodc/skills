---
name: implementation-planning
description: Produce a concrete, repository-grounded implementation plan with exact symbols, modified/added files, and discovered verification commands before making non-trivial edits.
aliases: [planning, plan-policy]
triggers: [plan, implementation plan, design approach, multi-file change]
allowed-tools: Read, Grep, Glob
---

# Implementation Planning

Before implementing a non-trivial or multi-file change, formulate a concise, evidence-backed plan grounded in the actual repository.

## 1. Investigate Only Until Grounded
- Use existing repository context first.
- If basic facts (language, build system, framework, tests, entry points) are missing, inspect the manifest/structure once.
- For deep investigation across independent subsystems, parallelize read-only exploration.
- Stop exploring once you have enough evidence to plan — never modify files while planning.

## 2. Required Plan Structure

1. **Summary & Ordered Steps (what + where + how)**
   - Reference real class, function, and file names inspected in the repo (never generic labels).
   - Explain how components connect and which existing abstractions are reused.
   - Extend existing services, controllers, utilities, or test fixtures rather than introducing parallel abstractions.
2. **Files**
   - List only files that will genuinely change (`M <path>` for modified, `A <path>` for added).
   - Omit files that were only inspected and omit config/README/lockfiles unless they truly change.
3. **Verification**
   - Name the real build, typecheck, test, or runtime commands discovered from the repository's manifests or CI config — never guess commands the repo does not use.

## 3. Execution & Replanning
- Keep the plan concise (~1 screen) with no padding and no dropped requirements.
- After execution, run the verification commands. If verification fails, replan from the current state rather than restarting from scratch.
