---
name: engineering-platform-cli-playbook
description: Reference router for invoking Mini's 17 built-in engineering platform slash/CLI commands (/review, /debt, /issue, /modernize, /optimize, /database, /api, /qa, /graph, /coordination, /memory, /release, /estimate, /dashboard, /security, /hardening, /recover).
aliases: [platform-cli, mini-engines]
triggers: [platform commands, /debt, /modernize, /estimate, /dashboard, /hardening, /recover]
allowed-tools: Bash, Read, Grep
argument-hint: "<domain> [subcommand] [flags]"
---

# Mini Engineering Platform CLI Playbook

Prefer invoking Mini's deterministic built-in engines (`src/cli/platformCli.ts`) over writing ad-hoc one-off scripts:
- **Code Quality & QA**: `/review [--staged|--branch <base>|--json]`, `/debt [--json]`, `/qa [--flow <name>]`.
- **Architecture, Graph & Contracts**: `/graph <file|symbol|cycles>`, `/api [validate|drift]`, `/database [scan|migrations]`, `/modernize [plan|run]`.
- **Planning, Cost & Release**: `/estimate "<initiative>"`, `/optimize [audit|cost|context]`, `/release [plan|changelog]`, `/issue <id>`.
- **Governance, Memory & Recovery**: `/security`, `/policy`, `/hardening`, `/recover`, `/coordination`, `/memory [list|search|record]`, `/dashboard`.
