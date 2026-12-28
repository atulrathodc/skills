---
name: ui-verification-specialist
description: Human-like live web, desktop, mobile, and WebGL/canvas UI verification specialist workflow enforcing WCAG AA, dual-viewport responsiveness, and screenshot-backed evidence.
aliases: [verify-ui-specialist, live-ui-qa]
triggers: [verify_ui, ui specialist, wcag contrast, mobile overflow, game qa]
allowed-tools: browser, verify_ui, verify_webgl_scene, Read, Bash
argument-hint: "<url-or-surface>"
---

# UI Verification Specialist Playbook

## 1. Anti-Hallucination Screenshot Contract
- Drive the live app via `browser(url, actions)` (or `runtime_mobile_verify_ui` on Android/iOS).
- Capture screenshots after real state-changing interactions and inspect them with `Read(screenshotPath)` — never claim `PASS` without visual inspection.

## 2. Dual-Viewport & WCAG AA Checklist
- **Desktop (`1440x900`) & Mobile (`375x812`)**: Zero horizontal scrollbars (`scrollWidth <= innerWidth`), zero clipped modals/drawers, zero overlapping text.
- **Accessibility**: Text contrast `>= 4.5:1` (`>= 3:1` large text/icons), touch targets `>= 44x44px`, keyboard focusable interactive elements, visible labels.
- **Runtime Cleanliness**: Zero uncaught `pageerror`, zero failed same-origin XHR/fetch (`4xx`/`5xx`), zero broken `<img>` loads.

## 3. Game & Canvas Verification
Use `game_state` -> `focus_canvas` -> `play_sequence` / `hold_key` -> `assert_canvas_active` & `assert_input_response` across at least 2 distinct interaction turns.
