---
name: llm-as-judge-and-eval-harnesses
description: Build production AI evaluation harnesses and calibrated LLM-as-a-Judge graders — golden datasets, binary/rubric grading, bias mitigation, human-alignment metrics (Cohen's kappa), and CI/CD eval gates.
triggers: [eval harness, llm-as-a-judge, llm judge, rubric, golden dataset, cohen kappa, pairwise eval, eval gate, promptfoo, deepeval, ragas, braintrust, eval flywheel]
aliases: [llm-judge, eval-harness, ai-evals]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# LLM-as-a-Judge & Production Eval Harnesses

"Vibes-based" testing breaks as soon as you change a prompt, chunking strategy, or model version. Build an automated, calibrated eval harness before iterating.

## 1. Three-Tier Eval Pyramid
1. **Deterministic Code Assertions (Fastest, Free)**: JSON Schema validity, regex/format checks, tool-call argument checks, latency/token ceilings, exact-match/unit tests, SQL/code execution checks. Always use these before calling an LLM judge.
2. **Calibrated LLM-as-a-Judge (Scalable Semantic Grading)**: grade faithfulness/groundedness, instruction adherence, tone, completeness, and safety using explicit, concrete rubrics.
3. **Human Expert Review (Ground Truth Anchor)**: label a stratified 50–200 example calibration set to measure and align your automated judges.

## 2. Designing Unbiased LLM Judges
- **Prefer binary Pass/Fail criteria over 1–5 Likert scales**: decompose quality into crisp, independent boolean checks (e.g., `cites_source`, `no_hallucinated_numbers`, `answers_all_parts`) — binary judges have much higher human agreement and clearer failure diagnostics.
- **Require reasoning before verdict**: have the judge output `{ rationale, pass }` with `rationale` first.
- **Mitigate known judge biases**:
  - *Position bias* (pairwise A vs B): run both `(A, B)` and `(B, A)` orders and treat disagreements as ties.
  - *Verbosity bias*: explicitly penalize filler and avoid rewarding length.
  - *Self-preference bias*: use a different model family as judge when evaluating your primary model.
- **Measure judge alignment**: compute **Cohen's κ** (or precision/recall/F1 on failures) against human labels; iterate on the judge rubric until `κ >= 0.75–0.80` before trusting it in CI.

## 3. Production Trace-to-Eval Flywheel
- Continuously promote real production failures (user thumbs-down, retries, escalations, guardrail blocks) into a versioned **regression suite** (anonymized).
- Run fast smoke evals on every PR (blocking merges on regressions > threshold) and full eval suites nightly or before model/prompt promotions.

## 4. Verification
- Run the harness twice with fixed seeds to confirm low variance (< 2% score drift), verify deliberate bad outputs fail the gate, and publish a diff table (pass rate, latency, cost) per run.

## Related skills
- `llm-evaluation` — benchmark suites and metric definitions.
- `agent-evaluation` — trajectory and multi-step tool-use evaluation.
- `prompt-engineering-and-versioning` — gating prompt deployments with evals.
