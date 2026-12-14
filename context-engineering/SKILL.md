---
name: context-engineering
description: Architect dynamic LLM context windows for production AI systems — KV-cache-friendly prefix ordering, progressive disclosure, JIT retrieval, context compaction, and token-budget allocation.
triggers: [context engineering, context window, prompt caching, kv cache, context rot, lost in the middle, compaction, token budget, progressive disclosure]
aliases: [context-eng, prompt-caching-design]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Context Engineering

Context engineering is the discipline of curating the exact set of tokens inside an LLM's context window at each turn to maximize accuracy while minimizing latency, cost, and context rot.

## 1. KV-Cache-Friendly Prefix Ordering
Structure every prompt from **most static to most dynamic** so provider prompt caching and local KV-cache prefix reuse achieve >80% hit rates:
1. **Static system instructions & core persona/rules** (never inject timestamps or random IDs here!)
2. **Tool definitions** (keep sorted deterministically; avoid mutating tool schemas mid-session)
3. **Semi-static workspace/project/user profile context** (stable across turns)
4. **Retrieved documents / memory blocks** (ordered by relevance; place critical facts at the start or end to avoid "lost in the middle")
5. **Dynamic conversation history & current turn** (append-only; place `current_datetime` here, not at token 0)

## 2. Combat Context Rot & Bloat
- **Progressive disclosure over eager dumping**: expose compact indexes (file trees, memory descriptions, skill catalogs) and fetch full bodies only on demand.
- **Tool-output truncation & off-loading**: never dump 50 KB of raw logs or HTML into chat history; save large payloads to scratch files/stores and pass a concise summary + pointer/line range.
- **Structured compaction**: when history approaches 65–75% of the effective context budget, compact older turns into a typed state summary (decisions made, verified file paths, open TODOs, active constraints) while keeping the last N turns verbatim.
- **Subagent isolation**: delegate noisy multi-step search/research to isolated subagents that return only synthesized findings and citations to the parent context.

## 3. Token Budget Allocation
- Track explicit per-section token budgets (`system`, `tools`, `rag`, `memory`, `history`, `output_reserve`) and log them in telemetry.
- Never silently drop the latest user message or active error trace; evict oldest tool outputs first, then oldest turns, then lowest-scored RAG chunks.

## 4. Verification
- Measure **cache read vs. cache creation token ratio** across multi-turn sessions.
- Run needle-in-a-haystack and multi-turn degradation evals at 25%, 50%, and 80% context fill to verify compaction preserves critical constraints.

## Related skills
- `context-management` — agent-loop context trimming mechanics.
- `prefix-caching` — engine-level KV prefix reuse in vLLM/SGLang.
- `llm-routing-caching-and-cost-optimization` — cost/latency optimization across providers.
