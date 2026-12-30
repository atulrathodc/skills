---
name: modern-dense-transformer-architecture-training
description: Design and pretrain 2025-2026 Dense Transformer++ architectures featuring Peri-Norm / Sandwich RMSNorm, QK-Norm, GQA, SwiGLU, interleaved Local-Global SWA, Multi-Token Prediction (MTP) heads, Fill-In-The-Middle (FIM), and 4-stage mid-training curricula.
triggers: [transformer++, dense transformer, peri-norm, sandwich norm, post-norm, multi-token prediction training, fill in the middle, fim training, mid-training, untied embeddings]
aliases: [transformer-plus-plus, dense-llm-training, peri-norm-transformer, fim-pretraining, mtp-pretraining]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[model-size-params or training-stage]"
---

# Modern Dense Transformer++ Architecture & Multi-Stage Training Playbook

Use this skill when designing and training a modern dense Transformer (`Llama-3/4`, `Qwen3`, `Gemma-3`, `OLMo-2` class) from scratch or running a mid-training capability injection stage.

## 1. The 2025–2026 `Transformer++` Block Blueprint
Upgrade classical GPT-2 / Llama-1 blocks with five proven structural stabilization improvements:
1. **Peri-Norm / Post-Sublayer `RMSNorm` (`OLMo-2` / `Gemma-2/3` / `Chameleon`)**:
   - Classical Pre-Norm (`x = x + attn(norm(x))`) allows residual stream variance $\|x_l\|_2$ to grow unchecked across depth $l$, starving deep layers of relative update authority.
   - **Peri-Norm** wraps *both* input and sublayer output before residual addition (keeping the residual highway completely unobstructed!):
     $$h = x + \operatorname{RMSNorm}_{\text{post\_attn}}\!\Big(\operatorname{Attn}\big(\operatorname{RMSNorm}_{\text{pre\_attn}}(x)\big)\Big)$$
     $$y = h + \operatorname{RMSNorm}_{\text{post\_ffn}}\!\Big(\operatorname{SwiGLU}\big(\operatorname{RMSNorm}_{\text{pre\_ffn}}(h)\big)\Big)$$
2. **Per-Head `QK-RMSNorm` + Zero Linear Biases**: Apply `RMSNorm` to $Q$ and $K$ per head (`dim = head_dim = 128`) before `RoPE`, and set `bias=False` on all `QKV`, `O`, and `SwiGLU` projections (improves throughput and length extrapolation).
3. **Interleaved `5:1` Local `SWA` + Global Full-Attention (`Gemma-3` Pattern)**:
   - Make 5 of every 6 layers local Sliding-Window (`W = 1024`, moderate `rope_theta = 10_000`) and every 6th layer Global Full-Attention (`rope_theta = 1_000_000+` or `NoPE`) — slashes long-context KV cache by $> 75\%$ with zero retrieval loss!
4. **Tied vs Untied Embeddings**: **Tie** `embed_tokens.weight` and `lm_head.weight` on compact models ($\le 3\text{B}$, where $150\text{K} \times 2048$ vocab accounts for $15\text{–}30\%$ of total parameters!), and **untie** at $\ge 7\text{B}$ (initializing `lm_head` with smaller std $\sigma / \sqrt{d}$).
5. **Sequential Multi-Token Prediction (`MTP`) Auxiliary Training Module**:
   - Attach $D = 1\text{–}2$ lightweight sequential causal Transformer blocks at the top during pretraining: step $k$ concatenates `[RMSNorm(h_{t}^{k-1}); RMSNorm(Embed(x_{t+k}))]`, projects to $d_{\text{model}}$, runs 1 Transformer block, and reuses the **shared `lm_head`** to predict $x_{t+k+1}$ (`loss = L_main + (λ / D) * sum(L_mtp)` with $\lambda \approx 0.1\text{–}0.3$). Forces representations to plan multiple tokens ahead **and** doubles as a native speculative drafter at inference (or can be dropped cleanly for zero extra serving params)!

## 2. Joint Pre-Training Objectives (`CLM` + `FIM` + Document Isolation)
- **Fill-In-The-Middle (`FIM` — Mandatory for Any Code / Editing Model)**:
  - Transform `50%` of code/markdown documents on the fly by splitting at random character/AST spans into `(prefix, middle, suffix)` under **PSM (`<fim_prefix> P <fim_suffix> S <fim_middle> M <eos>`)** and **SPM** (`50/50` mix), computing standard causal next-token loss across the rearranged sequence — teaches bidirectional code infilling at **zero** perplexity tax on standard left-to-right generation!
- **Intra-Document `cu_seqlens` Masking**: Pack tokenized documents to `100%` utilization without padding, resetting `position_ids` and causal attention masks at `<eos>` boundaries.

## 3. Four-Stage Pretraining & Mid-Training Curriculum
1. **Stage 1 (Bulk Foundation, ~75% tokens, `seq=4096`, `WSD` Stable LR)**: Broad deduplicated web, multilingual, books, and code.
2. **Stage 2 (Mid-Training Reasoning & STEM Surge, ~15% tokens)**: Upsample math, code execution traces, synthetic textbook QA, and structured reasoning formats while keeping LR stable or gently stepping down.
3. **Stage 3 (Long-Context `ABF` Expansion, ~5% tokens, `seq=32K -> 128K`)**: Raise global `rope_theta` (`10K -> 1M+`) on `60%` long + `40%` short mix.
4. **Stage 4 (High-Purity Cooldown & Soup, final ~5% tokens)**: Linear / `1-sqrt` LR decay to `0` on verified highest-tier data + average final 5–8 cooldown checkpoints.

## 4. Verification
- Run a 50M–150M proxy end-to-end across all 4 stages first; verify `<fim_middle>` infilling loss converges cleanly alongside standard `CLM` validation perplexity, and check residual norm growth across layers $1..L$ stays bounded.

## Related skills
- `optimizer-stabilization-and-convergence-techniques` — `Muon` + `AdamW` and `WSD` cooldown math.
- `speculative-and-parallel-decoding` — serving pretrained `MTP` heads for $2\times$ faster lossless decode.
