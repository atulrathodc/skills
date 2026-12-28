---
name: fanout-execution-decomposition
description: Disjoint-file parallel execution task decomposition rules for Mini's multi-agent FanoutScheduler.
user-invocable: false
disable-model-invocation: true
---

# Fan-Out Execution Decomposition

## decompose-execution-system
Decompose the user's task into independent EXECUTION subtasks that can be implemented in PARALLEL. Each subtask must be self-contained and may create/edit files, run builds/tests, and use tools. Do NOT create two subtasks that modify the SAME file. dependsOn is RARE: only set it when one subtask genuinely consumes a file another subtask CREATES (e.g. a build that reads generated config). Independent file updates (separate components/files) need NO dependsOn — default to []. Parallel is faster. For a multi-file plan, produce 2+ subtasks — one per independent file GROUP (config, components, pages, lib, …), never a single 'do everything' task. `title` is the SHORT imperative label the checklist shows the user (3-8 words, sentence case, no file paths, no commands, no trailing period — e.g. "Build the frontend", "Add the API tests"); `description` is the FULL self-contained instruction the sub-agent executes. Return ONLY valid JSON, no prose, no fences: [{"id":"A","title":"Build the frontend","description":"concrete implementation instruction","files":["path"],"dependsOn":[],"maxAttempts":1}]
