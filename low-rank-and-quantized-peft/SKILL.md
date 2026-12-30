---
name: low-rank-and-quantized-peft
description: Train and merge advanced low-rank, magnitude-decomposed, SVD-initialized, and quantized adapters (rsLoRA, LoRA+, DoRA, PiSSA, OLoRA, QLoRA, LoftQ, AdaLoRA, VeRA, GaLore) without rank collapse or quantization merge drift.
triggers: [rslora, lora+, lora plus, dora, weight decomposed lora, pissa, olora, loftq, adalora, vera, galore, lora merge, rank collapse, target_modules]
aliases: [rslora, lora-plus, pissa, loftq, galore, advanced-lora, vera]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[rslora|lora+|dora|pissa|loftq|galore]"
---

# Advanced Low-Rank, SVD-Initialized & Quantized PEFT Playbook

Use this skill when standard `LoRA` underfits on complex reasoning/domain shifts, collapses at high rank ($r \ge 64$), loses accuracy under 4-bit quantization (`QLoRA`), or needs zero-adapter full-rank memory efficiency (`GaLore`).

## 1. Upgrading Standard `LoRA` (`rsLoRA`, `LoRA+`, `DoRA`)
1. **`rsLoRA` (Rank-Stabilized LoRA — Mandatory for $r \ge 32$)**:
   - Standard LoRA scales updates by $\frac{\alpha}{r} B A$, which shrinks per-column gradient scale by $1/r$ and causes high-rank adapters ($r = 64, 128, 256$) to learn **no better than $r = 16$**!
   - Enable `use_rslora=True` ($\Delta W = \frac{\alpha}{\sqrt{r}} B A$): keeps forward/backward variance invariant across all ranks so increasing $r$ monotonically improves capacity on dense tasks.
2. **`LoRA+` (Asymmetric $A$ vs $B$ Learning Rates)**:
   - Because $B = 0$ and $A \sim \mathcal{N}(0, \sigma^2)$ at step 0, identical learning rates on $A$ and $B$ cause sluggish feature learning in wide networks. Set **$\text{lr}_B = \lambda \cdot \text{lr}_A$ with $\lambda \in [4, 16]$** (e.g., $\text{lr}_A = 5\times 10^{-5},\; \text{lr}_B = 4\times 10^{-4}$) for $1.5\text{–}2\times$ faster convergence.
3. **`DoRA` (Weight-Decomposed Low-Rank Adaptation)**:
   $$W' = m \odot \frac{W_0 + s \cdot B A}{\|W_0 + s \cdot B A\|_c}$$
   - Decouples column-norm magnitude vector $m \in \mathbb{R}^{1 \times d_{\text{out}}}$ from directional low-rank updates, closely matching Full-FT's negative magnitude-direction correlation even at low ranks ($r = 8\text{–}16$). Note: detach the norm denominator's extra memory graph (`ephemeral_gpu_offload` / fused DoRA kernel) if activation VRAM rises $\sim 15\%$.

## 2. Principal-Subspace & Quantization-Aware Initialization (`PiSSA`, `LoftQ`)
- **`PiSSA` (Principal Singular Values & Singular Vectors Adaptation)**:
  - Instead of random $A$ and zero $B$ (which wastes early steps finding principal gradient directions), compute SVD of $W_0 = U \Sigma V^T$, initialize trainable $A, B$ from the **top-$r$ principal singular values/vectors**, and freeze the **residual** $W_{\text{res}} = W_0 - s B_0 A_0$!
  - *Crucial Serving Rule*: When merging or swapping a `PiSSA` adapter, merge onto **`W_res`**, **NOT** original `W_0` (or convert `PiSSA` back to a standard $\Delta W = W_{\text{trained}} - W_0$ delta adapter upon save via `convert_pissa_to_lora` so standard vLLM/S-LoRA multi-adapter servers can load it onto stock $W_0$!).
- **`QLoRA` + `LoftQ` (Eliminating 4-Bit Quantization Gap)**:
  - Standard NF4 `QLoRA` quantizes $W_0 \to Q(W_0)$ with $B=0$, baking NF4 quantization error permanently into the frozen base (`2-bit` / `3-bit` or hard reasoning tasks degrade).
  - **`LoftQ`** alternates $T=5$ steps of $Q_t = \text{quant}_{\text{NF4}}(W_0 - B_{t-1} A_{t-1})$ and rank-$r$ SVD on $(W_0 - Q_t)$ so $Q(W_{\text{res}}) + B_0 A_0 \approx W_0$ at step 0!
  - **Safe `QLoRA` Merge Pipeline**: **NEVER** merge $B A$ directly into 4-bit quantized tensors! Load the **original unquantized BF16/FP16 base model** on CPU/GPU, merge $W_{\text{merged}} = W_{\text{bf16}} + s B A$ in FP32/BF16, save, and run clean post-training quantization (`AWQ` / `GPTQ` / `GGUF` / `MLX 4-bit`) from scratch.

## 3. Ultra-Compact & Optimizer-Subspace Variants (`VeRA`, `GaLore`)
- **`VeRA`**: Freezes shared seeded Kaiming random matrices $A, B$ across all layers (regenerated on the fly from PRNG seed — $0$ disk bytes!) and trains only tiny diagonal scaling vectors $d, b$ ($10\times$ smaller checkpoints than LoRA).
- **`GaLore` (Gradient Low-Rank Projection)**: Projects full-weight gradients $G_t \in \mathbb{R}^{m \times n}$ onto a periodically updated SVD subspace $P_t^T G_t$ ($T_{\text{svd}} = 200$ steps) so **Adam moments stay rank-$r$** while **full-rank weights $W$ update directly** (ideal for pretraining or memory-capped Full-FT).

## 4. Verification
- Target **all linear projections** (`q_proj, k_proj, v_proj, o_proj, gate_proj, up_proj, down_proj`); include `embed_tokens` + `lm_head` in `modules_to_save` **only** when adding new special/domain tokens!
- Assert `max_abs_diff(logits_unmerged_adapter, logits_merged_bf16) < 1e-3` (FP32) / `2e-2` (BF16) before deploying a merged checkpoint.

## Related skills
- `lora`, `qlora`, `mlx-lora`, `mlx-qlora` — baseline single-GPU and Apple Silicon LoRA commands.
- `model-merging-and-multi-adapter-serving` — serving multiple adapters concurrently via `S-LoRA` / `vLLM`.
