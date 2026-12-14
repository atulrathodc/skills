---
name: guardrails-and-content-moderation
description: Build low-latency production input/output guardrails for AI apps — PII/secret scrubbing, prompt-injection classifiers, groundedness checks, topic boundaries, and tool-call policy enforcement.
triggers: [guardrails, content moderation, pii redaction, nemo guardrails, llama guard, shieldgemma, presidio, input filter, output filter, safety filter]
aliases: [guardrails, ai-guardrails, content-moderation]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Guardrails & Content Moderation

Production AI guardrails must be **fast, layered, deterministic where possible, and measurable** — never a single slow LLM call tacked onto the end.

## 1. Layered Guardrail Architecture
1. **Deterministic Fast Path (< 5ms)**:
   - Regex & entropy scanners for API keys, JWTs, private keys, SSNs, credit cards (Luhn check), and blocked patterns.
   - Structural limits: max prompt length, max tool calls per turn, URL/domain allowlists (SSRF prevention), SQL/shell AST checks.
2. **Specialized Small Classifiers (15–50ms, run in parallel)**:
   - Prompt-injection / jailbreak detectors on untrusted user inputs and retrieved RAG chunks.
   - Toxicity / self-harm / policy-violation classifiers (Llama Guard, ShieldGemma, provider moderation APIs).
   - PII NER + tokenization (e.g., Microsoft Presidio) to mask PII before external LLM calls and re-hydrate only for authorized recipients.
3. **Output & Tool-Call Policy Gate**:
   - **Groundedness / Citation Check**: verify high-stakes claims (medical, legal, financial, support policies) are supported by retrieved context before displaying.
   - **Action Confirmation Gate**: require explicit human approval for irreversible or external side effects (sending emails, deleting data, charging cards, running destructive commands).

## 2. Latency & Failure-Mode Design
- Run input guardrails **concurrently** with speculative retrieval/embedding where safe, and stream output tokens through a sliding-window buffer so unsafe generations can be aborted mid-stream.
- Decide explicitly per check whether it is **fail-closed** (security, PII leak, destructive tool calls) or **fail-open with alert** (non-critical tone/style checks) if the classifier times out.

## 3. Verification
- Evaluate both **True Positive Rate (recall on attacks/violations)** and **False Positive Rate (over-refusal on benign domain prompts)** — an overly aggressive guardrail breaks real users.
- Log every trigger with rule ID, latency, and redacted snippet to continuously tune thresholds.

## Related skills
- `prompt-injection` — indirect & direct injection attack vectors.
- `red-teaming` — adversarial testing of guardrail bypasses.
- `ai-data-privacy-and-compliance` — PII vaulting, ZDR, and tenant isolation.
