---
name: event-loop-and-ink-render-profiler
description: Diagnose Node.js event-loop stalls, synchronous fs/child_process blocking calls, GC pauses, and Ink TUI FPS/keystroke latency regressions using Mini's built-in profiler (`src/profiler/*`).
aliases: [event-loop-profiler, ink-render-monitor, sync-tracer]
triggers: [event loop stall, TUI freeze, Ink FPS, syncTracer, eventLoopProfiler, renderMonitor]
allowed-tools: Read, Grep, Glob, Bash
---

# Event-Loop & Ink Render Profiler (`src/profiler/*`)

Mini ships a zero-external-dependency runtime profiler (`src/profiler/{index,eventLoopProfiler,renderMonitor,syncTracer}.ts`, 1,279 lines) that Pinpoints why the terminal UI or agent loop stuttered without attaching an external debugger.

## 1. Four Coordinated Sub-Monitors
1. **Event-Loop Lag & Block Region Sampler (`eventLoopProfiler.ts`)**:
   - High-resolution timer + `perf_hooks.monitorEventLoopDelay` sampling every tick.
   - Captures `BlockRegion` episodes (`startMs`, `durationMs`, active phase/tool attribution, stack/operation tags) whenever a synchronous turn exceeds the stall threshold.
   - Tracks V8 `GCPhase` pauses (`scavenge`, `mark-sweep-compact`, `incremental-marking`) via `PerformanceObserver("gc")` so GC stalls are never misattributed to network I/O.
2. **Ink Render & Input Latency Monitor (`renderMonitor.ts`)**:
   - Records `FrameSample` render durations, instantaneous/rolling Ink FPS, dropped frames, and `InputLatencySample` (time from raw stdin keypress arrival to Ink frame commit).
   - Flags oversized React/Ink re-renders caused by unthrottled streaming token deltas or full-transcript remounts.
3. **Synchronous Syscall Tracer (`syncTracer.ts`)**:
   - Monkeys/wraps synchronous `node:fs` (`readFileSync`, `writeFileSync`, `readdirSync`, `statSync`) and `node:child_process` (`execSync`, `spawnSync`) calls on the hot path, recording caller call-site, byte size, and wall duration so blocking I/O inside the TUI thread is surfaced immediately.
4. **Per-Run Profile Artifacts (`~/.mini/profiles/<runId>.json`)**:
   - Keyed by collision-free `runIdFor()` (`run-<ts>-<seq>-<pid>`), persisting p50/p95/p99 loop lag, worst `BlockRegion`s, top sync syscall culprits, and FPS histograms for post-run diagnosis.

## 2. Diagnostic Playbook for TUI / Loop Freezes
- Never call `execSync`/`spawnSync` or recursive `readdirSync` during streaming LLM turns or Ink render cycles — route repo walks through `rustBridge` (`mini-fs` Tokio worker pool) or async `fs.promises`.
- Coalesce high-frequency streaming token/tool-argument deltas (`onToken`, `onToolToken`) to `16–33ms` frame boundaries before mutating global Ink store state.
