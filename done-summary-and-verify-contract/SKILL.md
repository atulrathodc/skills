---
name: done-summary-and-verify-contract
description: Antigravity-grade Markdown completion summary rubric and live HTTP feature-flow verify() contract for Mini's done() tool.
aliases: [done-contract, done-summary-rubric, runtime-verify-contract]
triggers: [done summary, done verify, completion summary, summary rephrase]
allowed-tools: done, server_status
---

# Completion Summary & Live `done(verify)` Contract

## summary-rubric
Structure every substantive `done(summary)` in five concise Markdown parts:
1. **Overview (1-2 sentences)**: State what was built, fixed, or changed and the end-to-end outcome.
2. **What Was Added / Changed**: Group by feature or subsystem (`###` headings or structured bullets) explaining what each change does, how it integrates, and which files/symbols changed.
3. **Changed Files Table**: When 3+ files changed, include a compact `File | What changed | Why` table.
4. **Verification**: Report only build, test, runtime, browser, or device checks actually executed and observed; note any unverified items honestly.
5. **Usage / Notes**: Include brief commands, routes, flags, or caveats when applicable.

## rephrase-nudge
Your done() summary is not at the level expected{{reasonClause}}. Rewrite it as a clear, thorough, WELL-STRUCTURED MARKDOWN summary (Gemini / Antigravity engineering level):
  1. **Overview (1–2 sentences)**: Clearly state what feature, fix, or improvement was delivered and its end-to-end outcome.
  2. **What Was Added / Changed**: Group by feature or area using `###` headings or structured bullets. Explain **what each feature/change does, how it works/integrates, and which files/symbols/endpoints/components** were added or updated.
  3. **Changed Files Table**: When 3+ files or comparable modules changed, include a compact markdown table (`File | What changed | Why`).
  4. **Verification**: Cite the concrete checks that actually ran and their observed results (build, test counts, runtime/browser/device checks). NEVER claim tests, builds, or browser checks passed unless you observed them pass; honestly note any unverified items.
  5. **Usage / Notes** (optional, brief): Mention how to run/use a new command, flag, route, or any remaining caveats if relevant.{{changedHint}}
Do NOT write a vague one-liner, do NOT list every tool call, and do NOT narrate step by step ("First I read..., then I edited..."). Call done() again with the upgraded, evidence-grounded summary.

## verify-feature-flow-schema
Pass `verify` to `done()` whenever a running HTTP/API feature was added or fixed:
- **Multi-step feature flow**: `{ "steps": [{ "method": "POST", "url": "http://localhost:3000/api/items", "body": {"name": "a"}, "expect": 201 }, { "method": "GET", "url": "/api/items", "expect": 200, "contains": ""a"" }] }`
- **Single endpoint probe**: `{ "method": "GET", "url": "http://localhost:3000/health", "expect": 200 }`
If any step fails, `done()` is rejected so you can fix the root cause before completing.
