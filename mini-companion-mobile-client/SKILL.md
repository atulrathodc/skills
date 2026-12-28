---
name: mini-companion-mobile-client
description: Architecture, LAN discovery, SSE streaming, interactive diff approval, and APK build pipeline for the Mini Companion Expo/React Native mobile client (`mobile/src/**`, `scripts/build-apk.mjs`).
aliases: [mini-mobile-app, companion-apk, mobile-sse-client]
triggers: [mobile/src, companion mobile app, build-apk.mjs, LAN discovery, ThoughtCard, DiffViewer]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Mini Companion Mobile Client (`mobile/src/**`)

`mobile/` houses the Expo / React Native companion app (17 TypeScript/TSX modules) that connects over LAN/Tailscale to Mini's local Web/API bridge (`src/web/server.ts`) for live mobile monitoring, steering, and diff approval.

## 1. Module Architecture (`mobile/src/`)
- **Networking & Live Streaming**:
  - `discovery.ts` (and `services/discovery.ts`): Auto-discovers running Mini Web Bridge instances on the local subnet / configured host:port and verifies health handshake.
  - `sse.ts`: Resilient Server-Sent Events stream client handling real-time token deltas, tool-call progress, subagent fan-out cards, plan approval prompts, and automatic reconnect backoff.
- **Screens & Interactive Components**:
  - `screens/MainScreen.tsx`: Primary session workspace switcher, streaming conversation timeline, mode toggle (`auto` / `plan` / `review` / `turbo`), and mid-run steering input bar.
  - `components/ChatBubble.tsx`: Markdown message renderer with syntax-highlighted blocks and verification badges.
  - `components/ThoughtCard.tsx`: Collapsible reasoning / chain-of-thought and live tool-execution status card.
  - `components/DiffViewer.tsx`: Unified/split mobile diff inspector for reviewing modified files and approving/rejecting `review`-mode writes.
  - `components/WorkspaceModal.tsx`: Remote repository browser and active session selector.
  - `types/index.ts` & `types/react-native.d.ts`: Shared wire protocol types synchronized with `src/web/bridge.ts`.

## 2. Building & Verifying the Companion APK
- Build standalone Android APK via `node scripts/build-apk.mjs` (resolves `ANDROID_HOME`, runs Expo prebuild/Gradle `assembleRelease` or `assembleDebug`, and outputs the signed installable APK).
- Verify on a visible hardware-accelerated Android Emulator (`-gpu host`) using `runtime_mobile_launch` and `runtime_mobile_verify_ui`.
