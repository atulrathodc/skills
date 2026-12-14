---
name: structured-outputs-and-constrained-decoding
description: Design reliable JSON Schema structured outputs, grammar-constrained decoding (XGrammar, Outlines, llguidance), and Pydantic/Zod validation-repair loops for production LLM applications.
triggers: [structured outputs, constrained decoding, json schema, response_format, xgrammar, outlines, llguidance, pydantic, zod, strict mode, guided decoding]
aliases: [structured-outputs, constrained-decoding, guided-decoding]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Structured Outputs & Constrained Decoding

Use this skill whenever an LLM must emit machine-consumable JSON, typed tool arguments, enums, or DSLs reliably in production.

## 1. Choose the Right Enforcement Layer
1. **Provider Strict Structured Outputs** (`response_format: { type: "json_schema", json_schema: { strict: true, ... } }`, Gemini `responseSchema`, Anthropic tool-use strict mode): use first for hosted APIs — guarantees schema-valid JSON at token-sampling time.
2. **Local Guided Decoding Engines** (vLLM / SGLang with **XGrammar**, **Outlines**, or **llguidance**): compile JSON Schema, regex, or Lark CFG into a token mask on the logit processor with near-zero per-token overhead after grammar caching.
3. **Validation + Bounded Repair Loop** (Pydantic v2 / Zod): always validate parsed output at runtime even when strict mode is enabled (semantic invariants like `endDate >= startDate` or valid foreign keys cannot be expressed in JSON Schema alone). Cap repair retries at 1–2 with the exact validation error fed back.

## 2. Schema Design Rules That Prevent Silent Failure
- **Keep schemas flat and shallow**: deeply nested `anyOf`/`oneOf` unions and recursive `$ref`s slow FSM compilation and increase schema-rejection errors across providers.
- **Put reasoning/explanation fields BEFORE the final decision field** (e.g., `reasoning` → `verdict` or `confidence`): autoregressive models cannot retroactively justify a label already emitted.
- **Explicitly bound enums and nullable fields**: require `"additionalProperties": false` and list all keys in `required` (using `type: ["string", "null"]` for optional values) to satisfy strict-mode compilers.
- **Avoid regex lookaheads/backreferences**: finite-state constrained decoders only support regular expressions without backtracking.
- **Never overload string fields with mini-DSLs** when typed fields or enums work cleanly.

## 3. Latency & Quality Trade-Offs
- Cache compiled grammars by schema hash; avoid dynamically generating unique schemas per request (causes cold-start TTFT spikes).
- Watch for **reasoning degradation** under rigid constraints: if a task needs multi-step reasoning, separate thinking (native reasoning tokens or a `rationale` string field) from the structured payload.
- Test streaming partial JSON parsers (`partial-json`, `zod-stream`) when rendering structured UI outputs incrementally.

## 4. Verification
- Run schema-conformance tests across edge cases (empty lists, Unicode/escaped quotes, missing optional fields, max-length strings, adversarial inputs).
- Assert 100% parse + Pydantic/Zod validation rate on a held-out eval set, and measure P50/P95 TTFT before and after enabling grammar constraints.

## Related skills
- `function-calling` — tool-call argument schemas and dispatch.
- `llm-app-integration` — resilient client wrappers, timeouts, and retries.
- `llm-as-judge-and-eval-harnesses` — grading structured extraction accuracy.
