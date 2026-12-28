---
name: remote-ssh-and-runtime-resource-leases
description: Manage SSH RemoteExecutor sessions, RuntimeManager resource leases, ObservationDigest runtime telemetry, database/network probes, and Android SDK/AVD resolution (`src/runtime/*`).
aliases: [remote-ssh-executor, resource-leases, runtime-manager, android-toolchain]
triggers: [RemoteExecutor, ResourceLease, ObservationDigest, AndroidToolchain, runtime_remote, runtime_database]
allowed-tools: Bash, Read, Grep, Glob
---

# Remote SSH Execution & Runtime Resource Leases (`src/runtime/*`)

Mini's Computer Runtime (`src/runtime/{manager,resources,remote,observations,environment,network,database,androidTools,mobileCapability,systemProfile}.ts`) governs live local and remote execution environments with deterministic cleanup and policy gating.

## 1. Resource Leases (`src/runtime/resources.ts` & `manager.ts`)
- Every spawned dev server, headless browser context, database tunnel, mobile emulator lock, or temporary port allocation acquires a typed `ResourceLease` (`leaseId`, `ownerRunId`, `kind`, `pid`/`port`, `ttlMs`, `cleanup()`).
- Leases are tied to the owning run scope and automatically released on `finish()`, `AbortSignal` cancellation, or process signal (`SIGINT`/`SIGTERM`), preventing leaked ports and zombie `chrome-headless-shell` processes.

## 2. Remote SSH Executor (`src/runtime/remote.ts`)
- Executes policy-authorized `runtime_remote_*` operations over non-interactive SSH (`BatchMode=yes`, `StrictHostKeyChecking`, bounded `ConnectTimeout` and command deadlines) with structured exit-code, stdout/stderr, and retryability classification.

## 3. Runtime Observations, Network/DB Adapters & Android Toolchain
- **`ObservationDigest` (`observations.ts`)**: Buffers live server logs, HTTP status probes, crash signals, and browser console events, injecting delta-only digests (`runtimeEvidenceSeen` cursor) into the agent loop only when new runtime observations arrive.
- **`network.ts` & `database.ts`**: Policy-gated HTTP/API probes (`runtime_api_*`) and local database schema/query inspection (`runtime_database_*`) with redaction of connection-string credentials.
- **`androidTools.ts` & `mobileCapability.ts`**: Resolves `ANDROID_HOME` / `ANDROID_SDK_ROOT` (`adb`, `emulator`, `apkanalyzer`, `uiautomator`) and Xcode `xcrun simctl`, auto-booting visible hardware-accelerated (`-gpu host`) Android AVDs when device-targeted verification runs.
