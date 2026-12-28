---
name: llm-capability-and-routing-tuning
description: Configure and troubleshoot Mini's 10-role LLM routing, L1-L3 subagent tiers, ModelCapabilityRegistry quirks, JSON tool-mode fallback, and local/relay thinking flags.
aliases: [llm-tuning, role-routing, json-tool-mode]
triggers: [tool_use_failed, JSON tool mode, enable_thinking, roleConfig, modelCapabilities]
allowed-tools: Read, Grep, Edit, Bash
argument-hint: "[model-id|role]"
paths: ["src/llm/**", ".env"]
---

# Mini 10-Role LLM Routing & Capability Tuning

## 1. Ten Operational Roles & `L1`-`L3` Tiers (`src/llm/roleConfig.ts`)
Roles: `agent`, `subagent`, `explore`, `planning`, `editing`, `analysis`, `verification`, `hypothesis`, `embeddings`, `compaction`, plus `L1_SUBAGENT_*` -> `L2_SUBAGENT_*` -> `L3_SUBAGENT_*` escalation tiers.

## 2. Critical Provider & Model Traps (`src/llm.ts`, `modelCapabilities.ts`)
- **`tool_use_failed` != Unsupported Tools**: Never downgrade a native-tool model to JSON tool mode on `tool_use_failed` (malformed arguments on one turn) — only switch on genuine `"tools not supported"` capability errors, or you trigger infinite HTTP 400 fallback loops.
- **Thinking Toggles**: Use `thinking: { type: "disabled" }` on DeepSeek APIs; pass `chat_template_kwargs.enable_thinking = false` **only** on local Qwen/oMLX/vLLM endpoints (`:11434`, `:1234`, `:8000-8002`, `:8080`) because cloud OpenAI-compatible relays reject unknown body keys with HTTP 400.
- **Null Content HTTP 422**: Keep `emptyContentNullFor` enabled only for strict backends; vLLM/TGI/SGLang return HTTP 422 if assistant `content` is `null` instead of `""`.
