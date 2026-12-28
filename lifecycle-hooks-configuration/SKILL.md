---
name: lifecycle-hooks-configuration
description: Configure PreToolUse, PostToolUse, PreCompact, Stop, and SessionStart shell lifecycle hooks safely in .mini/settings.json.
aliases: [mini-hooks, pretooluse-hooks]
triggers: [PreToolUse, PostToolUse, PreCompact, SessionStart hook, .mini/settings.json hooks]
allowed-tools: Read, Write, Edit
paths: [".mini/settings.json"]
---

# Lifecycle Hooks Configuration (`.mini/settings.json`)

Configure deterministic project automation hooks (`src/hooks/index.ts`):
- **Decision Hooks (JSON stdout parsed)**:
  - `PreToolUse`: Receives tool name + arguments on stdin; return `{"permissionDecision": "deny", "message": "..."}` to block an unwanted tool call.
  - `PostToolUse`: Receives tool output on stdin; may return `{"updatedToolOutput": "..."}` to append linter/formatter feedback.
- **Notification Hooks (JSONL stdin, stdout ignored)**: `SessionStart`, `PreCompact`, `Stop`.
- **Execution Limits & Security Rule**: Hooks execute under `buildSafeShellEnv()` with a hard `5s` timeout (`SIGTERM` -> `SIGKILL` process-group cleanup) and `256 KB` stdout cap. Because missing/unrunnable hook commands fail open, enforce hard security boundaries in `~/.mini/policies/*.yaml`, not in hooks alone.
