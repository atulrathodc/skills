---
name: llm-observability-and-tracing
description: Instrument production LLM and multi-agent systems with OpenTelemetry GenAI traces, token/latency/cost metrics, PII-redacted prompt capture, and online evaluation pipelines (Langfuse, Phoenix, LangSmith, Weave).
triggers: [llm observability, tracing, opentelemetry, gen_ai, langfuse, arize phoenix, langsmith, weave, ttft, tpot, agent traces, token telemetry]
aliases: [llm-observability, llm-tracing, genai-otel]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# LLM Observability & Tracing

Standard APM tools only tell you an HTTP call returned 200 — they cannot tell you why an agent looped, hallucinated, blew its token budget, or missed prompt caching.

## 1. Span Hierarchy & OpenTelemetry GenAI Conventions
Emit structured OpenTelemetry spans following `gen_ai.*` semantic conventions:
- **Root Trace**: `session_id`, `user_id` (pseudonymized), `prompt_version`, `release_sha`, `tenant_id`.
- **Child Spans**:
  - `gen_ai.chat` / `gen_ai.generate`: `gen_ai.system`, `gen_ai.request.model`, `gen_ai.usage.input_tokens`, `gen_ai.usage.output_tokens`, `gen_ai.usage.cache_read_input_tokens`, `ttft_ms`, `tpot_ms`, `finish_reason`, `cost_usd`.
  - `retrieval`: query, index name, top-K, scores, filter selectivity, latency.
  - `tool_call`: tool name, argument hash, duration, success/error class, retry count.
  - `guardrail`: check name, pass/block verdict, latency overhead.

## 2. PII Redaction & Payload Hygiene
- **Never log raw secrets, API keys, JWTs, or unredacted PII** into trace backends. Scrub emails, SSNs, credit cards, and auth headers in a SpanProcessor *before* export.
- Truncate or off-load oversized base64 images/audio and >32 KB tool outputs to object storage, storing only signed references in spans.

## 3. Production Dashboards & Alerts
Track these four golden AI SRE signals:
1. **Latency**: P50/P95 TTFT (time to first token) and end-to-end turn latency (separate streaming vs non-streaming).
2. **Cost & Efficiency**: cost per completed task, cache-read hit ratio, tokens per tool step, and wasted tokens on retries/loops.
3. **Reliability**: 429/5xx provider error rate, JSON schema failure rate, tool failure rate, and max-step/loop-guard triggers.
4. **Quality (Online Evals)**: sample 2–10% of production traces asynchronously into groundedness, refusal, and user-feedback (thumbs up/down, copy/edit/regenerate) monitors.

## 4. Verification
- Trigger a multi-step agent run with at least one retrieval and one tool call, inspect the exported trace tree, and confirm parent-child span linking, accurate token/cost math, and zero leaked secrets/PII.

## Related skills
- `observability` — general backend metrics, logs, and distributed tracing.
- `llm-as-judge-and-eval-harnesses` — converting production traces into regression datasets.
- `llm-routing-caching-and-cost-optimization` — acting on cost and cache-hit telemetry.
