---
name: goal-controller-and-stateful-workflows
description: Orchestrate multi-checkpoint goals (`/goal`), stateful WorkflowEngine pipelines, greenfield official-CLI BootstrapWorkflow scaffolding, and dynamic SkillComposer prompt assembly (`src/workflow/*`, `src/skills/composer.ts`).
aliases: [goal-controller, workflow-engine, bootstrap-workflow, skill-composer]
triggers: [GoalController, /goal, WorkflowEngine, BootstrapWorkflow, composePrompt]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Goal Controller, Stateful Workflows & Skill Composer

Mini supports structured, checkpointed multi-stage workflows alongside its continuous ReAct direct loop (`src/workflow/{goalController,workflowEngine,bootstrapWorkflow}.ts`, `src/skills/composer.ts`).

## 1. Goal Controller (`/goal` — `src/workflow/goalController.ts`)
- Tracks hierarchical user goals, sub-objectives, acceptance criteria, and completion percentages across multi-turn TUI/web sessions.
- Binds active goal constraints to the pinned task contract (`createPinnedTask`) so mid-run steering or `/compact` never drops sub-objectives.

## 2. Stateful Workflow Engine (`src/workflow/workflowEngine.ts`)
- Executes DAG / stage-ordered engineering workflows (`discover -> plan -> scaffold/implement -> review -> verify`) with durable per-stage checkpoints, rollback hooks, and deterministic gate predicates between transitions.

## 3. Canonical Greenfield Bootstrap Workflow (`src/workflow/bootstrapWorkflow.ts`)
- Triggered automatically in `agentLoop.ts` when `intent.writeFromScratch && isScaffoldTask(task)` on an empty workspace.
- Runs official framework CLI generators non-interactively (Next.js, Vite React/Vue/Svelte, NestJS, Express, FastAPI, Django, Flask, Spring Boot, `cargo init`, `go mod init`) and verifies initial compilation before the LLM makes its first feature edit — eliminating 25-file config hallucination spirals.

## 4. Dynamic Skill Composer (`src/skills/composer.ts`)
- `composePrompt` merges task-matched `RelevantSkill` bodies, project-local `.mini/skills` / `.claude/skills` overrides, and progressive-disclosure `AVAILABLE SKILLS` catalogs within strict character/word budgets (`< 450` words for local single-GPU system prompts, `maxCount: 20` advertised slots for cloud/frontier runs).
