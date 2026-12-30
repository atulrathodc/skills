---
name: rectified-and-exponential-activations
description: Implement and tune piecewise-linear rectifiers and exponential linear activations (ReLU, Squared ReLU / ReLU2, ReLU6, LeakyReLU, RReLU, CReLU, ELU, SELU, CELU, Softplus) with proper sparsity, initialization, and inplace autograd safety.
triggers: [relu, squared relu, relu2, relu6, leaky relu, leakyrelu, rrelu, crelu, elu, selu, celu, softplus, dying relu, activation sparsity]
aliases: [relu-activations, piecewise-linear-activations, elu-selu, squared-relu]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[activation-name or module-path]"
---

# Rectified & Exponential Linear Activations Playbook

Use this skill for piecewise-linear rectifiers (`ReLU`, `ReLU²`, `ReLU6`, `LeakyReLU`, `RReLU`, `CReLU`) and smooth negative-tail exponential variants (`ELU`, `SELU`, `CELU`, `Softplus`).

## 1. Choosing Within the Rectifier & Exponential Family
- **`ReLU` ($\max(0, x)$)**: Fast, zero-transcendental baseline for CNNs and sparse MLPs. Produces ~50% natural zeros at initialization.
- **`ReLU²` / Squared ReLU ($\max(0, x)^2$)**: Frontier sparse-FFN choice for LLMs (Primer, Nemotron, Sparse-Transformer FFNs). Pushes small positive activations toward zero (often $> 90\%$ dynamic sparsity), enabling block-sparse matrix skips during inference while matching `SwiGLU` quality at lower active FLOPs.
  - *Guardrail*: Quadratic growth squares outliers ($300^2 = 90000 > 65504$) — always run `ReLU²` FFNs in **BF16** (not unscaled FP16) and scale `down_proj` init properly.
- **`ReLU6` ($\min(\max(0, x), 6)$)**: Fixed $[0, 6]$ dynamic range ensures low quantization error in INT8 fixed-point mobile CNNs (MobileNetV1/V2).
- **`LeakyReLU` ($\max(0, x) + \alpha \min(0, x)$)**: Prevents dead neurons when gradients flip negative; use $\alpha = 0.01$ for general vision/tabular, $\alpha = 0.1\text{–}0.2$ for GAN discriminators and audio vocoders (HiFi-GAN).
- **`CReLU` ($\text{concat}(\operatorname{ReLU}(x), \operatorname{ReLU}(-x))$)**: Preserves both positive and negative phase in early CNN stem layers while doubling output channels cleanly.
- **`ELU` / `CELU` ($\alpha (\exp(x/\alpha) - 1)$ for $x < 0$)**: Negative saturation pushes mean activations closer to zero (reducing bias shift) with continuous first derivative at $x = 0$ when $\alpha = 1$.
- **`SELU` ($\lambda \cdot \operatorname{ELU}(x, \alpha)$, $\alpha \approx 1.67326324, \lambda \approx 1.05070098$)**: Analytic Banach fixed-point mapping layer outputs to $(\mu=0, \sigma^2=1)$ in deep dense MLPs **without** normalization layers.
- **`Softplus` ($\frac{1}{\beta}\log(1 + \exp(\beta x))$)**: Smooth positive parameterization for variance/scale heads ($\sigma > 0$), physical rates, and continuous approximations to ReLU. Always clamp to linear $x$ when $\beta x > 20$ (`F.softplus(x, beta=1, threshold=20)`) to prevent `exp` overflow.

## 2. Critical Implementation & Autograd Pitfalls
1. **`inplace=True` Autograd Corruption**:
   - `nn.ReLU(inplace=True)` saves peak VRAM in sequential CNNs, **but crashes or silently corrupts gradients** if placed directly on an uncloned residual branch input (`y = relu_inplace(x) + x`), a tensor view returned to multiple consumers, or an autograd custom function output. Only enable `inplace=True` directly after a newly allocated `Conv`/`BatchNorm`/`Linear` tensor with a single consumer.
2. **`SELU` Self-Normalization Invariants (All Three Required)**:
   - Weights **must** use LeCun Normal (`var = 1 / fan_in`), **not** Kaiming He (`2 / fan_in`).
   - Dropout **must** be `nn.AlphaDropout` (preserves mean 0 and variance 1 via affine rescaling), never standard `nn.Dropout`.
   - Do **not** insert `BatchNorm` / `LayerNorm` or residual additions without variance rescaling ($\frac{a + b}{\sqrt{2}}$), or the self-normalizing fixed point collapses.
3. **Dying-ReLU Diagnosis & Recovery**:
   - Caused by oversized initial LR spikes, large negative bias shifts, or post-activation BatchNorm misordering (`Conv -> BN -> ReLU` is far safer than `Conv -> ReLU` with unnormalized bias).

## 3. Verification
- Verify finite outputs and gradients across `x = [-100.0, -1e-6, 0.0, 1e-6, 100.0]` in the target dtype (`fp32`, `bf16`, `fp16`).
- Note subgradient convention at $x = 0$: PyTorch/MLX define $\frac{d}{dx}\operatorname{ReLU}(0) = 0$; ensure unit tests do not expect `0.5` or `1.0` at exact zero.
- For `SELU` stacks, run a 20-layer forward pass on $\mathcal{N}(0, 1)$ inputs and assert final-layer mean $\in [-0.15, 0.15]$ and std $\in [0.85, 1.15]$.

## Related skills
- `activation-functions-guide` — global selection matrix and Kaiming/LeCun initialization math.
- `gated-linear-unit-activations` — `ReGLU` and `ReLU²-GLU` for Transformer FFNs.
- `learnable-adaptive-and-spline-activations` — `PReLU` when negative slope $\alpha$ should be learned per channel.
