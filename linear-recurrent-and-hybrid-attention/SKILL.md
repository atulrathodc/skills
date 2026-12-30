---
name: linear-recurrent-and-hybrid-attention
description: Implement sub-quadratic O(S) linear attention, chunkwise decay/Lightning attention, associative delta-rule memory (GLA, DeltaNet, Gated DeltaNet, RetNet, RWKV), and Mamba-2 SSD + Full-Attention hybrid architectures.
triggers: [linear attention, lightning attention, retnet, rwkv, gla, gated linear attention, deltanet, gated deltanet, mamba-2, state space duality, ssd, hybrid attention, chunkwise parallel]
aliases: [linear-attention, lightning-attention, gated-deltanet, deltanet, retnet, hybrid-ssm-attention]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[linear|lightning|gla|gated-deltanet|hybrid]"
---

# Linear, Delta-Rule Recurrent & Hybrid SSM-Attention Playbook

Use this skill for $O(S)$ prefill / $O(1)$-memory decode linear attention mechanisms (`Kernel Linear Attention`, `Lightning Attention`, `RetNet`, `GLA`, `Gated DeltaNet`, `RWKV`, `Mamba-2 SSD`) and hybrid Linear + Full `GQA` Transformer stacks.

## 1. Associative Dual Form: Parallel Chunkwise Prefill + $O(1)$ Recurrent Decode
Linear attention removes the outer nonlinear `softmax` over $Q K^T$, unlocking matrix multiplication associativity:
$$(Q K^T) V \implies Q (K^T V), \qquad S_t = G_t \odot S_{t-1} + v_t k_t^T \in \mathbb{R}^{d_v \times d_k}, \quad o_t = S_t q_t$$
- **Never run token-by-token Python `for t in range(S)` loops during training/prefill!**
- **Chunkwise Parallel Algorithm** (`fla` Flash-Linear-Attention / `Lightning Attention-2` / `Mamba-2 SSD`, chunk size $C = 64$ or $128$):
  1. **Intra-chunk (Quadratic within $C \times C$ tile)**: Computed via parallel Tensor Core GEMMs inside SRAM ($C = 64$ makes $C^2$ tiny!).
  2. **Inter-chunk (Recurrent across $S / C$ chunks)**: Propagate matrix state $S_{[c]} \in \mathbb{R}^{d_v \times d_k}$ sequentially in SRAM across chunk boundaries.
  - Yields Tensor-Core prefill throughput faster than `FlashAttention` at all sequence lengths **and** constant $O(d_k d_v)$ state memory per layer during decode (zero KV-cache growth with sequence length!).

## 2. Progression of Linear Attention Expressivity
1. **Un-gated Feature-Map Linear Attention** ($\phi(x) = \operatorname{ELU}(x) + 1$ or Performer random features):
   - Suffers from **memory capacity collision**: purely additive $S_t = S_{t-1} + v_t k_t^T$ can never erase old key-value associations once $S > d_k$, and denominator $\phi(q_t)^T \sum_{j \le t} \phi(k_j)$ needs $\epsilon \ge 10^{-6}$ clamping + FP32 accumulation to avoid division blowup.
2. **Fixed / Data-Dependent Exponential Decay (`RetNet` / `Lightning Attention` / `GLA` / `Mamba-2`)**:
   - **`RetNet` / `Lightning`**: Fixed per-head scalar decay $\gamma_h \in (0, 1)$. `Lightning Attention-2` separates intra-block vs inter-block decay scaling so Tensor Cores never stall on non-uniform mask scaling.
   - **`GLA` (Gated Linear Attention) & `Mamba-2 SSD`**: Input-dependent forget gates $\alpha_t = \sigma(\dots)^{1/\tau}$ (computed in log-space `log_decay = -F.softplus(...) / tau` and summed via `cumsum` in **FP32** so $\exp(\text{cum\_log\_decay}_i - \text{cum\_log\_decay}_j)$ never overflows/underflows!).
3. **Associative Erasure + Write: `DeltaNet` & `Gated DeltaNet`** (Frontier Hybrid LLMs, Qwen3-Next):
   $$S_t = \alpha_t S_{t-1} \left(I - \beta_t k_t k_t^T\right) + \beta_t v_t k_t^T$$
   - First **retrieves and subtracts** the old value stored at normalized key $k_t$ ($\|k_t\|_2 = 1$, writing rate $\beta_t \in (0, 2)$ via `2 * sigmoid` or `[0, 1]` via `sigmoid`) before writing $v_t$, multiplied by global decay $\alpha_t \in (0, 1)$!
   - Dramatically outperforms Mamba-2 and GLA on associative recall, synthetic copying, and state tracking; chunkwise parallelized via the **WY representation** for sequential Householder products.

## 3. Mandatory Hybrid Architecture Rule (Why 100% Linear Still Needs Periodic Full Attention)
- Any fixed-size recurrent state $S_t \in \mathbb{R}^{d_v \times d_k}$ has a hard information-theoretic bottleneck ($O(d^2)$ bits): it cannot losslessly recall arbitrary verbatim tokens from a 100K-token document (`Needle-in-a-Haystack` / multi-query associative retrieval).
- **Golden Hybrid Design** (`Jamba`, `Zamba`, `Hymba`, `Qwen3-Next`, `Minimax-01`):
  - Interleave **3 to 7 layers of `Gated DeltaNet` / `Mamba-2` / `Lightning Attention`** with **1 layer of full `GQA` / `MLA` Attention** (+ short depthwise causal `Conv1d(kernel_size=4)` before $Q, K, V$ projections in linear layers for local n-gram shift!).
  - Do **not** apply RoPE on the full-attention layers in Mamba/DeltaNet hybrids if implicit causal convs already track order (`NoPE` on full-attention hybrid layers generalizes cleaner to unseen lengths), or pair with scaled RoPE consistently.

## 4. Verification
- **Mandatory Equivalence Test**: Assert `chunkwise_parallel_forward(Q, K, V, alpha, beta)` matches `step_by_step_recurrent_forward(Q, K, V, alpha, beta)` across `S = 257` (non-multiple of chunk size `64`!) within `atol=1e-4` in FP32!
- Verify $L_2$-normalization on $K$ (`F.normalize(k, p=2, dim=-1)`) in `DeltaNet`/`Gated DeltaNet` — unnormalized keys with $\|k_t\|_2 > 1$ make $(I - \beta_t k_t k_t^T)$ spectral radius $> 1$ and explode recurrent state exponentially!

## Related skills
- `attention-mechanisms-guide` — hybrid memory budgets and `NoPE` / `QK-Norm` stabilization.
- `flash-paged-and-distributed-attention` — caching hybrid fixed-size recurrent state slots alongside paged GQA KV blocks.
