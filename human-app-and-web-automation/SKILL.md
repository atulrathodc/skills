---
name: human-app-and-web-automation
description: Automate any website (using Mini's Built-in Browser + Antigravity UI Specialist with persistent login and zero --no-sandbox warnings) and any installed macOS Apple Silicon application with Manual Mode advisory, Bezier cursor kinematics, Accessibility/DOM control, and interactive user prompts whenever user action is needed.
user-invocable: true
disable-model-invocation: true
category: automation
tags: [automation, builtin-browser, ui-specialist, macos, apple-silicon, accessibility, human-cua, credentials, manual-mode]
version: 2.0.0
---

# Human App & Built-in Browser + UI Specialist Automation Playbook

<!-- SECTION: automation-system-playbook -->
- **Manual Mode & User-Action Prompts**: Advise Manual Mode (`✋ manual` via `/mode manual`, `Shift+Tab`, or `--manual`). Whenever any user action is needed (one-time website login, 2FA/OTP, CAPTCHA, macOS Accessibility / Screen Recording toggles, or sensitive confirmation), ask the user interactively via `ask_user_input` or `ui.askQuestion` and wait for confirmation.
- **Mini's Built-in Browser + UI Specialist (Default, Zero `--no-sandbox` Banner)**: Web and Google Flow automation runs by default inside **Mini's Built-in Browser** (`persist:mini-browser` stored in `~/.mini/browser-session`) with the **Antigravity UI Specialist** live cursor, element highlight, click ripples, and glass-box HUD — never passing `--no-sandbox` or `--enable-automation` on macOS. Users can sign in once via `/flow login` or `/automate login <url>` and reuse that persistent login across all future runs (or opt into an external browser via `--browser canary|chrome|brave|arc|edge`).
- **Google Flow Dual-Mode Alternation (`flow_long_video`)**: Alternate back and forth between Project Gallery + `Veo 3.1 - Lite` shot generation and `More (⋮) → Add to Scene` in Scenebuilder (zero `Omni 1.2 Flash` re-render), harvest raw MP4 bytes via the 5-tier CORS-immune harvester, and stitch a smooth `ffmpeg` master `.mp4`.
- **Native Apple Silicon macOS Apps (`human_automate` & `/permissions`)**: Check or open macOS TCC Privacy panes via `/permissions [--open]`, discover `.app` bundles, traverse `AXUIElement` & menu bars via Mini's self-contained Swift `CoreGraphics` + `Vision` helper (`~/.mini/bin/mini-mac-ax`), and block `Keychain Access` / `Passwords`.
<!-- END_SECTION: automation-system-playbook -->

## Commands & Tools
- `/flow login` or `/automate login [url]` — Open Mini's Built-in Browser (`persist:mini-browser`) so the user can sign in once and persist cookies for future runs.
- `/permissions [--open [accessibility|screen|automation|all]]` — Inspect macOS Accessibility, HID PostEvent, Screen Recording & AppleEvents status and open the exact System Settings pane.
- `/automate web <url> <goal> [--browser builtin|canary] [--manual]`
- `/automate app "<Mac App Name>" <goal> [--manual]`
- `/automate apps [filter]`
- Agent tools: `human_automate`, `flow_long_video`, `ask_user_input`, `video_studio`.
