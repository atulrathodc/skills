---
name: desktop-screenshot-diagnosis
description: Capture desktop/window screenshots, extract OCR error diagnostics across compile, test, network, and runtime failures, and cross-verify file:line references on disk.
aliases: [screen-diagnosis, ocr-error-triage]
triggers: [diagnose screen error, capture desktop error, OCR stack trace]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "[window|full]"
---

# On-Screen OCR Screenshot Error Diagnosis

When triaging errors from captured desktop screenshots (`src/desktop/screenshot.ts`):
1. **Classify Error Signature**:
   - `compile`: `TS\d+`, `error[E\d+]`, `Cannot find module`, `npm ERR!`.
   - `network`: `ECONNREFUSED`, `ETIMEDOUT`, `ENOTFOUND`, HTTP `404`/`500`, `CORS`.
   - `test`: `FAIL`, `AssertionError`, `Expected: ... Received: ...`.
   - `runtime`: `TypeError`, `ReferenceError`, `SyntaxError`, `UnhandledPromiseRejection`.
2. **Mandatory Disk Verification Against OCR Typos**: Vision OCR frequently confuses `l`/`1`/`I`, `0`/`O`, and punctuation in file paths and line numbers — always confirm extracted `file:line` paths via `Glob` / `Grep` / `Read` before editing!
