---
name: simplex-and-routing-activations
description: Implement numerically stable probability-simplex, attention, discrete-sampling, and MoE routing activations (Safe/Online Softmax, LogSoftmax, Softmax1 / Quiet Softmax, Sparsemax, Alpha-Entmax, Gumbel-Softmax, Sigmoid Top-K MoE routing).
triggers: [softmax, logsoftmax, online softmax, safe softmax, softmax1, quiet softmax, sparsemax, entmax, gumbel softmax, moe routing, attention sink, temperature scaling]
aliases: [softmax, sparsemax, entmax, gumbel-softmax, moe-routing-activations, online-softmax]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[softmax|sparsemax|entmax|gumbel|moe-router]"
---

# Probability Simplex, Sparse Attention & MoE Routing Activations

Use this skill for multi-class output heads, self-attention score normalization, sparse simplex projections, differentiable discrete latent sampling, and Mixture-of-Experts (MoE) token routing.

## 1. Numerically Safe & Online Softmax Variants
- **Safe Softmax & `LogSoftmax`**:
  - Always shift by row maximum in **FP32**: $m = \max_j x_j$, $p_i = \frac{\exp(x_i - m)}{\sum_j \exp(x_j - m)}$.
  - **All-`-inf` Mask NaN Trap**: In causal/padded attention, if an entire row is masked to `-inf`, $x_i - (-\infty) = \text{NaN}$! Guard fully masked rows with `m = torch.where(m == -torch.inf, 0.0, m)` (yielding clean `0.0` probabilities) or ensure at least one unmasked token per query.
  - **Never apply `Softmax` before `nn.CrossEntropyLoss`**: PyTorch/MLX `cross_entropy` expects **raw logits** and fuses `LogSoftmax` internally; double-softmax compresses logits into $[0, 1]$ and stalls training near uniform loss $\ln(K)$.
- **Online Softmax (FlashAttention / Streaming Tiles)**:
  - Maintain running row max $m_{\text{new}} = \max(m_{\text{old}}, m_{\text{block}})$ and running denominator $l_{\text{new}} = l_{\text{old}} e^{m_{\text{old}} - m_{\text{new}}} + \sum_{j \in \text{block}} e^{x_j - m_{\text{new}}}$, rescaling partial value accumulators by $e^{m_{\text{old}} - m_{\text{new}}}$ in a single pass without materializing $O(S^2)$ HBM matrices.
- **`Softmax1` / Quiet Softmax (Attention Sink Elimination)**:
  $$\operatorname{Softmax}_1(x)_i = \frac{e^{x_i}}{1 + \sum_{j=1}^n e^{x_j}} = \frac{e^{x_i - m}}{e^{-m} + \sum_j e^{x_j - m}} \quad \text{where } m = \max\left(0, \max_j x_j\right)$$
  - Allows $\sum_i p_i < 1$ ("no-op attention") when all keys are irrelevant, preventing massive outlier "attention sink" norms on token 0 and easing INT8/FP8 quantization.

## 2. Exact Sparse Simplex Projections (`Sparsemax` & $\alpha$-`Entmax`)
Standard `Softmax` has full support ($p_i > 0\;\forall i$), assigning non-zero weight to noisy tail items. When **exact structural zeros** ($p_i = 0$) are needed in interpretable attention, tabular feature selection (TabNet), or multi-label retrieval:
- **`Sparsemax` ($\alpha = 2$, Euclidean Simplex Projection)**:
  $$\operatorname{sparsemax}(z) = \arg\min_{p \in \Delta^{K-1}} \|p - z\|_2^2 = \max(z - \tau(z)\mathbf{1}, 0)$$
  - Sort $z_{(1)} \ge \dots \ge z_{(K)}$, find support size $k(z) = \max \{k : 1 + k z_{(k)} > \sum_{j \le k} z_{(j)}\}$, set threshold $\tau(z) = \frac{\sum_{j \le k(z)} z_{(j)} - 1}{k(z)}$. Backward Jacobian restricts cleanly to the active support $S = \{i : p_i > 0\}$: $\frac{\partial L}{\partial z_i} = \mathbb{1}_{i \in S}\left(g_i - \frac{1}{|S|}\sum_{j \in S} g_j\right)$.
- **`1.5-Entmax` ($\alpha = 1.5$, Tsallis Entropy Bridge)**:
  - Smoothly interpolates between `Softmax` ($\alpha \to 1$) and `Sparsemax` ($\alpha = 2$): produces exact zeros in the tail *with* smooth curvature ($p_i = \max(0, (z_i - \tau)/2)^2$), computable in exact closed-form $O(K \log K)$ sort (no iterative bisection required specifically at $\alpha = 1.5$).

## 3. Differentiable Categorical Sampling & MoE Routing
- **`Gumbel-Softmax` / Concrete Distribution**:
  - Sample $g_i = -\log(-\log(\operatorname{clamp}(u_i, \epsilon, 1-\epsilon)))$ with $\epsilon = 10^{-20}$ (prevents $\log(0)$), compute $y = \operatorname{softmax}((x + g)/\tau)$.
  - Anneal temperature $\tau: 1.0 \to 0.1$ smoothly (never $\tau \to 0$ abruptly, as gradient variance scales as $O(1/\tau^2)$); use `hard=True` (`y_hard - y.detach() + y`) when downstream modules require exact one-hot vectors.
- **Mixture-of-Experts (`MoE`) Top-K Router Choice**:
  - **`Softmax` → Top-K → Renormalize** (Mixtral / Qwen-MoE) vs **Top-K → `Softmax`** (Switch / GShard) vs **`Sigmoid` Affinity + Bias-Driven Load Balancing + Top-K Renormalization** (DeepSeek-V3): Sigmoid routing decouples experts so raising one expert's affinity does not suppress co-activated complementary experts, paired with a non-differentiable per-expert dynamic bias $b_e$ updated only for Top-K selection (`score_for_choice = sigmoid(s_e) + b_e`, while gating weight uses unbiased `sigmoid(s_e)`).

## 4. Verification
- Test extreme logits (`[-1e4, 1e4]`, all-`-inf` masked row, single unmasked token, FP16/BF16 input casting to FP32 accumulator).
- Assert simplex invariant: $\sum_i p_i = 1.0 \pm 10^{-5}$ (or $\le 1.0$ for `Softmax1` / renormalized Top-K) and $p_i \ge 0$, plus finite `autograd.gradcheck` on active and zeroed entries for `Sparsemax`/`Entmax`.

## Related skills
- `attention` — FlashAttention, causal masks, and KV-cache mechanics.
- `moe` / `mlx-moe` — expert dispatch, capacity factor, and auxiliary-loss-free load balancing.
- `saturating-and-bounded-activations` — logit soft-capping before `Softmax`.
