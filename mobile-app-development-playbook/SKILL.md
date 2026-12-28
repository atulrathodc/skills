---
name: mobile-app-development-playbook
description: Native-first Android, iOS, React Native, Expo, and Flutter development and live emulator QA rules (Metro port forwarding, visible hardware-GPU emulator, runtime_mobile_* freshness, and 4-step mobile game QA).
aliases: [mobile-playbook, native-mobile-qa]
triggers: [react-native, expo, android, ios, apk, gradle, emulator, simulator, flutter]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash, runtime_mobile_freshness, runtime_mobile_launch, runtime_mobile_verify_ui, runtime_mobile_accessibility, runtime_mobile_logs
paths: ["**/app.json", "**/metro.config.js", "**/android/**", "**/ios/**", "**/pubspec.yaml"]
---

# Mobile App Development & Emulator QA Playbook

## mobile-playbook
- **Android/iOS Native First — NEVER Substitute Web Browser**: For Android / React Native / Expo / Flutter mobile apps, NEVER start `expo start --web` or use the `browser()` tool as a substitute for testing on the Android Emulator / iOS Simulator unless the user explicitly asks for Web. Always build/install the native Android APK and verify live on the visible Android Emulator.
- **Visible Emulator + Hardware GPU**: Always launch Android emulators visibly with `-gpu host` (never `-no-window`, never `-no-boot-anim`). Mini auto-boots installed AVDs when `runtime_mobile_*` tools run.
- **Metro Port Conflicts**: If port 8081 is occupied by another service, start Metro on a free port (e.g. `--port 8082`) and run `adb reverse tcp:8082 tcp:8082` so the emulator connects cleanly.
- **Live Device Verification**: Prefer `runtime_mobile_freshness`, `runtime_mobile_launch`, `runtime_mobile_verify_ui`, `runtime_mobile_accessibility`, and `runtime_mobile_logs` (or `adb` install + `am start` + `screencap` + `logcat`) to verify the app on the emulator and check `logcat` for crashes.
- **Mobile Game QA Automation (Fast 4-Step Loop)**: For Android/mobile games, do NOT take 8+ repetitive screenshots. Run: (1) launch + confirm `RUNTIME_FRESH`, (2) capture menu screenshot + tap Start/Play, (3) execute 3–5 gameplay taps/swipes and capture 2 frames ~500ms apart to prove live animation & HUD/score response, (4) check `logcat` for zero FATAL/ReactNativeJS crashes and call `done()`.
- **No `node_modules/` Spirals**: Never spend >2 commands grepping `node_modules/` — inspect and fix your own project files (`src/`, `metro.config.js`, `app.json`, `android/gradle/wrapper/gradle-wrapper.properties`).
