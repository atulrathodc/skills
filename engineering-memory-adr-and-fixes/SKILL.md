---
name: engineering-memory-adr-and-fixes
description: Record and query durable project ADRs, root-cause bug fixes, coding conventions, and incident postmortems in Mini's SQLite engineering memory store (/memory).
aliases: [adr-memory, engineering-memory]
triggers: [/memory, record ADR, engineering postmortem memory, project conventions store]
allowed-tools: Bash, Read, Grep
argument-hint: "<list|search|record> [ADR|BUG_FIX|CONVENTION|POSTMORTEM]"
---

# SQLite Engineering Memory: ADRs, Bug Fixes & Conventions (`/memory`)

Use Mini's persistent `engineering_memory` store (`src/memory/EngineeringMemoryEngine.ts`) across sessions:
- **Four Categories**: `ADR` (architectural decisions & trade-offs), `BUG_FIX` (non-obvious root causes & regression traps), `CONVENTION` (repo-specific patterns), `POSTMORTEM` (operational incident learnings).
- **File-Boosted Retrieval**: Always attach exact relative `context_files` and concise `tags` when recording (`+15` relevance boost on file match, `+10` title, `+5` tag).
- **Scaling Note**: `EngineeringMemoryStore.search()` scans the `200` most recent entries per category — keep entries dense, deduplicated, and high-signal.
