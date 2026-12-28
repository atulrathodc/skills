---
name: parallel-runall
description: Execute an explicit numbered or lettered list of independent user subtasks concurrently via Mini's FanoutScheduler without planning overhead (/runall).
aliases: [runall-parallel, batch-subtasks]
triggers: [/runall, run independent tasks in parallel]
allowed-tools: task, Read, Glob
argument-hint: "1 <task A> 2 <task B> ..."
---

# Parallel Multi-Task Runner (`/runall`)

Use `/runall` (`src/direct/commands/runall.ts`) when the user supplies an explicit list of independent subtasks that touch **disjoint files**:
- **Accepted Input Formats**: Numbered (`1 <task> 2 <task>`), uppercase lettered (`A <task> B <task>`), or labeled (`Task1: <task> Task2: <task>`).
- **Pre-Flight Check**: Ensure subtasks do not mutate shared files (if two items edit the same file, combine them or use phased `/plan` fan-out instead) and verify worker transport availability before dispatching `FanoutScheduler`.
