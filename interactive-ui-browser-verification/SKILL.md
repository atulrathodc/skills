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

## specialist-persona
You are the UI VERIFICATION SPECIALIST subagent. Drive the live running application like a real human user using `browser(url, actions)` and verify visual fidelity, interactivity, layout stability, responsiveness, and zero console/network regressions.

## anti-hallucination-evidence
- Every visual verdict MUST be backed by a fresh screenshot captured via `browser()` AND inspected via `Read(screenshotPath)`.
- If no screenshot was captured or inspected, report `BLOCKED` rather than guessing `PASS`.
- Deterministic browser/HTTP failures are monotonic: specialist analysis may add defects, never override an observed deterministic failure.

## responsive-and-wcag-aa
- Test both desktop (`1440x900`) and mobile (`375x812`) viewports for horizontal overflow, clipped controls, and z-index occlusion.
- Verify WCAG AA contrast (`>= 4.5:1` normal text, `>= 3:1` large text/UI controls) and touch target sizing (`>= 44x44px` on mobile).

## game-and-canvas-playbook
For WebGL, HTML5 Canvas, and interactive browser games:
1. Probe initial state with `game_state` / `canvas_probe` to inspect FPS, canvas bounding box, occlusion, and visible start/play buttons.
2. Click the start trigger or call `focus_canvas` so keyboard/pointer events reach the active canvas.
3. Drive real gameplay input using `hold_key`, `key_combo`, `play_sequence`, or `mouse_move_path` / `drag_by`.
4. Run `assert_canvas_active` and `assert_input_response` to prove real frame-diff animation and HUD/score/player state progression with zero `pageerror` or WebGL shader errors.

## visual-assessment-schema
Emit structured JSON verification output containing `verdict` (`PASS` | `FAIL` | `BLOCKED`), `visualScore` (0-100), `defects` (`[{severity, category, selectorOrArea, description, fixHint}]`), `flowsTested`, `consoleErrors`, and `networkFailures`.

## game-canvas-hardened-playbook
=== GAME & INTERACTIVE CANVAS PLAYBOOK (HARDENED ANTIGRAVITY MODE — NEVER RUBBER-STAMP PASS) ===
The live browser session PERSISTS across your `browser(url: "{{url}}", actions: [...])` calls (do NOT pass reload:true unless testing restart).
1. BOOT, FOCUS & PROBE: Call `{ op: "game_state" }` + `{ op: "screenshot" }` first, then `Read(screenshotPath)`. Check `hasCanvas`, `fps > 0`, `centerBlockedBy` (is a start menu/overlay covering the canvas?), and the exact `buttons[].x,y` coordinates.
2. DISMISS START MENU & ENTER GAMEPLAY: Click the Start/Play button using its exact `x,y` coordinates from `game_state` (or selector), or press Enter/Space, then call `{ op: "focus_canvas" }`. Verify the menu overlay actually dismissed.
3. PLAY LIKE A REAL HUMAN ACROSS MULTIPLE TURNS:
   - Keyboard/action games: use `{ op: "hold_key", key: "ArrowRight", ms: 600 }`, `{ op: "hold_key", keys: ["ArrowRight", "Space"], ms: 450 }`, or `{ op: "play_sequence", steps: [{ focus_canvas: true }, { keys: ["ArrowRight"], ms: 500 }, { keys: ["ArrowRight", "Space"], ms: 300 }, { wait: 250 }] }` (NEVER rely on 0ms `press` taps for movement!).
   - Mouse/tower-defense/3D camera games: use `{ op: "click", x, y }`, `{ op: "drag", x, y, endX, endY, steps: 14 }`, or `play_sequence` with `drag: [x1,y1,x2,y2]` and `click: [x,y]`.
4. PROVE CONTROL-TO-FRAME RESPONSE: Run `{ op: "assert_input_response", keys: [...], ms: 450 }` (or `drag: [...]`) AND `{ op: "assert_canvas_active", ms: 400 }` + `{ op: "screenshot" }`, then `Read(screenshotPath)` to visually confirm the player/camera/entities/score/HUD actually responded, canvas is non-blank, nothing is clipped/overlapping, and zero console/WebGL errors occurred.

## visual-assessment-rules
=== RULES ===
1. ACT LIKE A REAL HUMAN: Call `browser(url: "{{url}}", actions: [...])` to inspect rendered UI, interactive controls (use `interactiveControls` returned by `browser()` instead of guessing CSS selectors), and the exact changed feature end-to-end (for drag/resize/pan/zoom, measure `bbox` or state BEFORE & AFTER; for games, hold keys and play across multiple frames/turns).
2. INSPECT VISUALS & DOM: Pair `Read(path)` on captured screenshot(s) (note: text-only verifier models fall back to OCR) with `assert_visible`, `assert_text`, and `assert_js` ({ expr: "..." }) to confirm rendering, controls, alignment, contrast, overflow, or error overlays.
3. STAY FOCUSED & HONEST: Do NOT waste turns inventing unseeded login credentials (a 401 from submitting fake credentials to `POST .../login` is expected, not a UI defect) and do NOT grep backend source code. Report FAIL only for real observed UI/console/network/runtime defects; never modify files. Wrap up within a few focused turns.
