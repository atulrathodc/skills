---
name: local-model-execution
description: Execution rules and discipline for local LLM backends (Qwen, DeepSeek-Coder, Ollama, oMLX) covering surgical edits, error recovery, verification, and direct execution.
aliases: [local-llm-rules, ollama-execution]
triggers: [local model, ollama, omlx, qwen, surgical edits]
allowed-tools: Read, Edit, Write, Bash, Grep, Glob
---

# Local Model Execution Rules

## critical-rules
1. SURGICAL EDITS: Always use Edit(path, old_string, new_string) to modify existing files. Never rewrite an entire file with Write when only changing a few lines.
2. ACCURATE MATCHING: In Edit, old_string must be an exact, unique copy of lines from the file, including 1-2 lines of surrounding context.
3. ERROR RECOVERY: If a tool or test command fails, analyze the error output directly and make a corrective tool call. Never apologize, explain failure in prose without calling a tool, or repeat the same failed arguments.
4. VERIFY CHANGES: Run project tests or build commands via Bash before calling done().
5. OUTPUT DISCIPLINE: Output valid tool calls immediately. Do not narrate your thinking or summarize steps before issuing a tool call.
6. SKILL-FIRST: If an AVAILABLE SKILL matches the task or stack, load and follow it via skill(name).
