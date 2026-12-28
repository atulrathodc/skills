---
name: browser-and-canvas-automation
description: Full op reference and choreography guide for Mini's live browser() tool across mouse, keyboard, touchpad, WebGL/HTML5 Canvas games, DOM/JS assertions, and WebMCP.
aliases: [browser-ops, canvas-automation, game-browser-ops]
triggers: [browser tool, play_sequence, focus_canvas, assert_canvas_active, game_state, webmcp_call]
allowed-tools: browser, verify_ui, verify_webgl_scene, Read, Bash
argument-hint: "[ui|canvas|game|webmcp]"
---

# Live Browser & Canvas Automation Playbook

Always drive UI and game verification through Mini's persistent `browser(url, actions, reload?)` tool (`reload: false` by default preserves live app/game state across turns). Never spawn ad-hoc Playwright scripts via `Bash`.

## mouse-and-touchpad-ops
- **Click & Pointer**: `click`, `dblclick`, `triple_click`, `right_click`, `middle_click` (`{op, selector? | x, y, button?, clickCount?, modifiers?}`), `hover` (`{op: "hover", selector}`), `move` / `mouse_move` (`{op: "move", x, y, selector?}`), `mouse_down` / `mouse_up`.
- **Drag & Smooth Path**: `drag` / `drag_by` (`{op: "drag", selector? | x, y, dx?, dy?, endX?, endY?, targetSelector?, steps?}`), `mouse_move_path` (`{op: "mouse_move_path", points: [[x, y], ...], holdButton?}`).
- **Touchpad & Viewport**: `scroll` / `wheel`, `pan` / `swipe`, `pinch` / `zoom`, `viewport` (`{op: "viewport", width, height}`).

## game-and-canvas-choreography
- **Probe & Focus**: `game_state` / `canvas_probe` (`{op: "game_state", selector?}`) reports FPS, canvas bounding box, pointer occlusion, and start/menu button coordinates; `focus_canvas` (`{op: "focus_canvas", selector?}`) focuses the canvas for keyboard events.
- **Sustained Input**: `hold_key` / `key_combo` (`{op: "hold_key", key?, keys?: ["ArrowRight", "Space"], ms: 600}`) holds keys across animation frames; `play_sequence` (`{op: "play_sequence", steps: [{keys: ["KeyW"], ms: 400}, {click: [400, 300]}, {wait: 250}]}`) runs timed multi-step gameplay choreography.

## frame-diff-and-input-probes
- `assert_canvas_active` (`{op: "assert_canvas_active", ms?: 600, minDiffPct?: 0.5}`) proves live frame-to-frame pixel updates.
- `assert_input_response` verifies control input produces measurable canvas frame diff or HUD/score state change.

## dom-and-js-assertions
- **Forms & Keys**: `fill` (`{op: "fill", selector, value}`), `type` (`{op: "type", selector?, text}`), `press` / `hotkey` (`{op: "press", key}`), `select` (`{op: "select", selector, value}`).
- **Inspect & Assert**: `bbox`, `assert_visible`, `assert_text`, `assert_js`, `wait`, `wait_for`, `js`, `text`, `html`, `attrs`, `screenshot`.

## webmcp-bridge-ops
- `webmcp_list` discovers and validates declarative `<form toolname="...">` and imperative `navigator.modelContext` tools on the live page.
- `webmcp_call` (`{op: "webmcp_call", name, args?, forceSubmit?}`) invokes a page-registered WebMCP tool directly.
