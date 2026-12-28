---
name: mini-rs-rust-crates-architecture
description: Develop, build, and bridge Mini's 8-crate native Rust workspace (`mini-rs/*`) exposing Tokio filesystem ops, ripgrep search, tree-sitter symbol parsing, similar unified diffs, git inspection, and fs watching over N-API (`src/engine/rustBridge.ts`).
aliases: [mini-rs, rust-bridge, napi-engine]
triggers: [mini-rs, rustBridge.ts, build-engine.mjs, mini-engine, mini-parser, mini-patch, mini-search]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# `mini-rs` 8-Crate Rust Native Engine (`mini-rs/**` & `src/engine/rustBridge.ts`)

Mini offloads CPU- and I/O-intensive repository operations from the Node.js event loop to an 8-crate Rust Cargo workspace (`mini-rs/`), compiled into a native N-API addon via `node scripts/build-engine.mjs` and consumed with automatic JS fallbacks in `src/engine/rustBridge.ts`.

## 1. The 8 Rust Workspace Crates
1. **`mini-engine`**: N-API (`napi-rs`) FFI surface binding all workspace crates into Node.js async/sync exports.
2. **`mini-fs`**: Parallel Tokio filesystem walker honoring `.gitignore`/`.ignore`, binary-file skipping, and atomic file read/write primitives.
3. **`mini-search`**: Embedded `grep-regex` / `ignore` (ripgrep core) content and glob search returning structured `file`, `line`, `column`, and context matches at native speed.
4. **`mini-parser`**: Multi-language `tree-sitter` AST symbol extractor (functions, classes, traits, interfaces, imports/exports, signatures) powering `LocalCodeGraph` and blast-radius contracts.
5. **`mini-patch`**: Deterministic hunk matching, exact/fuzzy replacement validation, and unified diff computation (`computeFileDiff` via `similar`) with zero shell `patch` subprocesses.
6. **`mini-git`**: Fast repository status, `HEAD` diff summaries, tracked/untracked path queries, and blame metadata without spawning repeated `git` processes.
7. **`mini-languages`**: Extension-to-language detection, comment/string lexical scanners, and manifest fingerprinting.
8. **`mini-watcher`**: Cross-platform native filesystem change notifications (`notify`) feeding `ConsistencyLayer` cache invalidation (`ExternalChangeGuard`).

## 2. Build & Fallback Contract
- Build native addon: `node scripts/build-engine.mjs` (runs `cargo build --release` in `mini-rs/` and stages the `.node` binary).
- Every function in `src/engine/rustBridge.ts` MUST maintain a behavioral TypeScript fallback so Mini runs cleanly on machines where the native `.node` binary has not yet been compiled.
