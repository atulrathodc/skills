---
name: smooth-self-gated-activations
description: Implement smooth non-monotonic and self-gated activations (GELU exact vs tanh vs QuickGELU, SiLU / Swish, Mish, Logish) with checkpoint numeric parity and fused kernel efficiency.
triggers: [gelu, quickgelu, newgelu, silu, swish, mish, logish, smish, smooth activation, gelu tanh, approximate tanh]
aliases: [gelu, silu, swish, mish, smooth-activations]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[gelu|silu|mish or model-file]"
---

# Smooth & Self-Gated Activations Playbook (GELU, SiLU/Swish, Mish)

Use this skill when implementing or migrating smooth, non-monotonic self-gated activations (`GELU`, `SiLU`/`Swish`, `Mish`) in Transformers, ViTs, ConvNeXt, Diffusion models (DiT / SDXL / Flux), and continuous-gradient networks.

## 1. Mathematical Definitions & Approximation Parity Traps
Smooth self-gated functions follow $f(x) = x \cdot g(x)$ with a small negative dip ($\approx -0.17$ to $-0.31$) and non-zero curvature everywhere ($C^\infty$), improving AdamW landscape conditioning and preventing hard dead-neuron cutoffs:

1. **Exact `GELU`**:
   $$\operatorname{GELU}(x) = x \cdot \Phi(x) = \frac{1}{2} x \left(1 + \operatorname{erf}\left(\frac{x}{\sqrt{2}}\right)\right)$$
   - PyTorch: `F.gelu(x, approximate="none")` | MLX: `mlx.nn.gelu(x)`
2. **Tanh-Approximated `GELU` (`gelu_tanh` / `NewGELU`)**:
   $$\operatorname{GELU}_{\tanh}(x) = \frac{1}{2} x \left(1 + \tanh\left(\sqrt{\frac{2}{\pi}} \left(x + 0.044715 x^3\right)\right)\right)$$
   - PyTorch: `F.gelu(x, approximate="tanh")` | MLX: `mlx.nn.gelu_approx(x)`
3. **Fast Sigmoid `QuickGELU`**:
   $$\operatorname{QuickGELU}(x) = x \cdot \sigma(1.702 x)$$
   - Used in original OpenAI **CLIP** checkpoints (`mlx.nn.gelu_fast_approx(x)`).
   - *Warning*: For new training runs, **prefer Exact GELU or SiLU over QuickGELU** — the `1.702` multiplier sharpens gradients around $x=0$ and triggers FP16 instability in deep ViTs unless required for pretrained CLIP weight compatibility.
4. **`SiLU` / `Swish-1`**:
   $$\operatorname{SiLU}(x) = x \cdot \sigma(x) = \frac{x}{1 + e^{-x}}$$
   - Default across ConvNets (YOLOv8+, EfficientNet), Diffusion U-Nets/ResBlocks, and the gating branch of `SwiGLU`.
5. **`Mish`**:
   $$\operatorname{Mish}(x) = x \cdot \tanh(\operatorname{softplus}(x)) = x \cdot \tanh(\ln(1 + e^x))$$
   - Smooth, bounded below ($\approx -0.3088$), unbounded above; popular in object-detection backbones (YOLOv4) and small vision/tabular models.

## 2. Critical Engineering Rules
- **NEVER mix `GELU` variants when porting pretrained weights**: `max |GELU_exact(x) - GELU_tanh(x)| ≈ 4.3e-4` and `max |GELU_exact(x) - QuickGELU(x)| ≈ 2.0e-2`. Across 32+ Transformer layers, swapping `approximate="tanh"` (GPT-2, Gemma, Pythia, Bloom) with `approximate="none"` (BERT, RoBERTa, modern ViT) causes immediate logit drift (`allclose` fails at `1e-2` and perplexity degrades). Always inspect HuggingFace `config.hidden_act` (`"gelu"`, `"gelu_new"`, `"gelu_pytorch_tanh"`, `"quick_gelu"`, `"silu"`).
- **Numerical Stability in `Mish` Backward**: Never write naive `x * torch.tanh(torch.log(1 + torch.exp(x)))` — `torch.exp(x)` overflows to `inf` at $x > 88.7$ in FP32 and $x > 11.08$ in FP16! Always use built-in fused `F.mish(x)` (or thresholded `softplus` where $x > 20 \implies \tanh(\operatorname{softplus}(x)) \equiv 1.0$).
- **Kernel Fusion**: Unfused `x * torch.sigmoid(x)` launches two HBM round-trips (sigmoid write + multiply read/write). Always call native `F.silu(x)` / `F.gelu(x)` / `F.mish(x)` or fuse inside `torch.compile` / Triton / Metal shaders (`float s = 1.0f / (1.0f + metal::exp(-x)); return x * s;` computed in `float` even for `bfloat16`/`half` buffers).

## 3. Verification
- When porting a checkpoint (PyTorch ↔ MLX ↔ Triton/ONNX), assert single-layer and full-model logit parity (`atol=1e-5` in FP32, `atol=1e-2` in BF16) against the reference activation variant specified in `config.json`.
- Test extreme inputs `x = torch.tensor([-1e3, -20.0, 0.0, 20.0, 1e3], dtype=dtype)` and confirm zero `NaN`/`Inf` in both forward output and `.grad`.

## Related skills
- `gated-linear-unit-activations` — `SwiGLU` and `GeGLU` bilinear gated FFNs built on `SiLU` and `GELU`.
- `activation-functions-guide` — architecture selection matrix and precision rules.
- `mlx-kernels` — writing fused Metal shaders on Apple Silicon.
