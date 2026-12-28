---
name: incident-response
description: Respond to production incidents methodically instead of guessing.
allowed-tools: Read, Grep, Glob, Bash
---

# Incident Response

- Confirm the symptom and scope before changing anything.
- Check recent deploys and config changes first — most incidents are changes.
- Read logs and metrics from the time of the incident, not just the current state.
- State a hypothesis before acting; test it, then act.
- Prefer the smallest change that restores service; then find the root cause.
- Track what was tried so you do not repeat failed actions.
- After recovery, capture the root cause and a follow-up to prevent recurrence.
- Do not call it fixed because the symptom stopped — find why it stopped.

## Mini RootCauseAnalyzer Correlation Tree (/incidents & /monitor)
Correlate metrics (`CPU/Memory >= 90%`, HTTP `5xx`), container logs, and recent deployments in priority order (`src/incident/RootCauseAnalyzer.ts`):
1. **OOM Killer (`heap out of memory | Killed | OOMKilled | OutOfMemory`)** -> `SCALE_RESOURCES` + heap/leak audit.
2. **Database Pool / Refused (`5432` / `3306` / `ECONNREFUSED`)** -> `RESTART` / verify upstream DB health & pool limits.
3. **Port Collision (`EADDRINUSE`)** -> `CONFIG_FIX` (align `PORT` binding and kill stale listener).
4. **Post-Deploy Availability Spike (`5xx` immediately following deploy)** -> `ROLLBACK` to last known healthy revision.
5. **Crash Loop (`CRASH` stage)** -> `RESTART` after inspecting startup stack trace and missing env vars.
6. **Sustained Resource Saturation (`CPU/Mem >= 90%`)** -> `RESTART` / horizontal scale; otherwise escalate via `MANUAL_ESCALATION`.
