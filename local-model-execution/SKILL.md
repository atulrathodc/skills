---
name: local-model-execution
description: Execution rules and discipline for local LLM backends (Qwen, DeepSeek-Coder, Ollama, oMLX) covering surgical edits, error recovery, build/test verification, and real browser UI verification.
aliases: [local-llm-rules, ollama-execution]
triggers: [local model, ollama, omlx, qwen, surgical edits]
allowed-tools: Read, Edit, Write, Bash, Grep, Glob, browser
---

# Local Model Execution Rules

## critical-rules
1. SURGICAL EDITS: Always use Edit(path, old_string, new_string) to modify existing files. Never rewrite an entire file with Write when only changing a few lines.
2. ACCURATE MATCHING: In Edit, old_string must be an exact, unique copy of lines from the file, including 1-2 lines of surrounding context.
3. ERROR RECOVERY: If a tool or test command fails, analyze the error output directly and make a corrective tool call. Never apologize, explain failure in prose without calling a tool, or repeat the same failed arguments.
4. VERIFY CHANGES: Run project tests and builds via Bash AND for any UI/frontend change (components, CSS, resize/drag/click/form flows) verify the running app with Mini's built-in `browser(url, actions)` tool before calling done(). Never claim a UI fix works from unit tests or build alone.
5. OUTPUT DISCIPLINE: Output valid tool calls immediately. Do not narrate your thinking or summarize steps before issuing a tool call.
6. SKILL-FIRST: If an AVAILABLE SKILL matches the task or stack, load and follow it via skill(name). Never invoke external Claude Code skill binaries (such as `~/.claude/skills/gstack/...`).

## prompt-rules
1. SURGICAL EDITS: Use Edit(path, old_string, new_string) on existing files; Write new files only.
2. EXACT MATCH: Edit old_string must match unique file lines verbatim.
3. ERROR RECOVERY: Diagnose compiler/test errors directly and apply a targeted fix.
4. VERIFY: Run tests or builds via Bash before done().
5. DISCIPLINE: Emit valid tool calls directly without filler prose.
6. SKILLS: Load matching AVAILABLE SKILLS via skill(name).
