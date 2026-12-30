---
name: discrete-token-autoregressive-world-models
description: Build discrete spatiotemporal token World Models (IRIS, Delta-IRIS temporal-residual tokenizers, Genie-1 ST-Transformer MaskGIT, Cosmos-AR, and Multi-Scale VAR World Simulators) for crisp dynamics, small-object fidelity, and KV-cached rollouts.
triggers: [iris world model, delta-iris, discrete world model, tokenized world model, maskgit world model, st-transformer, spatiotemporal maskgit, temporal delta tokenizer, autoregressive video world model]
aliases: [discrete-world-model, iris-delta-iris, tokenized-world-simulator, maskgit-world-model, autoregressive-world-model]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[delta-iris|st-maskgit|fsq-tokenizer|var-multiscale]"
---

# Discrete Spatiotemporal Token & `MaskGIT` World Models (`IRIS`, `Δ-IRIS`, `Genie-1`) Playbook

Use this skill when modeling environments with sharp discrete state transitions, small fast-moving entities (cursors, projectiles, UI widgets, arcade/board mechanics), or unified LLM-compatible discrete token streams (`(obs_tokens, action_token, reward_token, done_token)`).

## 1. Why Naive Per-Frame `VQ-VAE` Blurs Small Objects (And How `Δ-IRIS` Fixes It)
1. **The Per-Frame Token Budget Bottleneck**:
   - Encoding each frame independently into $K = 16 \times 16 = 256$ discrete `VQ` tokens forces an autoregressive Transformer to generate $256$ sequential steps *per single environment frame* ($2,560$ tokens for just 10 steps!) while wasting $95\%$ of codebook entropy re-describing static walls/backgrounds and erasing 3-pixel critical sprites (ball in Breakout, mouse cursor in OS GUI)!
2. **`Δ-IRIS` (Temporal-Delta Discrete World Modeling — $8\text{–}10\times$ Faster & Razor-Sharp!)**:
   - Condition the discrete Encoder & Decoder explicitly on the **previous continuous frame/features $o_{t-1}$** so discrete codes $z_t^{\Delta} \in \{1..V\}^M$ ($M = 16\text{–}32$ tokens/frame instead of $256$!) quantize **only the inter-frame unpredictable state change** between $o_{t-1}$ and $o_t$!
   - **Codebook Choice**: Replace unstable EMA `VQ-VAE` with **`FSQ` / `LFQ`** (or low-dim $L_2$-normalized cosine `VQ` with `dim = 8–16` + max-pixel-error focal reconstruction loss so tiny high-contrast sprites get dedicated codes instead of being averaged out by $L_2$ background loss!).

## 2. Three Discrete Dynamics Architectures (Speed vs Expressivity)
1. **Flat Interleaved Causal Transformer (`IRIS` / `Δ-IRIS` — Best for Small $M \le 32$ Tokens/Frame)**:
   - Sequence layout: `[z_{t,1}, ..., z_{t,M}, a_t, r_t, d_t, z_{t+1,1}, ...]`.
   - Standard causal KV-cached `GQA` Transformer samples $z_{t+1, 1..M}$ token-by-token, capturing exact joint intra-frame pixel dependencies (if a stochastic boss teleports left or right, token $z_{t+1, 1}$ commits the branch and $z_{t+1, 2..M}$ render it coherently without blurring both modes!).
2. **Factorized Spatiotemporal `MaskGIT` (`Genie-1` `ST-Transformer` — Best for Large $H \times W$ Grids)**:
   - Generating $256\text{–}1024$ patch tokens sequentially per frame is too slow for interactive play.
   - Alternate **Spatial Bidirectional Attention** (`[B*T, H*W, D]`) and **Causal Temporal Attention** (`[B*H*W, T, D]`, injecting action $a_t$ via additive/adaLN conditioning on the temporal blocks!).
   - **Training**: Mask intra-frame tokens using a **cosine mask-scheduling ratio** $\gamma(u) = \cos(\frac{\pi}{2} u)$ ($u \sim \mathcal{U}(0, 1)$).
   - **Inference ($8\text{–}16$ Parallel Steps per Frame!)**: Initialize next frame $z_{t+1}$ to all `[MASK]`; over $S = 12$ steps, predict all logits in parallel, lock in the top-confidence schedule fraction (adding annealed Gumbel noise for diversity), and remask low-confidence patches!
3. **Next-Scale Coarse-to-Fine Autoregression (`VAR` Multi-Scale World Model)**:
   - Predict multi-scale residual token maps $1\times 1 \to 2\times 2 \to 4\times 4 \to 8\times 8 \to 16\times 16$ causally across scales (bidirectional within each scale!) — only $5$ forward steps per frame with full KV caching!

## 3. Imagination RL Training Inside Discrete Token Worlds
- Train `PPO` / `Actor-Critic` policies purely inside `IRIS`/`Δ-IRIS` KV-cached rollouts ($H = 15\text{–}20$ environment steps) using categorical `symlog` two-hot reward heads and exact Bernoulli episode-termination heads `d_t` (**mask all imagined returns strictly after the first sampled `d_t == 1` terminal token!**).

## 4. Verification
- Measure **Small-Object Recall / Pixel-Max Error** (ensure 2-pixel game/UI elements never vanish across 50 open-loop steps!), **Codebook Utilization $> 90\%$**, and frames-per-second rollout throughput with KV caching enabled.

## Related skills
- `native-omnimodal-and-vision-audio-training` — `FSQ` / `LFQ` zero-collapse discrete quantizer math.
- `diffusion-llm-and-flow-matching-training` — discrete masked diffusion (`MDLM`/`BD3-LM`) math related to `MaskGIT`.
