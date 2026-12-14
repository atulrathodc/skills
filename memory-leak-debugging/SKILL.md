---
name: memory-leak-debugging
description: Diagnose and fix memory leaks in Node.js, browser, and Python apps via heap diffs, listener audits, and bounded caches.
triggers: [memory leak, heap snapshot, oom, out of memory, rss growth, gc pressure]
aliases: [memleak, heap-profile]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Memory Leak Diagnosis & Prevention

Prove a leak with a repeatable growth curve and retainer path before changing code.

## Systematic Hunt

1. **Reproduce & measure**: Run the suspected operation in a loop (e.g., 50–500 iterations), force GC if available (`--expose-gc`), and record `heapUsed` / `rss` after warmup. True leaks show monotonic post-GC growth.
2. **Capture a 3-snapshot diff** (Baseline → After N ops → After 2N ops) using `v8.writeHeapSnapshot()` (Node), Chrome DevTools Memory panel (browser), or `tracemalloc` (Python). Inspect objects allocated between snapshots 1 and 2 that survive snapshot 3, and follow their **retainer path** to the GC root.
3. **Check the top recurring leak sources**:
   - **Unbounded caches / Maps / arrays**: Enforce max size (LRU/FIFO cap) or use `WeakMap`/`WeakSet` for object-keyed metadata.
   - **Dangling listeners & timers**: Pair every `addEventListener`, `emitter.on`, `setInterval`, `ResizeObserver`, `MutationObserver`, and `EventSource`/`WebSocket` with cleanup on unmount/dispose.
   - **Closure captures**: Avoid retaining large buffers, DOM nodes, or request objects inside long-lived callbacks.
   - **Unclosed handles**: Close DB cursors, file descriptors, child processes, and Playwright pages/contexts in `finally` blocks.
4. **Add a regression test**: Assert bounded memory or listener count across repeated create/dispose cycles.
