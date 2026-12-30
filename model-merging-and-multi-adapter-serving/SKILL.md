---
name: model-merging-and-multi-adapter-serving
description: Merge specialist fine-tuned checkpoints at zero GPU training cost (Task Arithmetic, SLERP, TIES-Merging, DARE-TIES, Breadcrumbs, FrankenMoE upcycling) and serve hundreds of concurrent LoRA adapters via S-LoRA / vLLM / Punica segmented GEMMs.
triggers: [model merging, mergekit, slerp, ties merging, dare merging, task arithmetic, model soup, frankenmoe, multi-lora, s-lora, punica, multi-adapter serving, adapter hot-swap]
aliases: [weight-merging, ties-merging, dare-merging, slerp-merge, task-arithmetic, multi-lora-serving]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[slerp|dare-ties|task-arithmetic|frankenmoe|multi-lora]"
---

# Model Merging (`SLERP`, `DARE-TIES`) & Multi-Adapter Serving Playbook

Use this skill when combining multiple task-specialist fine-tunes (e.g., Code + Math + Instruction + Safety) from a shared ancestor into one checkpoint without gradient training (`mergekit`), upcycling dense specialists into an MoE, or serving dozens/hundreds of per-tenant `LoRA` adapters concurrently in production.

## 1. Weight-Space Model Merging Algorithms (Shared Base Model Required!)
Let $W_{\text{base}}$ be the common ancestor checkpoint and $\tau_k = W_k - W_{\text{base}}$ be task vector $k$:
1. **`SLERP` (Spherical Linear Interpolation — Best for 2 Close Full-FT Models)**:
   $$\operatorname{SLERP}(W_1, W_2; t) = \frac{\sin((1 - t)\Omega)}{\sin\Omega} W_1 + \frac{\sin(t\Omega)}{\sin\Omega} W_2$$
   - Interpolates along the hyperspherical arc so intermediate weight norms don't shrink toward zero like naive linear $(1-t)W_1 + t W_2$! Fallback to linear `LERP` whenever $\sin\Omega < 10^{-4}$ (nearly collinear tensors) to prevent `0 / 0 = NaN`! Vary $t(l)$ smoothly across depth (e.g., V-shaped curve favoring Model A in attention and Model B in MLPs).
2. **`TIES-Merging` (Trim, Elect Sign, Disjoint Merge — Best for $3+$ Competing Specialists)**:
   - Naive $\sum_k \lambda_k \tau_k$ suffers **redundant small-delta noise** and **opposite-sign cancellation** ($+0.04$ in Math vs $-0.04$ in Code $= 0.0$!).
   - `TIES` keeps top-$k\%$ (`density = 0.2–0.5`) largest magnitudes per $\tau_k$, elects the dominant sign $\gamma_i = \operatorname{sign}(\sum_k \tau_{k,i})$ per parameter, and averages **only** the task vectors matching $\gamma_i$!
3. **`DARE` + `TIES` / `DARE-Linear` (`Drop And Rescale`)**:
   - Fine-tuned deltas $\tau_k$ are remarkably redundant: randomly zero out fraction $p \in [0.7, 0.9]$ of delta entries via Bernoulli mask $m \sim \operatorname{Bernoulli}(1 - p)$ and **rescale survivors by $\frac{1}{1 - p}$** ($\tilde{\tau}_k = \frac{m \odot \tau_k}{1 - p}$ preserves exact expected dot product $\mathbb{E}[\tilde{\tau}_k x] = \tau_k x$ while eliminating $90\%$ of parameter collisions across models!).
   - *Warning*: Only apply `DARE` when $\|\tau_k\|_\infty$ is small (standard SFT/DPO deltas $< 0.05$); huge CPT deltas ($> 0.2$) diverge under $1/(1-p) = 10\times$ rescaling (`Model Breadcrumbs` masks both bottom noise *and* extreme top-$1\%$ outliers!).
4. **`FrankenMoE` / Sparse Upcycling**:
   - Average attention + norms across $E$ specialist checkpoints, place each specialist's FFN (`gate/up/down`) as an independent MoE Expert $e \in 1..E$, and initialize the Top-2 router weights via positive/negative contrastive hidden-state centroids (followed by brief router calibration).

## 2. Hard Invariants That Prevent Broken Merges
- **Common Lineage Check**: **NEVER merge two models pretrained independently from different random seeds** — permutation symmetry of hidden neurons means neuron $j$ encodes unrelated features, yielding pure random-noise gibberish!
- **Tokenizer & Embedding Shape Alignment**: If Model A has `vocab_size = 128256` and Model B added 2 chat tokens (`128258`), align/project added token rows explicitly (`mergekit` `tokenizer_source: union` or base truncation) and verify **one unified chat template** works for all merged skills! Always run merges in **FP32 math** before saving as `BF16` safetensors.

## 3. Multi-Adapter Production Serving (`S-LoRA` / `vLLM` / `Punica`)
When 50+ customers/tasks each have their own adapter, **do NOT merge 50 separate 16 GB full checkpoints**!
- Serve **one** shared frozen base model (`BF16` or `FP8`/`AWQ`) in `vLLM` (`--enable-lora --max-loras 16 --max-cpu-loras 128 --max-lora-rank 64`) or `SGLang`:
  - Continuous batches mix requests targeting *different* adapters `(req_0 -> adapter_sql, req_1 -> adapter_medical, req_2 -> base)` in one single base GEMM $Y_0 = X W_0$, plus a segmented Batched Gather-Matrix-Vector (`BGMV` / `SGMV`) kernel adding $(X_i A_{a(i)}) B_{a(i)}$ per request at $< 10\%$ latency overhead and LRU host-RAM $\leftrightarrow$ GPU-HBM hot-swapping!

## 4. Verification
- Evaluate every merged checkpoint across **all constituent specialist benchmarks simultaneously** (e.g., HumanEval + GSM8K + IFEval) and assert it Pareto-dominates naive linear averaging without format/EOS regression.

## Related skills
- `low-rank-and-quantized-peft` — `PiSSA` residual conversion and `QLoRA` dequantize-before-merge rules.
- `fine-tuning-methods-guide` — choosing between merging, multi-LoRA serving, and joint multi-task SFT.
