---
name: native-engine-and-semantic-search
description: Leverage and diagnose Mini's native Rust N-API engine (mini-rs), ripgrep fallback, Ollama/OpenAI embedding providers, and SqliteVecStore hybrid retrieval (/vectors, /reindex).
aliases: [mini-rs-engine, sqlite-vec-search]
triggers: [/vectors, /reindex, rustBridge, mini-engine, SqliteVecStore, embeddings fallback]
allowed-tools: Bash, Read, Grep
argument-hint: "[check|vectors|reindex]"
---

# Native Rust Engine (`mini-rs`) & Semantic Vector Search

## 1. Native N-API Capabilities & Fallbacks (`src/engine/rustBridge.ts`)
`mini-rs` accelerates `walk`, `glob`, `grep`, tree-sitter `extractSymbols`, `computeFileDiff`, SHA-256/fingerprinting, RGBA image similarity, bracket smoke checks, and cosine top-K vector search, falling back transparently to `ripgrep` / JS when the native binary is absent.

## 2. Embedding & Vector Diagnostics (`/vectors`, `/reindex`)
- `resolveEmbeddingProvider` (`src/embeddings/resolver.ts`) auto-detects local Ollama native (`/api/embed`) vs OpenAI-compatible (`/v1/embeddings`) endpoints.
- Never hardcode vector dimensions across models — run `/reindex` whenever switching embedding models so `SqliteVecStore` (`WriteGate`-serialized SQLite tables) rebuilds clean matching-dimension vectors.
