---
name: shell-and-process-safety
description: Execute shell commands and manage background processes safely — non-interactive flags, avoiding hanging pagers/prompts, port-conflict resolution, PID cleanup for dev servers, bounded output/timeouts, and destructive-command guards.
allowed-tools: Bash, Read, Grep, Glob
aliases: [shell-safety, process-safety]
---

# Shell and Process Safety

A coding agent's fastest way to stall a session is launching an interactive prompt, a pager (`less`), or an unclosed dev server that hangs stdout forever or orphans processes on occupied ports.

1. **Always pass non-interactive flags so commands never hang waiting for stdin** — set `CI=true`, `GIT_PAGER=cat`, `PAGER=cat`, `DEBIAN_FRONTEND=noninteractive`, and pass `--yes` / `-y` / `--non-interactive` / `--no-input` (`npx --yes`, `npm create ... -- --yes`, `brew`, `apt-get -y`, `pytest -q`). Never run interactive editors (`vim`, `nano`), bare `git rebase -i`, or bare `less`/`top`.
2. **Manage background dev servers explicitly with PID tracking and log redirection** — when starting a server for verification, redirect stdout/stderr to a temp log file (`npm run dev >/tmp/app.log 2>&1 & echo $! >/tmp/app.pid`), poll its health URL with a bounded timeout (e.g., 30s) while checking `kill -0 $PID`, and ALWAYS terminate it cleanly (`kill $(cat /tmp/app.pid)`) when verification completes.
3. **Detect and resolve port conflicts cleanly before starting servers** — check `lsof -i :<port> -sTCP:LISTEN` before assuming a port is free. Never blindly `killall node` or `pkill -9 python` (which can kill the user's unrelated apps or tools); kill only the specific PID you spawned or pick a free port via `$PORT`.
4. **Bound command runtime and output volume** — wrap potentially hanging commands with explicit timeouts (`timeout` / `--max-time` on `curl`), limit noisy outputs (`git log -n 20`, `head -n 100`, `tail -n 80`), and use `--no-color` / quiet flags so huge logs don't flood context.
5. **Guard against destructive shell commands unconditionally** — never run `rm -rf /`, `rm -rf ~`, `rm -rf *` outside a verified scratch path, `git reset --hard`, `git clean -fdx`, `git push --force`, `DROP DATABASE`, or `chmod -R 777` without explicit user confirmation. Quote every variable expansion (`"$path"`) so spaces or empty variables never turn `rm -rf "$DIR/"*` into `rm -rf /*`.
6. **Check exit codes and fail fast in chained scripts** — use `set -euo pipefail` in multi-line scripts and `&&` (not `;`) between dependent steps so a failed build doesn't silently proceed into deploy or test steps.
7. **Inspect logs immediately when a background process exits early** — if a health poll fails or a process dies, read `/tmp/app.log` immediately to get the real root cause instead of retrying the same start command.

## Related skills

- `startup-failure-recovery` — diagnosing services that crash on boot.
- `runtime-verification` — verifying running servers and cleaning up afterward.
- `agent-loop-recovery` — breaking out of stalled commands or retry loops.
- `cli-app` — building CLIs that behave cleanly in non-TTY / CI environments.
- `git-recovery` — recovering safely from git mistakes without destructive resets.

## blocked-read-only
⛔ Mutating tool blocked: this agent/mode is READ-ONLY. Use `Read`, `Grep`, `Glob`, `List`, or `delegate()` (if coordinator) — never modify files via `Bash`.

## blocked-streak-2
⛔ Repeated blocked-path access (`{{path}}`). That path is protected or outside your allowed workspace/delegated scope. Work strictly inside your permitted project files.

## rejected-empty-command
⚠ Empty `Bash` command rejected (often caused by truncated tool JSON). Re-issue a concise, valid `Bash(command)` or use `Read`/`Grep`/`Edit` directly.

## rejected-destructive
⛔ Destructive shell command blocked by Mini safety guard (`rm -rf`, `git reset --hard`, `git clean -fd`, force-push, or unmanaged background `nohup`). Use safe, reversible workspace operations.

## scratch-script-rule
Never drop temporary scratch scripts (`_temp-*.mjs`, `_tmp-*.py`) in the repository root. Place any transient probe under `_temp/<name>.mjs` and clean it up before `done()`.

## blocked-read-only-subagent
BLOCKED: You are a read-only RESEARCH subagent — tool '{{toolName}}' is not permitted. Use Read, Grep, Glob, or List, and deliver your findings concisely via done().

## blocked-plan-mode
BLOCKED: Plan mode is read-only — tool '{{toolName}}' is not permitted. Use read/search/list tools or plan().

## blocked-readonly-streak
BLOCKED: {{reason}}

⚠ You are a read-only agent and have been blocked {{streak}} times. Use ONLY read-only tools (Read, Grep, Glob, List) on allowed project source files, or call done() with your findings.

## blocked-write-streak-3
BLOCKED: {{reason}}

⛔ You have been blocked {{streak}} times. STOP trying to read or run commands. Your ONLY available action is:
- Edit (to modify an existing file)
- Write (to create a new file)
Call Edit or Write NOW. Do NOT call any other tool.

## blocked-write-streak-2
BLOCKED: {{reason}}

⚠ You've been blocked twice. The ONLY tools you should use now are Edit and Write. Pick a file and edit it immediately.

## rejected-empty-bash
You called Bash {{count}} times with an EMPTY or missing `command` argument.
Do NOT call Bash with empty arguments again.
Either:
- pass a non-empty shell string in `command` (e.g. `{ "command": "curl -s http://localhost:3000" }`),
- use the `browser` tool if you want to inspect the running frontend, or
- call `done()` with a concise summary if the app is already running and verified.
