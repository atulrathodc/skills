---
name: dependency-and-port-conflict-recovery
description: Deterministically resolve missing node_modules / undeclared packages, EADDRINUSE port collisions, and protected host/Mini PID boundaries (`src/execution/dependencyGuard.ts`, `src/execution/portGuard.ts`, `src/execution/selfProcess.ts`).
aliases: [dependency-guard, port-guard, self-process-safety]
triggers: [Cannot find module, ERR_MODULE_NOT_FOUND, EADDRINUSE, port already in use, missingDependencyDirective, portConflictDirective]
allowed-tools: Bash, Read, Edit
---

# Dependency & Port-Conflict Deterministic Recovery

Reading application source files cannot install missing `node_modules` packages, and editing application source code to hardcode a different port is the wrong response to an `EADDRINUSE` environment collision. Mini detects both deterministically and protects its own host PIDs/ports.

## 1. Missing-Dependency Guard (`src/execution/dependencyGuard.ts`)
- Extracts bare non-relative, non-`node:` module specifiers from `Cannot find module`, `Module not found: Can't resolve`, and `ERR_MODULE_NOT_FOUND`.
- Infers the workspace's exact package manager from lockfiles (`pnpm-lock.yaml` -> `pnpm`, `yarn.lock` -> `yarn`, `bun.lockb`/`bun.lock` -> `bun`, default `npm`).
- Checks `node_modules/<pkg>` on disk: if absent, distinguishes **uninstalled manifest dependencies** (`<pm> install`) from **undeclared imports** (`npm install <pkg>` / `<pm> add <pkg>`) and forbids wasteful source-read spirals.

## 2. Port-Conflict Guard & Self-Process Protection (`src/execution/portGuard.ts`, `src/execution/selfProcess.ts`)
- Parses `EADDRINUSE` / `Port <N> is already in use` across Node, Vite, Next.js/Turbopack, Python, Go, and Java servers, extracts any reported stale PID, and probes upward (`port + 1 .. port + 25`) for a live free port while **never suggesting protected infrastructure ports** (such as `:3100` Loki).
- **`selfProcess.ts`**: Protects Mini's own host PID, parent process group (PGID), Electron desktop bridge ports, and root/home directories (`isSelfDestructiveCommand`, `isRootOrHomeWipeCommand`) while deterministically allowing cleanup of stale dev-server PIDs verifiably spawned by the current Mini session (`isMiniOwnedPid`).

## missing-dependency-directive

⛔ MISSING DEPENDENCIES — this is NOT a code error and reading source cannot fix it.
{{reason}}.
Run exactly this, now, with Bash:  {{command}}
{{undeclaredNote}}Then re-run the build/test command. Do NOT read more files first — no amount of reading installs a package.

## port-conflict-directive

⛔ PORT CONFLICT — a server was already bound to this port. Do NOT re-run the same command (it will fail identically) and do NOT edit source to change a hardcoded port the config already covers.
{{portLine}}
{{killHint}}{{freePortGuidance}}A port collision is an ENVIRONMENT condition, not a code defect: it is not evidence of a bug in the app.
