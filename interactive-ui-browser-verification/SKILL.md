---
name: interactive-ui-browser-verification
description: Verify interactive web UI fixes (resize handles, drag-and-drop, canvas/node editors, modals, forms, buttons, layouts) in the actual running app using Mini's built-in browser() tool with before/after DOM and bounding-box assertions.
aliases: [ui-browser-verify, browser-ui-test, canvas-ui-verify, resize-ui-verify]
triggers: [ui, resize, drag, handle, button, click, modal, canvas, node, react flow, frontend, browser, layout, css, component]
allowed-tools: Read, Grep, Glob, Bash, browser
---

# Interactive UI Browser Verification (Mini Built-in `browser` Tool)

Unit tests, `tsc --noEmit`, and `npm run build` **never prove** that an interactive UI feature actually works in the browser. A component can compile and pass mocked unit tests while pointer handlers, stale closures, z-index overlays, or CSS prevent the user from interacting with it.

## 1. Use Mini's Built-in `browser` Tool Only
- Always verify live UI behavior with Mini's built-in `browser(url, actions)` tool.
- **NEVER** invoke external Claude Code scripts (`~/.claude/skills/gstack/...`) or write ad-hoc Playwright scripts via `Bash`.

## 2. Ensure the Live App Serves Your Latest Edit
1. Start the dev server in the background if not already running: `Bash(command: "npm run dev", run_in_background: true)` (or the project's actual start script from `package.json`).
2. Confirm the URL/port is serving HTTP 200 after your latest edit (restart stale servers if HMR did not apply).

## 3. Drive the Real Interaction & Measure Before vs. After
Run a single cohesive `browser(url, actions)` call using Mini's built-in interactive & assertion ops (any failed action or assertion automatically fails the `browser` call):
1. Wait for and assert visibility of the target element (`{ op: "wait_for", selector: "..." }`, `{ op: "assert_visible", selector: "..." }`).
2. Measure the **BEFORE** bounding box via `{ op: "bbox", selector: "..." }` (returns `{ x, y, width, height, visible }`).
3. Execute the real user interaction:
   - Standard controls: `click`, `dblclick`, `hover`, `fill`, `type`, `press`, `select`, `viewport`.
   - **Drag / resize handles (e.g., React Flow / canvas nodes / sliders)**: use `{ op: "drag", selector: "<handle-selector>", dx: 100, dy: 40, steps: 12 }` (or `targetSelector`) to perform a real stepped mouse drag.
4. Measure the **AFTER** state (`{ op: "bbox", selector: "..." }`) and **assert** the expected change with `{ op: "assert_js", expr: "...", message: "..." }` and/or `{ op: "assert_text", selector: "...", contains: "..." }`.
5. Capture a screenshot (`{ op: "screenshot" }`) and confirm `consoleErrors`, `failedRequests`, and `actionFailures` are all empty.

## 4. Strict Evidence Honesty Rule
- If the before/after DOM or bounding-box measurement did **not** change as expected, the fix **failed** — diagnose why (stale closure, pointer-events, `nodrag`/`nopan` class, event capture, transform scale) and fix the root cause before re-verifying.
- **NEVER** claim `"Fixed ... from UI"` or `"verified in UI"` in `done()` unless `browser()` actually ran against the live app after your final edit and observed the expected before/after state change with zero console/network errors.
