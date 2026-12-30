---
name: multi-head-grouped-and-latent-attention
description: Implement and optimize Multi-Head (MHA), Multi-Query (MQA), Grouped-Query (GQA), DeepSeek Multi-Head Latent Attention (MLA with matrix absorption), and Differential Attention (DiffAttn).
triggers: [multi-head attention, mha, grouped query attention, gqa, multi-query attention, mqa, multi-head latent attention, mla, deepseek mla, differential attention, diffattn, repeat_kv]
aliases: [mha-gqa-mqa, grouped-query-attention, gqa, multi-head-latent-attention, mla, differential-attention]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[mha|gqa|mqa|mla|diffattn]"
---

# MHA, GQA, MQA, Multi-Head Latent (MLA) & Differential Attention Playbook

Use this skill when implementing Transformer self-attention projections, compressing KV caches via head grouping (`GQA`/`MQA`) or low-rank latent projection (`MLA`), uptraining MHA checkpoints to GQA, or canceling distractor noise with `Differential Attention`.

## 1. `MHA` vs `MQA` vs `GQA` Head Geometry & Tensor Parallelism
Let $H_q$ be query heads, $H_{kv}$ be key/value heads ($H_q \bmod H_{kv} = 0$, group size $g = H_q / H_{kv}$), and head dimension $d_h$:
- **`MHA` ($H_{kv} = H_q$)**: Maximum KV capacity, highest decode memory traffic.
- **`MQA` ($H_{kv} = 1$)**: Minimum KV cache ($1/H_q$), but can degrade quality or require wider FFN compensation; under $T$-way Tensor Parallelism ($T > 1$), the single KV head must be replicated across all TP ranks.
- **`GQA` ($1 < H_{kv} < H_q$, typically $H_{kv} = 8$ so 8-way TP shards 1 KV head per GPU with zero replication!)**:
  - **NEVER materialize `repeat_kv` in HBM before fused attention**: expanding `K, V` from `[B, H_kv, S, d_h]` to `[B, H_q, S, d_h]` via `.repeat_interleave()` wastes $g\times$ HBM reads/writes! Pass unexpanded `K, V` directly to `flash_attn_func` (natively supports $H_q / H_{kv}$ broadcasting) or PyTorch `F.scaled_dot_product_attention(..., enable_gqa=True)` / MLX `mx.fast.scaled_dot_product_attention`.
  - **MHA → GQA Checkpoint Uptraining**: Convert an existing `MHA` model to `GQA` by **mean-pooling** $W_K$ and $W_V$ projection weights within each head group of size $g$ (never pick a single head or random-init KV), followed by ~5% token uptraining.

## 2. Multi-Head Latent Attention (`MLA` — DeepSeek-V2 / V3 / R1)
`MLA` compresses all KV heads jointly into a tiny latent vector $c_t^{KV} \in \mathbb{R}^{d_c}$ ($d_c \ll H_q d_h$, e.g., $d_c = 512$ vs $128 \times 128 = 16384$):
1. **Decoupled RoPE Requirement**:
   - Standard RoPE cannot be placed *before* latent decompression without blocking matrix absorption (because time-dependent rotation matrix $R_t$ sits between $W^{UQ}$ and $W^{UK}$!).
   - Solution: Split each query/key into a **content (`nope`)** part and a small **shared positional (`pe`)** part ($d_R = 64$):
     $$c_t^{KV} = \operatorname{RMSNorm}(h_t W^{DKV}), \quad [k_{t,i}^C; v_{t,i}^C] = c_t^{KV} W_i^{UKV}, \quad k_t^R = \operatorname{RoPE}(h_t W^{KR})$$
     $$c_t^Q = \operatorname{RMSNorm}(h_t W^{DQ}), \quad q_{t,i}^C = c_t^Q W_i^{UQ}, \quad q_{t,i}^R = \operatorname{RoPE}(c_t^Q W_i^{QR})$$
2. **Prefill vs Decode Dual Execution Mode (Matrix Absorption)**:
   - **Prefill (Compute-Bound)**: Materialize uncompressed $[k_{t,i}^C; k_t^R]$ and $v_{t,i}^C$ and run standard `FlashAttention` ($d_{qk} = d_{\text{nope}} + d_R$, $d_v = d_{\text{nope}}$).
   - **Decode (Bandwidth-Bound — MANDATORY Absorption)**: Cache **only** $(c_t^{KV} \in \mathbb{R}^{d_c},\; k_t^R \in \mathbb{R}^{d_R})$! Absorb $W_i^{UK}$ into query: $\tilde{q}_{t,i}^C = q_{t,i}^C (W_i^{UK})^T \in \mathbb{R}^{d_c}$, attend directly against cached $c_{1..t}^{KV}$ (`MQA`-shaped `[B, 1, S, d_c + d_R]`!), and absorb $W_i^{UV}$ into output projection $W_i^O$ after attention aggregation. Never decompress cached $c_{1..t}^{KV}$ during decode!

## 3. Differential Attention (`DiffAttn` — Noise-Canceling Transformer)
Splits each head's $Q, K$ into two half-dimension pairs $[Q_1; Q_2], [K_1; K_2] \in \mathbb{R}^{S \times d_h}$ ($V \in \mathbb{R}^{S \times 2 d_h}$):
$$\operatorname{DiffAttn}(X) = \left(\operatorname{softmax}\!\left(\frac{Q_1 K_1^T}{\sqrt{d_h}}\right) - \lambda \operatorname{softmax}\!\left(\frac{Q_2 K_2^T}{\sqrt{d_h}}\right)\right) V$$
- **Reparameterize $\lambda$ for Stable Dynamics**: $\lambda = \exp(\lambda_{q1} \cdot \lambda_{k1}) - \exp(\lambda_{q2} \cdot \lambda_{k2}) + \lambda_{\text{init}}$, where depth-scheduled $\lambda_{\text{init}}(l) = 0.8 - 0.6 \exp(-0.3 (l - 1))$ ($l \in 1..L$).
- **Mandatory Per-Head `RMSNorm` + $(1 - \lambda_{\text{init}})$ Scale**: Because subtracting two probability distributions changes output variance per head, apply independent `RMSNorm` to **each head output** before concatenation, then multiply by $(1 - \lambda_{\text{init}})$ to align gradient norms with standard Transformer FFN blocks.

## 4. Verification
- For `GQA`: assert native `enable_gqa=True` output matches explicit `repeat_kv` reference (`atol=1e-5` FP32).
- For `MLA`: assert **Prefill mode (decompressed KV)** and **Decode mode (matrix-absorbed $W^{UK}$ / $W^{UV}$)** produce bitwise-close outputs (`atol=1e-4` FP32, `1e-2` BF16)!

## Related skills
- `positional-attention-encodings` — Decoupled RoPE layout rules critical for `MLA`.
- `flash-paged-and-distributed-attention` — FlashMLA / MQA Split-K decode kernels.
- `attention-mechanisms-guide` — KV-cache byte budget calculations.
