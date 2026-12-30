---
name: diffusion-llm-and-flow-matching-training
description: Design and train Discrete Masked & Block-Diffusion Language Models (LLaDA, MDLM, BD3-LM, Mercury) and Continuous Rectified-Flow Multimodal Diffusion Transformers (MMDiT, SiT, adaLN-Zero, 3D Causal VAE, REPA DINOv2 feature alignment).
triggers: [diffusion llm, dllm, llada, mdlm, block diffusion, bd3-lm, masked diffusion, flow matching, rectified flow, dit architecture, sit, adaln-zero, repa, representation alignment, causal 3d vae]
aliases: [diffusion-llm, llada-mdlm, block-diffusion, flow-matching-training, repa-diffusion, adaln-zero]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[dllm|block-diffusion|rectified-flow|mmdit-repa]"
---

# Discrete Diffusion LLMs (`LLaDA`/`BD3-LM`) & Continuous Flow-Matching (`MMDiT`+`REPA`) Training

Use this skill when building non-autoregressive / parallel-decoding **Discrete Diffusion Language Models (`dLLM`)** or continuous **Rectified-Flow / Diffusion Transformers (`DiT` / `MMDiT` / `SiT`)** for image, video, audio, and 3D generation.

## 1. Discrete Masked & Block-Diffusion LLMs (`MDLM`, `LLaDA`, `BD3-LM`)
Discrete diffusion replaces left-to-right causal next-token prediction with iterative parallel unmasking of `[MASK]` tokens using a **bidirectional** (or block-causal) Transformer:
1. **Exact Continuous-Time Absorbing-State NELBO Loss (`MDLM` / `LLaDA`)**:
   - For clean sequence $x_0$ of length $L$, sample masking ratio $t \in [\epsilon, 1]$ ($\epsilon = 10^{-3}$) using **low-discrepancy stratified antithetic sampling** across batch size $B$: $t_i = \big(\frac{i}{B} + u\big) \bmod 1$ (cuts Monte-Carlo gradient variance by $5\times$!).
   - Mask each token independently with probability $t$ to form $x_t$, run a **bidirectional Transformer without causal mask**, and compute **`1/t`-weighted Cross-Entropy strictly on masked positions**:
     $$\mathcal{L}_{\text{dLLM}}(\theta) = -\mathbb{E}_{t, x_t}\!\left[ \frac{1}{t} \sum_{j : x_t^{(j)} = \text{[MASK]}} \log p_\theta\!\left(x_0^{(j)} \mid x_t\right) \right]$$
   - **Carry-Over Unmasked Invariant (`SUBS` Parameterization)**: Force output logits on already-unmasked tokens $x_t^{(j)} \ne \text{[MASK]}$ to clamping one-hot $\delta_{x_t^{(j)}}$ and set `[MASK]` logit to $-\infty$ (the reverse step never re-predicts `[MASK]`)! Randomly truncate sequence lengths ($1\%$ of steps) so variable-length EOS padding doesn't bias unmasking schedules.
2. **Semi-Autoregressive `Block Diffusion` (`BD3-LM` — Best of AR + Diffusion!)**:
   - Pure full-sequence `dLLM` cannot use KV caching and fixes output length upfront. **`BD3-LM`** partitions sequences into blocks of $B_k = 16\text{–}64$ tokens: **causal attention *across* prior clean blocks** (enabling standard KV caching and arbitrary stop-on-EOS length!) + **bidirectional discrete diffusion *within* the active block** (generating $4\text{–}8$ tokens in parallel per forward step via confidence-threshold / low-entropy unmasking!).
   - *Vectorized Training Trick*: Concatenate clean sequence $x_0$ and noisy sequence $x_t$ `[x_0; x_t]` ($2L$ tokens) with a custom `FlexAttention` block-staircase mask so clean prefix blocks are reused for **all** noisy blocks in 1 forward pass!

## 2. Continuous Rectified-Flow `DiT` / `MMDiT` + `REPA` Accelerated Training
1. **Architecture Invariants (`adaLN-Zero` + `QK-Norm` + 2D/3D `RoPE`)**:
   - Condition every Transformer block on timestep + class/text vector $c$ via `adaLN-Zero`: $(\gamma_1, \beta_1, \alpha_1, \gamma_2, \beta_2, \alpha_2) = \operatorname{Linear}(\operatorname{SiLU}(c))$, applying $x \leftarrow x + \alpha_1 \odot \operatorname{Attn}(\gamma_1 \odot \operatorname{LN}(x) + \beta_1)$.
   - **CRITICAL Init**: Zero-initialize the final `adaLN` linear weight & bias (**$\alpha_1 = \alpha_2 = 0$ at step 0**) and final patch decoder linear layer! Without `adaLN-Zero`, deep `DiT` models fail to train stably past 24 layers.
2. **Resolution-Shifted Optimal-Transport Flow-Matching Loss**:
   - Interpolate $x_t = (1 - t) x_{\text{data}} + t \epsilon$ ($\epsilon \sim \mathcal{N}(0, I)$) and regress velocity $\|v_\theta(x_t, t) - (\epsilon - x_{\text{data}})\|_2^2$.
   - **Resolution Time-Shift (`SD3` / `Flux` / `Wan`)**: High-resolution grids ($N$ pixels/tokens vs base $N_0$) retain massive redundant spatial correlation at $t = 0.5$! Sample $t_{\text{raw}} = \sigma(\mathcal{N}(0, 1))$ (Logit-Normal) and shift toward noise via $t = \frac{s \cdot t_{\text{raw}}}{1 + (s - 1) t_{\text{raw}}}$ where shift $s = \sqrt{N / N_0} \in [1.0, 3.0]$!
3. **`REPA` (Representation Alignment — $5\text{–}17\times$ Faster Diffusion Convergence!)**:
   - Early DiT training spends $80\%$ of compute slowly discovering semantic features from noisy inputs. Project an intermediate DiT layer's patch tokens ($l \approx 8$) through a tiny 2-layer MLP and add $+ 0.5 \cdot \big(-\cos\_\text{sim}(\text{MLP}(h_l),\; \text{DINOv2}(x_{\text{clean}}))\big)$ during training (discarding the MLP & DINOv2 at inference!).

## 3. Verification
- **dLLM**: Verify loss on unmasked positions is strictly `0.0`, test low-confidence remasking vs top-$k$ confidence parallel decoding (`steps = L/4` vs `L`), and check infilling accuracy.
- **Flow/DiT**: Track EMA (`0.9999`) validation velocity loss across fixed quartile time bins $t \in \{0.1, 0.3, 0.5, 0.7, 0.9\}$ (aggregate average loss hides single-timestep regressions!) and fixed-seed Euler 25-step FID/visual grids.

## Related skills
- `cross-multimodal-and-diffusion-attention` — `MMDiT` separate-modality `QK-RMSNorm` joint attention.
- `multimodal-diffusion-and-embedding-finetuning` — downstream `LoRA` / `OFT` fine-tuning on pretrained Flow models.
