---
name: llm-routing-caching-and-cost-optimization
description: Engineer LLM gateways with complexity-based model routing, cascading fallbacks, prompt-cache hit optimization, semantic caching, batch APIs, and per-tenant token FinOps budgets.
triggers: [llm routing, model router, semantic cache, prompt cache, cost optimization, finops, model cascade, litellm, fallback, batch api, token budget]
aliases: [llm-routing, llm-finops, semantic-caching]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# LLM Routing, Caching & Cost Optimization

Cut inference spend 50–85% and improve P95 latency without sacrificing quality on hard tasks.

## 1. Model Routing & Cascading
- **Task-Tier Routing**: classify requests (via lightweight rules, embeddings, or a tiny classifier) into tiers — e.g. Tier 1 (fast/cheap mini/flash models for extraction, classification, formatting), Tier 2 (mid-tier for standard coding/synthesis), Tier 3 (frontier reasoning models for complex architecture, multi-hop debugging, or high-stakes decisions).
- **Confidence Cascading**: attempt Tier 1 first with structured confidence / verifier checks; escalate to Tier 3 only when validation fails or uncertainty is high.
- **Provider Resilience**: configure circuit breakers, exponential backoff with jitter on `429`/`529`/`5xx`, and cross-provider/region failover while pinning equivalent schema & capability contracts.

## 2. Multi-Layer Caching
1. **Exact Response Cache** (Redis/SQLite keyed by `hash(model, system_prompt, tools, messages, temperature=0)`): instant 0-cost hits for deterministic workflows and CI tests.
2. **Provider Prompt Caching** (Anthropic `cache_control`, OpenAI/Gemini implicit & explicit context caching): keep static system instructions + tool definitions + shared docs in an immutable prefix (>1024–2048 tokens) to cut input token costs 50–90%.
3. **Semantic Cache** (embedding similarity >= 0.95–0.97 + strict tenant & permission namespace): useful for FAQ/support/lookup workloads — NEVER share semantic caches across tenants or user-specific private data, and always set explicit TTL + version invalidation.

## 3. Batch APIs & Token Hygiene
- Route offline jobs (evals, nightly classification, dataset labeling, document indexing) to provider **Batch APIs** for ~50% cost savings.
- Cap `max_tokens` per task, trim verbose tool outputs, and enforce per-tenant daily/monthly token & spend quotas with soft alerts (80%) and hard circuit breakers (100%).

## 4. Verification
- Benchmark cost per 1,000 requests, P95 latency, and eval accuracy delta between baseline (single frontier model) and routed + cached pipeline before production cutover.

## Related skills
- `context-engineering` — prefix ordering for maximum KV/prompt cache hit rates.
- `llm-observability-and-tracing` — tracking cost per task and cache-hit ratios.
- `inference-optimization` — self-hosted engine throughput tuning.

## 5. Mini ModelOptimizer & CostGovernor Rules
- **Complexity Scoring (`ModelOptimizer.routeTask`)**: Starts at `base = 30`; subtracts `-20` for trivial edits (typo, rename, lint, README) and `-10` for single-file unit tests; adds `+40` for architecture, concurrency/deadlocks, or security/CVE work, `+30` for DB migrations, distributed systems, or AST/compiler refactors, and `+20` when `contextTokenEstimate > 20,000`.
- **Tier Mapping**: `TRIVIAL` / `MODERATE` -> `FAST` tier; `COMPLEX` -> `STANDARD` tier; `CRITICAL` -> `FRONTIER` tier.
- **Spend Governance (`CostGovernor`)**: Default budget ceiling `DEFAULT_MAX_COST_USD = 10.0` with warning threshold at `70%` (`DEFAULT_WARN_RATIO = 0.7`). Pair with `ContextOptimizer` AST pruning before escalating tiers.
