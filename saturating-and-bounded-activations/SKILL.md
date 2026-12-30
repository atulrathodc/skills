---
name: saturating-and-bounded-activations
description: Use saturating, bounded, piecewise-hard, and quantized STE activations (Sigmoid, Tanh, Scaled Tanh, Dynamic Tanh / DyT, Attention Logit Soft-Capping, HardSigmoid, HardTanh, HardSwish, HardMish, Sign STE) safely without vanishing gradients or log-loss underflow.
triggers: [sigmoid, tanh, dynamic tanh, dyt, logit soft capping, hardsigmoid, hardtanh, hardswish, hardmish, straight through estimator, ste, binary activation, vanishing gradient]
aliases: [sigmoid-tanh, hardswish, hardsigmoid, dynamic-tanh, dyt, ste-activations]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[activation-name, gate-type, or target-precision]"
---

# Saturating, Bounded & Piecewise-Hard Activations Playbook

Use this skill for classical bounded gates (`Sigmoid`, `Tanh`, `Softsign`), modern Transformer bounded techniques (`Dynamic Tanh / DyT`, `Logit Soft-Capping`), zero-transcendental mobile/INT8 activations (`HardSwish`, `HardSigmoid`, `HardTanh`), and quantized `Sign` / Straight-Through Estimators (`STE`).

## 1. Classical & Frontier Bounded Activations
- **`Sigmoid` ($\sigma(x) = \frac{1}{1 + e^{-x}} \in (0, 1)$)**: Multiplicative forget/input/update gates (LSTM, GRU, Mamba/SSM gating, Squeeze-and-Excitation, multi-label heads).
  - *Hazard*: Non-zero-centered (induces zig-zag weight gradients if used as a hidden MLP activation) and max derivative is $\sigma'(0) = 0.25$ (vanishes exponentially as $0.25^L$ across layers).
- **`Tanh` ($\frac{e^x - e^{-x}}{e^x + e^{-x}} \in (-1, 1)$)** & **LeCun Scaled Tanh ($1.7159 \tanh(\frac{2}{3} x)$)**: Zero-centered with $\tanh'(0) = 1.0$; ideal for bounded state transitions, continuous control actions (`[-1, 1]` scaled to torque bounds), and smooth PINNs.
- **`Softsign` ($\frac{x}{1 + |x|} \in (-1, 1)$)**: Polynomial $O(1/x^2)$ tail decay instead of exponential $O(e^{-2|x|})$ tail decay — saturates far more gently than `Tanh`.
- **`Dynamic Tanh` (`DyT`) — Normalization-Free Transformers**:
  $$\operatorname{DyT}(x) = \gamma \odot \tanh(\alpha x) + \beta$$
  - Learnable scalar $\alpha$ (initialized around $\alpha_0 \approx 0.5$) plus per-channel affine $\gamma, \beta$ can replace `RMSNorm` / `LayerNorm` as a pointwise S-shaped squashing operator without cross-channel reduction synchronization!
  - *Rule*: Initialize $\alpha_0$ inversely with model width ($0.2\text{–}0.8$, smaller for wider/attention blocks) and exclude $\alpha, \gamma, \beta$ from `weight_decay`.
- **Attention / Final Logit Soft-Capping** (Gemma-2, Grok):
  $$\text{logits}_{\text{capped}} = C \cdot \tanh\left(\frac{\text{logits}}{C}\right)$$
  - Smoothly bounds logits to $(-C, C)$ (typically $C = 30.0$ or $50.0$ on final LM head, $C = 50.0$ on attention scores) to eliminate attention entropy collapse and Z-loss spikes without hard `clamp` zero-gradient cliffs.

## 2. Piecewise-Hard (Mobile / NPU / INT8) & STE Quantized Activations
- **`HardSigmoid` ($\operatorname{clamp}(\frac{x + 3}{6}, 0, 1)$)** & **`HardSwish` ($x \cdot \operatorname{HardSigmoid}(x)$)** (MobileNetV3, PP-LCNet):
  - Zero `exp()` instructions; exact piecewise polynomial representation maps cleanly to DSP/NPU INT8 lookup-free arithmetic with $< 0.1\%$ accuracy delta vs `SiLU`.
- **`HardTanh` ($\operatorname{clamp}(x, -1, 1)$)**: Fast bounded clipping, **but** derivative is strictly `0` for $|x| > 1$ — if inputs drift outside $[-1, 1]$, weights freeze permanently unless paired with normalization or leaky tails.
- **Binary / Ternary `Sign` & Clipped Straight-Through Estimator (`STE`)** (BNNs, BitNet b1.58):
  - Forward uses discrete `x_q = x.sign()` (or round-to-grid); backward passes gradients straight through *only* inside $[-1, 1]$ (`grad_in = grad_out * (x.abs() <= 1.0)`), Implemented idiomatically as `x_ste = x.clamp(-1, 1) + (x.sign() - x.clamp(-1, 1)).detach()`. Never omit the `|x| <= 1` backward clip, or outlier weights diverge unboundedly.

## 3. Never Separate `Sigmoid` from Binary Cross-Entropy
- **Forbidden**: `BCELoss()(torch.sigmoid(logits), target)` — underflows $\log(1 - \sigma(x)) \to -\infty$ when $x > 16$ in FP16 or $x > 88$ in FP32.
- **Required**: Pass raw unactivated logits into `BCEWithLogitsLoss()` ($\max(x, 0) - x \cdot y + \log(1 + e^{-|x|})$).

## 4. Verification
- Audit saturation rates on real batches (`(|x| > 4.0).float().mean()` before `Tanh`/`Sigmoid`); ensure initialization uses `gain = nn.init.calculate_gain("tanh")` (`5/3`).
- For `Soft-Capping`, verify `logits_capped.abs().max() <= cap` and check FlashAttention kernel compatibility (many fused kernels require explicit `softcap` kernel argument rather than materializing $N \times N$ score matrices).

## Related skills
- `simplex-and-routing-activations` — `Softmax`, `Sparsemax`, and `Sigmoid` MoE routing.
- `edge-and-on-device-ai` — NPU / CoreML / LiteRT operator support for `HardSwish` & `HardSigmoid`.
- `activation-functions-guide` — Xavier gain and vanishing-gradient diagnostics.
