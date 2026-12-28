---
name: agent-handoff
description: Transfer work between planning, execution, review, and recovery agents.
allowed-tools: Read, Grep, Glob
---

# Agent Handoff

A handoff should contain:

- objective
- repository state
- discovered files
- relevant symbols
- decisions
- constraints
- completed work
- remaining work
- known failures
- verification status
- recommended next action

Do not make the receiving agent rediscover information already established.

## resume-directive-intro
Resuming an in-progress run from `.mini/handoff.md`. Preserve all verified work already landed on disk and continue directly from the remaining items.

## resume-rules
1. Do NOT restart broad repository discovery or re-read files whose changes are already summarized unless modifying them.
2. Do NOT revert or overwrite completed work listed in `changedFiles` unless fixing a measured failure.
3. Reconcile any external user edits (`EXTERNAL_CHANGE`) by reading the updated file before editing.
4. Address the highest-priority item in `remainingWork` / `lastFailure`, verify end to end, and call `done()`.

## handoff-markdown-template
Include `# Task Handoff`, `## Objective`, `## Completed Work & Modified Files`, `## External Changes Detected`, `## Last Verification / Error State`, and `## Next Concrete Action`.

## continuation-header
This is a CONTINUATION of an incomplete coding task.
The previous execution exhausted its run budget — the task did NOT fail; it remains resumable.
Task: {{taskLabel}}  |  Previous run: {{runId}}

## continuation-rules
Rules:
  - Do NOT restart repository-wide discovery from scratch.
  - Inspect the existing changes before modifying them.
  - Do NOT undo completed work.
  - Run verification (build/test) after completing the remaining work.
  - When everything is complete and verified, call done() with a summary.
