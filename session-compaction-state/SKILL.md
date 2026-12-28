---
name: session-compaction-state
description: 17-field JSON task-state compaction rules preserving file changes, decisions, test evidence, and continuation instructions across long runs.
user-invocable: false
disable-model-invocation: true
---

# Session Compaction State Rules

## compaction-rules
Rules:
- Represent the STATE of the task, not merely a summary of the conversation.
- Preserve EXACT file paths, important symbols/classes/functions, tests run + results, errors + fixes attempted, and remaining work.
- Preserve decisions and constraints so the next iteration does not revisit them.
- Do NOT include conversational filler, duplicated tool output, source-code dumps, huge command outputs, or internal reasoning.
- Large command outputs must be condensed to their CONCLUSION (e.g. "Grep found src/agent/loop.ts has the execution loop").
- "continuationInstructions": tell the next iteration what to do FIRST, what must NOT be redone, and what to verify.

## continuation-wrapper
Continue directly from the compacted `# TASK STATE` above. Do not redo completed work or re-read unchanged files unless editing them.
