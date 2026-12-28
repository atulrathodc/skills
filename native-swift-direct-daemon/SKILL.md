---
name: native-swift-direct-daemon
description: macOS native Swift Direct daemon architecture — Accessibility/ScreenCaptureKit perception, CoreGraphics action execution, RealtimeVoiceClient, SixClocksTelemetry, KeychainStore, and local HTTP/MCP server (`native/direct/**`).
aliases: [swift-direct-daemon, macos-direct-app, six-clocks-telemetry]
triggers: [native/direct, DirectApp.swift, ScreenAndAXCapture, SixClocksTelemetry, RealtimeVoiceClient, direct:build]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Native macOS Swift Direct Daemon (`native/direct/**`)

`native/direct/` implements Mini's native macOS computer-use, voice, and Accessibility daemon in Swift Package Manager (21 Swift source files), built via `npm run direct:build` (`swift build` inside `native/direct`).

## 1. Core Swift Subsystems
- **Entrypoint & Lifecycle (`DirectApp.swift`, `AgentController.swift`)**: Menu-bar / background macOS agent lifecycle, permission preflight (Accessibility `AXIsProcessTrusted`, Screen Recording, Microphone), and session state machine.
- **Perception & Grounding (`ScreenAndAXCapture.swift`, `InputUnderstandingEngine.swift`)**: Combines macOS Accessibility (`AXUIElement`) trees, Apple Vision OCR text bounding boxes, and `ScreenCaptureKit` window/display snapshots into grounded UI element targets.
- **Deterministic Action Execution (`ActionExecutor.swift`)**: Dispatches `CGEvent` mouse clicks, drags, keystrokes, hotkeys, scroll wheels, and app focus activation with post-action frame/AX verification and emergency stop (`direct_stop`).
- **Voice & Multimodal Loop (`RealtimeVoiceClient.swift`)**: Low-latency streaming speech recognition, barge-in interruption handling, and TTS spoken feedback integrated with Mini's `/voice` commands.
- **Interfaces, Security & Telemetry (`LocalAPIServer.swift`, `DirectCLIAndMCP.swift`, `KeychainStore.swift`, `SixClocksTelemetry.swift`)**:
  - `LocalAPIServer.swift` & `DirectCLIAndMCP.swift`: Exposes localhost HTTP endpoints, CLI commands, and MCP tools (`direct_*`) consumed by `src/direct/`.
  - `KeychainStore.swift`: Stores API credentials in macOS Keychain rather than plaintext files.
  - `SixClocksTelemetry.swift`: Measures end-to-end latency across 6 monotonic clocks (capture, OCR/AX parse, planning, dispatch, UI settle, verification).
