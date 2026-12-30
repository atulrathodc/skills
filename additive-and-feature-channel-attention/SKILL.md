---
name: additive-and-feature-channel-attention
description: Implement classical alignment attention (Bahdanau additive, Luong multiplicative, MIL gated pooling) and lightweight CNN channel/spatial feature recalibration blocks (SE-Net, ECA-Net, CBAM, Coordinate Attention, parameter-free SimAM).
triggers: [bahdanau attention, additive attention, luong attention, multiplicative attention, squeeze and excitation, se-net, se block, eca-net, cbam, coordinate attention, simam, channel attention, mil attention]
aliases: [bahdanau-attention, luong-attention, squeeze-and-excitation, cbam, coordinate-attention, channel-attention]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[bahdanau|luong|mil|se|eca|cbam|coord|simam]"
---

# Additive Alignment & CNN Channel/Spatial Feature Attention Playbook

Use this skill for sequence-to-sequence / TTS alignment (`Bahdanau`, `Luong`), Multiple-Instance Learning (`MIL`) bag pooling, and low-overhead CNN / mobile / medical-imaging feature recalibration (`SE-Net`, `ECA-Net`, `CBAM`, `Coordinate Attention`, `SimAM`).

## 1. Classical Alignment & Set-Pooling Attention (`Bahdanau`, `Luong`, `Ilse MIL`)
- **Additive (`Bahdanau`) Alignment**:
  $$e_{ij} = v_a^T \tanh(W_q q_i + W_k k_j), \qquad \alpha_{ij} = \operatorname{softmax}_j(e_{ij})$$
  - Preferred over dot-product when $q_i$ and $k_j$ have different dimensions, small hidden sizes ($d < 128$), or in speech/TTS alignment (`Location-Sensitive Attention` adds $W_f * \text{Conv1D}(\alpha_{i-1})$ cumulative attention history to prevent skipped or repeated phonemes!).
  - **Vectorization Rule**: Precompute `K_proj = W_k(keys)` `[B, 1, S_k, d_a]` **outside** the decoder step loop, broadcast-add `W_q(q_t)` `[B, S_q, 1, d_a]`, apply `tanh`, and project via `v_a` without materializing unnecessary copies.
- **Multiplicative (`Luong`) Bilinear Alignment**: $e_{ij} = q_i^T W_a k_j$ (general) or $q_i^T k_j$ (dot). Faster GEMM execution than `Bahdanau` once dimensions are aligned.
- **Gated Multiple-Instance Learning (`MIL`) Pooling Attention** (Whole-Slide Pathology, Set/Document Bag Classification):
  $$a_k = \frac{\exp\!\left\{ w^T \big(\tanh(V h_k) \odot \sigma(U h_k)\big) \right\}}{\sum_{j=1}^K \exp\!\left\{ w^T \big(\tanh(V h_j) \odot \sigma(U h_j)\big) \right\}}, \qquad z = \sum_{k=1}^K a_k h_k$$
  - Adding the $\sigma(U h_k)$ sigmoid gate removes $\tanh$'s near-linear symmetry around $0$, boosting instance-level lesion/anomaly localization over plain $\tanh(V h_k)$ pooling.

## 2. CNN Channel & Spatial Feature Recalibration Blocks
Insert at the end of a residual branch **before** adding the identity skip connection (`out = residual + attn(conv_block(x))`):
1. **`SE-Net` (Squeeze-and-Excitation — Channel Attention)**:
   - `GlobalAvgPool2d(1)` $\to$ `Linear/Conv1x1(C, max(min_ch, C // r))` $\to$ `ReLU`/`SiLU` $\to$ `Linear/Conv1x1(..., C)` $\to$ `Sigmoid` (or `HardSigmoid` on mobile INT8!) $\to$ channel multiply `x * scale`.
   - *Guardrail*: Always floor bottleneck channels `mid_c = max(8, make_divisible(C // r, 8))` so shallow stem layers ($C = 16, r = 16$) never collapse to a 1-channel bottleneck!
2. **`ECA-Net` (Efficient Channel Attention — Zero Dimensionality Reduction)**:
   - Replaces SE's 2 FC layers (which destroy direct channel correspondence via $C/r$ bottleneck) with a **single 1D convolution across the channel axis** (`Conv1d(1, 1, kernel_size=k, padding=k//2, bias=False)`) where odd kernel size $k = \left|\frac{\log_2(C) + 1}{2}\right|_{\text{odd}}$ (typically $k \in \{3, 5, 7\}$) — $< 10$ parameters per block with stronger Top-1 gain than SE!
3. **`CBAM` (Channel $\to$ Spatial Sequential Attention)**:
   - **Channel Module**: Shared bottleneck MLP applied separately to `AvgPool(x)` **and** `MaxPool(x)`, summed **before** `Sigmoid` (`sigmoid(mlp(avg) + mlp(max))`).
   - **Spatial Module**: Channel-wise `[mean(x, dim=1, keepdim=True), amax(x, dim=1, keepdim=True)]` `[B, 2, H, W]` $\to$ `Conv2d(2, 1, kernel_size=7, padding=3, bias=False)` + `BatchNorm` $\to$ `Sigmoid`. Always apply **Channel first, then Spatial**.
4. **`Coordinate Attention` (Mobile Direction-Aware Spatial+Channel)**:
   - Replaces 2D global pooling (which discards all `(x, y)` location info) with two 1D directional pools: horizontal `[B, C, H, 1]` and vertical `[B, C, 1, W]`, concatenated into `[B, C, H + W, 1]`, transformed via shared $1\times 1$ Conv + BN + `HardSwish`, split back into $g_h \in \mathbb{R}^{B \times C \times H \times 1}$ and $g_w \in \mathbb{R}^{B \times C \times 1 \times W}$, yielding `x * sigmoid(g_h) * sigmoid(g_w)`.
5. **`SimAM` (Zero-Parameter 3D Neuron Energy Attention)**:
   - Closed-form neuroscience spatial-suppression gate with **0 learnable parameters** ($\lambda = 10^{-4}$):
     $$\hat{\mu} = \operatorname{mean}_{H,W}(X), \quad d^2 = (X - \hat{\mu})^2, \quad v = \frac{\sum_{H,W} d^2}{H \cdot W - 1}, \quad \text{scale} = \sigma\!\left(\frac{d^2}{4 (v + \lambda)} + 0.5\right)$$
   - Guard $H \cdot W = 1$ ($1 \times 1$ feature maps!) by clamping denominator `max(H * W - 1, 1)` to prevent `0 / 0 = NaN`!

## 3. Verification
- Test edge resolutions `(B=2, C=16, H=1, W=1)` and non-square `(H=17, W=31)` to guarantee zero shape/broadcast mismatch (`Coordinate Attention` H/W split!) and zero `SimAM` `H*W - 1 == 0` `NaN`s.
- Measure parameter delta and throughput overhead (`< 2%` latency budget for mobile CNN blocks).

## Related skills
- `saturating-and-bounded-activations` — `Sigmoid` vs `HardSigmoid` / `HardSwish` for INT8 mobile quantization.
- `spatial-vision-and-graph-attention` — full self-attention alternatives (`Swin`, `Deformable Attention`).
