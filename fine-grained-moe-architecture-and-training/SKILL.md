---
name: fine-grained-moe-architecture-and-training
description: Design and train modern Fine-Grained + Shared-Expert Mixture-of-Experts (MoE) architectures (DeepSeek-V3, Qwen3-MoE, Llama-4 style) with Auxiliary-Loss-Free Dynamic Bias Routing, Dropless Grouped GEMMs, Node-Limited EP, and Dense-to-MoE Sparse Upcycling.
triggers: [fine-grained moe, shared expert, auxiliary loss free, load balancing bias, dropless moe, megablocks, grouped gemm, expert capacity, router collapse, sparse upcycling, node limited routing]
aliases: [fine-grained-moe, shared-expert-moe, aux-loss-free-moe, sparse-upcycling-training, dropless-moe]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[total-params, active-params, or num-experts]"
---

# Fine-Grained & Shared-Expert Mixture-of-Experts (`MoE`) Architecture & Training

Use this skill when designing, upcycling, or training sparse Mixture-of-Experts models that deliver $4\text{–}10\times$ higher knowledge capacity per active training/inference FLOP than dense models.

## 1. Modern Fine-Grained + Shared-Expert Architecture Rules
1. **Fine-Grained Expert Segmentation ($N_E = 64\text{–}256$, Top-$K = 6\text{–}8$) Beats Coarse $8$-Expert Top-$2$**:
   - Instead of $8$ full-sized $d_{\text{ff}}$ experts with Top-$2$ routing (`Mixtral`), subdivide expert FFN width by $m \in \{4, 8\}$ ($d_{\text{expert}} = d_{\text{ff}} / m$, aligned to `128`/`256` multiples!) and activate $m \cdot 2$ experts per token: combinatorial specialization rises from $\binom{8}{2} = 28$ to $\binom{64}{8} > 4.4 \times 10^9$ combinations at **identical active FLOPs**!
2. **Dedicated Always-On Shared Expert(s) ($N_S = 1\text{–}2$)**:
   $$\operatorname{FFN}_{\text{MoE}}(u_t) = \sum_{s=1}^{N_S} \operatorname{SwiGLU}_s(u_t) + \sum_{i \in \operatorname{TopK}} g_{i,t} \, \operatorname{SwiGLU}_i(u_t)$$
   - Isolates universal grammar/common-sense features in deterministic shared expert(s), freeing routed experts from redundantly re-learning common patterns.
3. **Keep First $1\text{–}3$ Layers Dense (`first_k_dense_replace`)**:
   - Token embeddings at Layer 0–1 lack contextual mixing, causing severe early-layer router collapse and load skew; use standard dense `SwiGLU` on the first $1\text{–}3$ blocks before enabling MoE layers!

## 2. Auxiliary-Loss-Free Dynamic Bias Load Balancing (Curing the Balance-vs-Quality Trade-off)
Classical GShard/Switch auxiliary load-balancing loss ($\alpha N_E \sum_i f_i P_i$) injects competing gradients directly into the backbone, degrading perplexity when $\alpha$ is large and allowing **router collapse** (1–2 experts getting 90% of tokens) when $\alpha$ is small.
- **DeepSeek-V3 Auxiliary-Loss-Free Recipe**:
  1. Compute raw expert affinities in **FP32**: $s_{i,t} = \sigma(u_t^T e_i)$ (or softmax) and maintain a **non-differentiable per-expert bias scalar $b_i$** (initialized to `0.0`).
  2. Select Top-$K$ experts using **biased scores** $\tilde{s}_{i,t} = s_{i,t} + b_i$, **BUT compute forward/backward gating weights $g_{i,t}$ from the UNBIASED affinities $s_{i,t}$** (renormalized over the selected $K$: $g_{i,t} = \frac{s_{i,t}}{\sum_{j \in \text{TopK}} s_{j,t}}$)!
  3. At the end of every global optimizer step, count global tokens $c_i$ assigned to each expert (`AllReduce` across DP/EP) and update bias directly without gradients:
     $$b_i \leftarrow b_i + \gamma \cdot \operatorname{sign}\!\left(\bar{c} - c_i\right), \qquad \gamma \approx 10^{-3} \; (\text{freeze } \gamma = 0 \text{ during final cooldown!})$$
  4. Pair with a tiny router **`Z-Loss`** ($10^{-5}\text{–}10^{-4}$) + ultra-tiny sequence-level balance ($10^{-4}$) solely to prevent single-sequence pathological concentrated bursts.

## 3. Dropless Grouped-GEMM Kernels, `FP8` & Sparse Upcycling
- **Dropless Training (`MegaBlocks` / `Grouped GEMM`)**: Token-dropping (`capacity_factor = 1.25`) discards causal context tokens mid-sequence, silently blinding downstream tokens! Sort/permute tokens by expert ID into padded `128`-aligned ragged tiles and dispatch via **Grouped GEMM** (`torch._grouped_mm` / `TransformerEngine` / `MLX` `gather_mm`), adding **Node-Limited Routing** ($M \le 4$ target nodes per token) when running cross-node Expert Parallelism (`EP`).
- **Precision Exemption**: **NEVER run the router linear gate $[d_{\text{model}}, N_E]$ in FP8 or FP16!** Always cast router input and weights to **`float32`** before computing `TopK` and affinities!
- **Sparse Upcycling (Training an MoE from a Pretrained Dense Checkpoint)**:
  - Copy the dense FFN into the Shared Expert + all $N_E$ Routed Experts, **add small calibrated Gaussian noise or slice/shuffle FFN neurons** across fine-grained routed experts to break symmetry (identical zero-noise copies without router noise learn identical gradients if Top-K ties aren't broken!), and rescale routed expert outputs by $1 / K$ at step 0 to preserve exact dense residual variance!

## 4. Verification
- Monitor **Max-Violation Load Factor** $\frac{\max_i c_i}{\bar{c}}$ per layer (healthy: $< 1.15$ without aux-loss interference!), dead-expert count (`c_i == 0` must be `0`), and router entropy across training.

## Related skills
- `simplex-and-routing-activations` — `Sigmoid` vs `Softmax` Top-K normalization math.
- `distributed-training-and-parallelism-scaling` — `EP` `AllToAll` overlap (`DeepEP` / `DualPipe`).
