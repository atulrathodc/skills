---
name: activation-functions-guide
description: Select, initialize, benchmark, and debug neural network activation functions across LLMs, Vision, Audio, PINNs, KANs, MoE routers, and quantized edge models.
triggers: [activation function, activation functions, nonlinearity, dead neurons, vanishing gradient, saturation, kaiming init, xavier init, activation memory, fused activation]
aliases: [activation-functions, neural-activations, choose-activation]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[architecture, layer-type, or symptom]"
---

# Neural Activation Functions Selection & Diagnostics Guide

Use this master playbook whenever designing a neural architecture, replacing an activation function, diagnosing gradient/loss instabilities, or optimizing activation memory and throughput.

## 1. Architecture-to-Activation Decision Matrix
| Workload / Block | Default Choice | High-Sparsity / Edge Alternative | Avoid |
| :--- | :--- | :--- | :--- |
| **LLM / Transformer FFN** | `SwiGLU` or `GeGLU` ($\frac{8}{3} d_{\text{model}}$) | `ReLU²` (Squared ReLU) or `xIELU` | Plain `Sigmoid`/`Tanh`, unscaled `4d` SwiGLU |
| **ViT / Diffusion / ConvNeXt** | `GELU` (exact) or `SiLU` | `HardSwish` / `ReLU6` (mobile/NPU) | Mixing `exact` and `tanh` GELU across load/save |
| **CNN / ResNet Backbone** | `ReLU` or `SiLU` | `HardSwish`, `LeakyReLU(0.01)`, `PReLU` | `SELU` combined with BatchNorm |
| **Audio / Waveform Vocoder** | `Snake` ($x + \frac{1}{a}\sin^2(ax)$) or `LeakyReLU(0.1)` | `SiLU` (mel-spectrogram encoders) | `ReLU` (kills phase/periodic harmonics) |
| **PINNs / Implicit SDF / NeRF** | `SIREN` ($\sin(\omega_0 x)$), `FINER`, or `GELU`/`Tanh` | `WIRE` (Gabor wavelet) | `ReLU` / `LeakyReLU` ($\nabla^2 f = 0$ breaks PDEs) |
| **RNN / LSTM / SSM Gates** | `Sigmoid` (gates) + `Tanh` / `SiLU` (state) | `HardSigmoid` / `HardTanh` (INT8 DSP) | Unbounded activations inside recurrent state |
| **Attention & MoE Routing** | `Safe Softmax` (FP32 accum) / `Sigmoid` Top-K (MoE) | `Softmax1`, `Sparsemax`, `1.5-Entmax` | Bare `exp(x)` or `Softmax` before `CrossEntropyLoss` |
| **Interpretable / Symbolic MLP** | `KAN` (B-Spline / RBF / Rational PAU) | `Maxout` / `PReLU` | High-degree unbounded polynomials |

## 2. Mandatory Activation ↔ Weight Initialization Pairing
Changing an activation without updating weight initialization shifts forward activation variance away from $1.0$ and explodes or vanishes gradients at depth $L$:
- **`ReLU` / `LeakyReLU(a)`**: Kaiming / He initialization $\sigma_W = \sqrt{\frac{2}{(1 + a^2) \cdot d_{\text{in}}}}$ (`nn.init.kaiming_normal_(w, a=a, nonlinearity="leaky_relu")`).
- **`Tanh` / `Sigmoid`**: Xavier / Glorot $\sigma_W = \text{gain} \cdot \sqrt{\frac{2}{d_{\text{in}} + d_{\text{out}}}}$ (`gain=5/3` for `Tanh`, `gain=1.0` for `Sigmoid`).
- **`SELU`**: Strictly LeCun Normal $\sigma_W = \sqrt{1 / d_{\text{in}}}$ (`kaiming_normal_(w, mode="fan_in", nonlinearity="linear")`) + `AlphaDropout` — never He init.
- **`SwiGLU` / Residual Transformer FFN**: Base $\sigma_W \approx 0.02$ (or $1/\sqrt{d_{\text{in}}}$) on `gate_proj`/`up_proj`, and depth-scaled $\sigma_{W_{\text{down}}} = \frac{\sigma_W}{\sqrt{2 L}}$ on `down_proj` to keep residual stream variance $O(1)$.
- **`SIREN` ($\sin(\omega_0 x)$)**: First layer $W \sim \mathcal{U}(-1/d_{\text{in}}, 1/d_{\text{in}})$, hidden layers $W \sim \mathcal{U}(-\sqrt{6/d_{\text{in}}}/\omega_0, \sqrt{6/d_{\text{in}}}/\omega_0)$.

## 3. Low-Precision (FP16 / BF16 / FP8 / INT8) & Kernel Rules
- **FP16 Overflow (`max 65504`)**: Bilinear gates (`SwiGLU = SiLU(g) * u`) and `ReLU²` square activation magnitudes — clamp or accumulate in BF16/FP32 if pre-down-projection magnitudes approach $> 250$.
- **Accumulate exponentials in FP32**: `Softmax`, `LogSoftmax`, `Softplus`, `GELU`, and `ELU` must upcast intermediates to `float32` inside custom Triton/CUDA/Metal kernels before casting back to `bf16`/`fp16`.
- **Memory-Bandwidth Fusion**: Elementwise activations are 100% memory-bound. Fuse `Linear + Bias + Activation` (or recompute the activation during backward instead of stashing activations in HBM) via `torch.compile`, Triton, or `mlx.core.compile`.

## 4. Runtime Diagnostics Checklist
1. **Dead Fraction**: Log `(act == 0).float().mean()` for `ReLU`/`ReLU²`; if $> 85\%$ early in training (when sparsity isn't intended), lower LR, check bias/norm placement, or switch to `LeakyReLU`/`GELU`/`SiLU`.
2. **Saturation Fraction**: Log `(act.abs() > 0.99).float().mean()` for `Tanh` or `((act < 0.01) | (act > 0.99)).float().mean()` for `Sigmoid`.
3. **Pre-Activation Tails**: Track P99.9 `|pre_act|` per layer to catch FP16 overflow or KAN spline out-of-grid drift before `NaN` appears.

## Related skills
- `rectified-and-exponential-activations` — ReLU, ReLU², ReLU6, LeakyReLU, ELU, SELU, Softplus.
- `smooth-self-gated-activations` — GELU (exact vs tanh vs QuickGELU), SiLU/Swish, Mish.
- `gated-linear-unit-activations` — GLU, SwiGLU, GeGLU, ReGLU, $8/3 d$ sizing, and TP sharding.
- `saturating-and-bounded-activations` — Sigmoid, Tanh, Dynamic Tanh (DyT), HardSwish, STE.
- `simplex-and-routing-activations` — Softmax, Online Softmax, Softmax1, Sparsemax, Entmax, Gumbel-Softmax, MoE gates.
- `learnable-adaptive-and-spline-activations` — PReLU, xIELU, Rational PAU, Maxout, KAN splines.
- `periodic-implicit-and-spiking-activations` — SIREN, WIRE, FINER, Snake (audio), and SNN surrogate gradients.
