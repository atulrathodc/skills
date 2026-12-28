---
name: declarative-markdown-workflows
description: Author and execute multi-step sequential and [parallel] Markdown automation workflows under .mini/workflows/*.md or .claude/workflows/*.md (/workflows, /workflow).
aliases: [markdown-workflows, mini-workflows]
triggers: [/workflow, /workflows, .mini/workflows, parallel workflow steps]
allowed-tools: Read, Write, Edit, Glob
argument-hint: "<workflow-name>"
paths: [".mini/workflows/**/*.md", ".claude/workflows/**/*.md"]
---

# Declarative Markdown Workflows (`/workflow`)

## 1. File Format (`.mini/workflows/<name>.md`)
```markdown
---
name: release-check
description: Run parallel audits then synthesize release readiness.
---

## Step 1: Audit types and tests [parallel]
Run typecheck and unit test suite and summarize any failures.

## Step 2: Audit security and API drift [parallel]
Check for secrets, vulnerable dependencies, and OpenAPI drift.

## Step 3: Final synthesis
Combine findings from Steps 1-2 into a release verdict.
```

## 2. Parallel Batch Isolation Rule (`src/workflow/claudeWorkflow.ts`)
Contiguous steps tagged `[parallel]` run concurrently via `Promise.all` inside the **same workspace** without git-worktree isolation — ensure `[parallel]` steps are strictly read-only or write to completely disjoint file paths!
