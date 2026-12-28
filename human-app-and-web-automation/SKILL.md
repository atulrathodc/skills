---
name: human-app-and-web-automation
description: Automate any website and any installed macOS Apple Silicon application as a real human with Manual Mode advisory, Bezier cursor kinematics, Accessibility/DOM control, and masked pre-run or runtime credential catching.
user-invocable: true
category: automation
tags: [automation, browser, macos, apple-silicon, accessibility, playwright, human-cua, credentials, manual-mode]
version: 1.0.0
---

# Human App & Website Automation Playbook

## Overview
Mini can automate **any website** and **any installed macOS Apple Silicon application** (`/Applications`, `/System/Applications`, `/System/Applications/Utilities`, `~/Applications`) like a real human operator while keeping the user in full glass-box control.

## Safety & Manual Mode Advisory
1. **Always Advise Manual Mode (`✋ manual`)**:
   - Before running live UI or browser automation, advise the user to activate **Manual Mode** (`/mode manual`, `Shift+Tab`, or `--manual`).
   - In Manual Mode, pause for explicit confirmation before submitting external forms, deleting data, sending messages, or executing transactions.
2. **Pre-Run & Runtime User Input / Credential Catching**:
   - Catch needed parameters, usernames, passwords, or 2FA/OTP codes either **before running** (`--ask key=Prompt`, `--secret key=Prompt`) or **at runtime** when an authentication wall (`input[type="password"]`, 2FA input, SSO/Passkey gate, CAPTCHA, or macOS `AXSecureTextField`) appears.
   - Store secrets strictly in the ephemeral in-memory `AutomationSecretVault`, mask characters as `•••` in TUI/Web modals, pipe macOS typing payloads via `stdin` (never CLI `argv`), and redact secret values from all logs and LLM observations.

## Execution Workflow
1. **Surface Resolution**:
   - **Websites**: Discover installed Apple Silicon Chrome / Chrome Canary / Brave / Chromium, launch with persistent profile (`~/.mini/automation/chrome-profile`), glide along minimum-jerk cubic-Bezier cursor trajectories (`computeHumanCursorTrajectory`), hover to reveal overlay menus, and type with human keystroke cadence.
   - **Installed macOS Software**: Scan `.app` bundles via `discoverInstalledMacApps`, focus via `launchOrFocusMacApp`, inspect the `System Events` `AXUIElement` tree and menu bar (`readMacAppSnapshot`), glide the hardware cursor via `CoreGraphics` `CGEvent`, click menu paths (`clickMacMenuPath`), and fall back to `screencapture` + Apple `Vision` OCR (`captureMacScreenWithVisionOcr`) for custom Metal/Canvas windows.
2. **Commands & Tools**:
   - Slash commands: `/automate web <url> <goal>`, `/automate app "<App>" <goal>`, `/automate apps [filter]`, `/automate <freeform goal> --manual`.
   - Agent tools: `human_automate`, `flow_long_video`, `ask_user_input`.
