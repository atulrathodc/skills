---
name: mobile-android-freshness-and-qa
description: Prove Android/React Native emulator APK SHA-256 freshness, purge stale BridgelessReactNativeDevBundle.js caches, and run uiautomator accessibility assertions via runtime_mobile_* tools.
aliases: [mobile-freshness, android-emulator-qa]
triggers: [runtime_mobile_freshness, BridgelessReactNativeDevBundle, VERIFICATION_BLOCKED_STALE_RUNTIME, uiautomator]
allowed-tools: runtime_mobile_freshness, runtime_mobile_launch, runtime_mobile_logs, runtime_mobile_accessibility, runtime_mobile_verify_ui, Bash, Read
paths: ["android/**", "app.json", "metro.config.*"]
---

# Mobile Android Freshness & Accessibility QA Playbook

## 1. Mandatory Freshness Proof (`runtime_mobile_freshness`)
Before testing any Android / React Native / Expo change, run `runtime_mobile_freshness` (`src/runtime/mobile.ts`):
- Resolves canonical `packageId` from workspace manifests on disk (ignores hallucinated caller strings).
- Compares built APK SHA-256 against installed device APK SHA-256.
- Detects `METRO_RUNTIME` vs `EMBEDDED_BUNDLE` and automatically deletes stale `files/BridgelessReactNativeDevBundle.js` (the #1 cause of `"0 Metro bundle requests"` where edits appear ignored on device).
- If status returns `VERIFICATION_BLOCKED_STALE_RUNTIME`, rebuild/reinstall APK or reload Metro before running UI checks.

## 2. Accessibility & Logcat Verification
1. Launch visibly with `runtime_mobile_launch`.
2. Inspect structured UI nodes via `runtime_mobile_accessibility` (`uiautomator dump`) and run interactive assertions via `runtime_mobile_verify_ui`.
3. Confirm zero `FATAL EXCEPTION` or `ReactNativeJS` errors via `runtime_mobile_logs`.
