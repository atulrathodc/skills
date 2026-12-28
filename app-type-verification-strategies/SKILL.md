---
name: app-type-verification-strategies
description: Select mandatory verification layers and avoid forbidden cross-axis inferences across Mini's 11 project AppTypes (WEB, REACT_NATIVE, EXPO, ANDROID_NATIVE, IOS_NATIVE, MACOS_NATIVE, NODE, JAVA_BACKEND, LIBRARY, CLI, OTHER).
aliases: [apptype-verification, verification-layers]
triggers: [verification layers, classifyAppType, device vs browser verification]
allowed-tools: Bash, Read, browser, verify_ui
---

# AppType Verification Layer Matrix

Match final verification strictly to the project's `AppType` (`src/execution/appType.ts`):
- **`WEB`**: Compile/bundle -> start server -> HTTP 200 readiness -> interactive `browser()` / `verify_ui` flow + zero console/network errors.
- **`REACT_NATIVE` / `EXPO` / `ANDROID_NATIVE` / `IOS_NATIVE`**: Native build (`assembleDebug` / `xcodebuild`) -> `runtime_mobile_freshness` -> visible emulator/simulator UI & `logcat` check (**never** substitute `browser()` / web mode for device-targeted tasks).
- **`MACOS_NATIVE`**: `swift build` / `xcodebuild` -> native binary/window smoke check.
- **`NODE` / `JAVA_BACKEND`**: Build/typecheck -> unit/integration tests -> live endpoint flow (`done(verify)` / `curl`).
- **`LIBRARY` / `CLI`**: Build + exported API/CLI invocation smoke check + covering test suite.

## mandatory-final-verification
[MANDATORY FINAL VERIFICATION — this is YOUR responsibility, and it cannot be delegated further. Before calling done() you MUST produce PASSING {{categories}} evidence yourself: {{mechanism}}. Build or test output is NOT a substitute for a runtime check. The coordinator ({{workerId}}) is read-only and has no execution capacity left after you finish, so if you skip this the task CANNOT complete. Do the runtime verification in THIS run, then call done().]

## protected-region-directive
⛔ FINAL VERIFICATION BUDGET — implementation steps are exhausted, and the remaining steps are RESERVED for the mandatory verification ({{categories}}). Write/Edit are not available in this phase. Finish the verification NOW: {{mechanism}}, then call done(). Do not investigate unrelated files and do not refactor.
