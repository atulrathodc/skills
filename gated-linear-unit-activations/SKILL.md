---
name: gated-linear-unit-activations
description: Design, shard, fuse, and optimize Gated Linear Unit FFN activations (SwiGLU, GeGLU, ReGLU, ReLU2-GLU, GLU, Bilinear) with parameter-matched 8/3d hidden sizing, Tensor Parallelism, and activation-recompute kernels.
triggers: [swiglu, geglu, reglu, glu, gated linear unit, gate_proj, up_proj, down_proj, gate_up_proj, gated mlp, gated ffn]
aliases: [swiglu, geglu, reglu, glu-activations, gated-ffn]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[swiglu|geglu|reglu or hidden-dim]"
---

# Gated Linear Unit (GLU) Activations Playbook (SwiGLU, GeGLU, ReGLU)

Use this skill when building, sharding, quantizing, or writing fused kernels for modern Transformer MLP / Mixture-of-Experts (MoE) feed-forward blocks (`SwiGLU` in LLaMA/Qwen/Mistral/DeepSeek, `GeGLU` in Gemma/T5-v1.1/Phi, `ReGLU`, `ReLU²-GLU`).

## 1. Formulation & Parameter-Matched Hidden Dimension Sizing
A Gated FFN replaces the classical 2-matrix MLP ($W_1 \in \mathbb{R}^{d \times 4d}, W_2 \in \mathbb{R}^{4d \times d}$) with **three** bias-free projections ($W_{\text{gate}}, W_{\text{up}} \in \mathbb{R}^{d \times d_{\text{ff}}}, W_{\text{down}} \in \mathbb{R}^{d_{\text{ff}} \times d}$):
$$\operatorname{FFN}_{\text{GLU}}(x) = \Big(\phi(x W_{\text{gate}}) \odot (x W_{\text{up}})\Big) W_{\text{down}}$$
- **`SwiGLU`**: $\phi = \operatorname{SiLU}$ (LLaMA 1–4, Qwen 2.5–4, DeepSeek-V2/V3, Mistral)
- **`GeGLU`**: $\phi = \operatorname{GELU}$ (`approximate="tanh"` in Gemma 1/2/3; exact in T5-v1.1)
- **`ReGLU` / `ReLU²-GLU`**: $\phi = \operatorname{ReLU}$ or $\operatorname{ReLU}^2$ (high activation sparsity for conditional FFN row skipping)
- **`GLU`**: $\phi = \sigma$ (original Dauphin et al. convolutional/sequence gating)

### Exact Parameter-Parity Formula ($\frac{8}{3} d_{\text{model}}$ + Hardware Alignment)
Because 3 matrices of width $d_{\text{ff}}$ have $3 \cdot d \cdot d_{\text{ff}}$ parameters vs $2 \cdot d \cdot (4d) = 8 d^2$, match parameter & FLOP count by scaling by $2/3$ and rounding to a hardware Tensor Core / Metal SIMD multiple (`multiple_of = 128` or `256`):
```python
def compute_glu_intermediate_size(d_model: int, ffn_mult: float = 4.0, multiple_of: int = 256) -> int:
    raw = int(2 * (ffn_mult * d_model) / 3)
    return multiple_of * ((raw + multiple_of - 1) // multiple_of)
```

## 2. Fused `gate_up_proj` & Tensor Parallelism (TP) Sharding Trap
- **Single-GPU / Inference Fusion**: Concatenate $[W_{\text{gate}}; W_{\text{up}}] \in \mathbb{R}^{d \times 2 d_{\text{ff}}}$ into one `gate_up_proj` GEMM to launch 1 large matmul instead of 2 smaller matmuls, then split: `gate, up = gate_up.chunk(2, dim=-1)`.
- **Tensor Parallelism (Megatron / vLLM / DeepSeek) Sharding Bug**:
  - Under $N$-way Column-Parallel sharding, **NEVER split a pre-concatenated `[gate; up]` matrix naively into $N$ contiguous slices** (`chunk(tp_world_size)`), or ranks $0 \dots N/2-1$ will only receive `gate` weights and ranks $N/2 \dots N-1$ will only receive `up` weights!
  - Instead, shard `W_gate` into $N$ slices and `W_up` into $N$ slices independently, then concatenate `[W_gate_rank_i; W_up_rank_i]` per rank so every rank computes its local `SiLU(gate_i) * up_i` before `RowParallelLinear` (`all_reduce`) on `W_down`.

## 3. Memory & Low-Precision Optimization
1. **Activation Checkpointing / Fused Backward Recompute**:
   - Unfused `SwiGLU` stores `gate` ($B \cdot S \cdot d_{\text{ff}}$), `up` ($B \cdot S \cdot d_{\text{ff}}$), **and** `silu(gate) * up` ($B \cdot S \cdot d_{\text{ff}}$) for backward.
   - In custom Triton / Liger-Kernel / CUDA / MLX ops, save only `[gate, up]` from `gate_up_proj` and **recompute `silu(gate) * up` in registers** during `down_proj` backward — cutting FFN activation VRAM by **33–50%**.
2. **FP16 Overflow Before `down_proj`**:
   - Multiplication `SiLU(gate) * up` squares outlier dynamic range (e.g., $300 \times 300 = 90000 > 65504$, causing `Inf`/`NaN` in FP16 on Gemma/Qwen/LLaMA). Run GLU FFNs in **BF16**, or upcast `down_proj` input / clamp intermediate product in FP16 inference engines.

## 4. Verification
- Verify `param_count(GLU_FFN) ≈ param_count(Standard_4d_FFN)` and confirm `d_ff % 128 == 0` (or `256`).
- Test fused `gate_up_proj` vs separate `gate_proj` + `up_proj` forward & backward parity (`torch.allclose(..., atol=1e-5)` in FP32, `1e-2` in BF16), and test TP-2 split parity against TP-1.

## Related skills
- `smooth-self-gated-activations` — `SiLU` and `GELU` approximation parity details (`Gemma` uses `gelu_pytorch_tanh`!).
- `mlx-moe` — gated expert FFNs on Apple Silicon.
- `training-memory-optimization` — selective activation checkpointing for Transformer FFNs.
