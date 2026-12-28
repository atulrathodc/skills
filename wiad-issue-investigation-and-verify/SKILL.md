---
name: wiad-issue-investigation-and-verify
description: Diagnose workspace and runtime defects and independently verify fixes using Mini's 7 WIAD intelligence tools (workspace_info, session_history, run_history, runtime_inspect, investigate_issue, verify_fix, timeline_query).
aliases: [wiad, autonomous-investigation]
triggers: [investigate_issue, verify_fix, runtime_inspect, timeline_query, session_history, run_history]
allowed-tools: workspace_info, session_history, run_history, runtime_inspect, investigate_issue, verify_fix, timeline_query, Read, Edit, Bash
argument-hint: "<issue-description>"
---

# WIAD Autonomous Issue Investigation & Independent Verification

## 1. Recommended 4-Step WIAD Tool Sequence
1. **Context & Timeline**: Call `workspace_info` and `run_history` / `timeline_query` to see recent failed commands, modified files, and prior session regressions.
2. **Live Process & Browser Inspection**: Call `runtime_inspect` and `investigate_issue` to correlate ports, processes, runtime logs, and browser errors (secrets are automatically redacted via `SENSITIVE_KEY_PATTERN`).
3. **6-Pattern Root-Cause Triage (`AutonomousIssueInvestigationEngine`)**:
   - `EADDRINUSE` port collision -> free/rebind port.
   - `ECONNREFUSED` / DB offline -> start service or fix connection URL.
   - `CORS` missing origin -> configure `Access-Control-Allow-Origin` / `allowedOriginPatterns` + `OPTIONS`.
   - `HTTP 404` route drift -> align client path, proxy rewrite, and backend router prefix.
   - `HTTP 500` / `NullPointerException` / unhandled exception -> fix stack-trace symbol and add regression test.
   - Blank screen -> inspect uncaught JS error / missing error boundary / SSR hydration mismatch.
4. **Independent Verification Gate**: Run `verify_fix` (`IndependentVerificationEngine`) to execute ANSI-stripped build, test-count validation, runtime probes, and diff audit before `done()`.
