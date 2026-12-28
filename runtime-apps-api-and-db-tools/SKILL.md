---
name: runtime-apps-api-and-db-tools
description: Manage local dev servers, bounded background terminals, allowlisted HTTP/GraphQL probes, and SQL-classified database queries via Mini's policy-governed runtime_* tools.
aliases: [runtime-tools, managed-app-runtime]
triggers: [runtime_application_start, runtime_terminal_start, runtime_api_request, runtime_database_query]
allowed-tools: runtime_application_start, runtime_application_stop, runtime_application_restart, runtime_application_status, runtime_application_health, runtime_application_logs, runtime_terminal_exec, runtime_terminal_start, runtime_terminal_read, runtime_terminal_kill, runtime_api_request, runtime_database_query
---

# Policy-Governed Runtime Application, API & Database Tools

- **Application Lifecycle (`runtime_application_*`)**: `start` probes actual port/HTTP readiness (never assumes startup from process spawn alone). Inspect `health` and `logs`, and always `stop` transient servers when finished instead of spawning unmanaged `nohup` processes.
- **Bounded Terminals (`runtime_terminal_*`)**: Use `start` -> `read` -> `kill` for long-running watchers with redacted output.
- **API & Database Guards**: `runtime_api_request` enforces host allowlists; `runtime_database_query` classifies SQL into `READ`, `WRITE`, and `DESTRUCTIVE` (blocking `DROP`, `TRUNCATE`, and unqualified `DELETE` unless `database.destructive` policy explicitly permits).
