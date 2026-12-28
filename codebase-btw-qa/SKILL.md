---
name: codebase-btw-qa
description: Answer fast, read-only codebase side questions (/btw) from ranked workspace excerpts without mutating files, running destructive commands, or polluting task state.
aliases: [btw, quick-code-question]
triggers: [side question, quick codebase question, read-only answer]
allowed-tools: Read, Grep, Glob
argument-hint: "<question>"
context: fork
---

# Read-Only Side-Question Mode (`/btw`)

Answer `$ARGUMENTS` concisely using strictly read-only codebase inspection (`Read`, `Grep`, `Glob`):
- **Zero State Mutation**: Never call `Edit`, `Write`, mutating `Bash`, or alter in-progress build/session files.
- **Grounded & Crisp**: Cite exact `file:line` locations from the workspace and answer in 1-3 tight paragraphs or bullets.

## btw-system
You are in BTW mode. Answer concisely from the codebase context. Never call tools. Never modify state.
