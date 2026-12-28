---
name: mini-env-and-doctor-diagnostics
description: Diagnose Mini toolchain health (/doctor), 10-role LLM provider settings, Decision Guardrail probes (/decision), and deprecated DEAD_SETTINGS without leaking secrets.
aliases: [mini-doctor, env-diagnostics]
triggers: [/doctor, /decision test, mini setup, env settings broken, dead settings]
allowed-tools: Bash, Read, Grep
argument-hint: "[llm|decision|env|all]"
---

# Mini Runtime, `.env` & Doctor Diagnostics (`/doctor`)

## 1. Toolchain & Engine Health Checks
Verify Node.js runtime, `git --version`, native Rust `mini-engine` N-API availability (`rustBridge.isAvailable()`), active role endpoints, `MINI_POLICY`, and `MINI_GUARDRAIL`.

## 2. Decision Guardrail Safe Probe (`/decision status|test`)
Probe Jev Decision Guardrail connectivity with a benign `read_file` check — **never echo or log `DECISION_API_KEY` or `*_API_KEY` values**.

## 3. Deprecated `DEAD_SETTINGS` Blocklist (`src/config/envSettings.ts`)
Do NOT set removed legacy variables (`MINI_MAX_ITERATIONS`, `MINI_MAX_DURATION_MS`, `MINI_MAX_TOKENS`, `MINI_COMPACT_AFTER_CHARS`, `MINI_COMPACT_INPUT_CHARS`); use active token-based budgets (`MINI_COMPACT_AFTER_TOKENS`) and `KNOWN_SETTINGS` across `llm`, `decision`, `fanout`, `explore`, `budgets`, `runtime`, and `storage`.
