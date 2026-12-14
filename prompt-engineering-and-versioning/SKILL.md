---
name: prompt-engineering-and-versioning
description: Author, version, test, and programmatically optimize production prompts using structural delimiters, few-shot exemplar selection, DSPy/MIPROv2, and CI regression gates.
triggers: [prompt engineering, prompt versioning, prompt optimization, dspy, mipro, few-shot, system prompt, prompt registry, prompt regression]
aliases: [prompt-engineering, dspy, prompt-ops]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Prompt Engineering & Versioning

Treat production prompts as **versioned, tested code artifacts** — never as unversioned inline strings edited blindly.

## 1. Production Prompt Architecture
- **Explicit structural delimiters**: separate instructions, untrusted user/retrieved data, and output contracts using clear XML tags (`<instructions>`, `<context>`, `<user_input>`) or Markdown sections so models never confuse data with commands.
- **Positive, concrete contracts**: state exact input/output formats, edge-case rules, refusal/fallback behavior, and explicit uncertainty handling rather than vague admonitions ("be accurate", "try your best").
- **Dynamic few-shot selection**: when 3–5 examples meaningfully lift accuracy, retrieve the most semantically similar verified examples at runtime rather than hardcoding stale examples.
- **Model-specific calibration**: frontier reasoning models need concise goal/constraint specs (over-prescribing step-by-step CoT can hurt them), while smaller/local models benefit from explicit schemas, tight formatting templates, and concrete examples.

## 2. Prompt Versioning & Registry
- Store prompts in version-controlled files (YAML/JSON/MD templates) or a prompt registry with immutable semantic versions (`v1.4.0`), owner metadata, target model, temperature, and schema hash.
- Log `prompt_id` and `prompt_version` on every production LLM trace so regressions can be bisected immediately.
- Support canary / A/B traffic splitting between prompt versions before full rollout.

## 3. Programmatic Prompt Optimization (DSPy / MIPROv2 / GEPA)
- Once you have a deterministic metric or calibrated judge + 50–300 labeled examples, stop hand-tweaking adjectives and run programmatic optimization (`DSPy` `BootstrapFewShot`, `MIPROv2`, or evolutionary prompt search).
- Split data strictly into `train` / `val` / `test` (never optimize on your final test set) and pin random seeds for reproducibility.

## 4. Model Migration & CI Gates
- Never swap underlying model versions (e.g., snapshot upgrades or provider switches) without re-running the full prompt regression suite.
- Gate prompt PRs in CI on: schema validity rate, task accuracy delta, latency/token-count budget, and safety/injection resistance.

## Related skills
- `llm-as-judge-and-eval-harnesses` — building the eval datasets and judges that gate prompt changes.
- `structured-outputs-and-constrained-decoding` — enforcing output schemas deterministically.
- `context-engineering` — organizing prompt prefixes for KV-cache reuse.
