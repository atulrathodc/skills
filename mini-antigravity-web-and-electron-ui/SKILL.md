---
name: mini-antigravity-web-and-electron-ui
description: Architecture and build pipeline for Mini's Antigravity Web UI (`web/src/{js,css}/*` -> `web/public/{app.js,style.css}`), Web Bridge (`src/web/*`), and Electron Split-Browser Desktop app (`electron/*`, `src/desktop/*`).
aliases: [mini-web-ui, electron-desktop, split-browser-ui, build-web]
triggers: [web/src, web/public/app.js, scripts/build-web.mjs, electron/main.cjs, browserSecurity.ts, split browser]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash, browser
---

# Mini Antigravity Web UI & Electron Split-Browser Desktop

Mini's browser and desktop interface combines a modular vanilla-JS/CSS frontend (`web/src/`), a streaming HTTP/SSE bridge (`src/web/{server,bridge}.ts`), and a security-hardened Electron desktop shell (`electron/{main,preload}.cjs`, `src/desktop/{main,browserSecurity}.ts`).

## 1. Modular Web Frontend (`web/src/` -> `web/public/`)
- **NEVER edit `web/public/app.js` or `web/public/style.css` directly** — they are generated bundle artifacts!
- Edit the modular sources under `web/src/js/` (12 JS modules covering SSE session streaming, Antigravity 2.43 subagent execution dock, inline diff viewer, split preview pane, `/deploy` drawer, skill browser, and voice controls) and `web/src/css/` (12 CSS modules covering theme tokens, typography, dock cards, split pane, and responsive breakpoints).
- Assemble bundles via `node scripts/build-web.mjs` (also invoked automatically by `node scripts/postbuild.mjs` after `tsc -p tsconfig.json`).

## 2. Electron Split-Browser Desktop & Security Boundary (`electron/`, `src/desktop/`)
- **Embedded Split Browser (`MINI_DESKTOP_BROWSER_API`)**: Renders live target web apps alongside the chat timeline, streaming Playwright/BrowserView human-cursor overlays (`installHumanCursorOverlay`), click ripples, and `emitAutomationEvent` telemetry in real time.
- **Hardened Browser Security (`src/desktop/browserSecurity.ts`, `electron/preload.cjs`)**: Enforces `contextIsolation: true`, `nodeIntegration: false`, `sandbox: true`, strict IPC channel whitelisting in `preload.cjs`, and URL navigation/popup origin guards so untrusted previewed web apps can never access Node/Electron APIs.
