---
name: positional-attention-encodings
description: Implement and extend attention positional encodings (RoPE interleaved vs half-split layout, NTK-Aware, YaRN, Llama-3 frequency scaling, Multimodal 2D/3D mRoPE, iRoPE/NoPE, ALiBi, Relative Position Biases).
triggers: [rope, rotary position embedding, rotary embedding, yarn, ntk scaling, position interpolation, alibi, nope, irope, mrope, 2d rope, 3d rope, relative position bias]
aliases: [rope, rotary-position-embedding, yarn-rope, alibi, mrope, irope, nope]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[rope|yarn|mrope|irope|alibi]"
---

# Positional Attention Encodings Playbook (RoPE, YaRN, mRoPE, iRoPE, ALiBi)

Use this skill when implementing rotary or relative positional encodings inside attention, porting checkpoints across frameworks (HuggingFace ↔ Megatron ↔ MLX ↔ vLLM ↔ GGUF), extending context windows (`YaRN` / `Llama-3`), or building 2D/3D multimodal vision-video attention (`mRoPE`).

## 1. `RoPE` (Rotary Position Embeddings) Critical Invariants
For dimension pair $(x^{(1)}, x^{(2)})$ at token position $m$ and inverse frequency $\theta_i = \text{base}^{-2i / d_{\text{rot}}}$ ($i \in 0..d_{\text{rot}}/2 - 1$):
1. **Interleaved vs Half-Split Memory Layout Trap (Top Checkpoint Porting Bug!)**:
   - **Interleaved (`GPT-J` / original RoFormer / `DeepSeek` pe / `GGUF` norm)**: pairs adjacent elements `(x[..., 0::2], x[..., 1::2])`.
   - **Half-Split (`GPT-NeoX` / `LLaMA` / `Qwen` / `Mistral` / `Gemma`)**: pairs first half with second half `(x[..., :d//2], x[..., d//2:])` (`rotate_half(x) = cat([-x2, x1])`).
   - Mathematically isomorphic up to a permutation of $W_Q, W_K$ rows, **but incompatible on pretrained weights** unless $W_Q, W_K$ rows are permuted to match! Always check which layout a checkpoint expects.
2. **Always Compute Phases `m * inv_freq` and `cos`/`sin` in `float32`**:
   - In `bfloat16`, integer positions $m > 256$ lose mantissa precision (`bf16` has only 7 mantissa bits: positions `4096` and `4111` collapse to identical `bf16` values, completely breaking token order at long context!). Compute `freqs = outer(pos.float(), inv_freq.float())`, `cos = freqs.cos()`, `sin = freqs.sin()` in `fp32`, then cast or apply before casting back to `q.dtype`.
3. **Partial Rotary Factor (`partial_rotary_factor < 1.0`)**: Apply RoPE only to `q[..., :d_rot], k[..., :d_rot]` and pass `q[..., d_rot:], k[..., d_rot:]` unchanged.

## 2. Long-Context RoPE Extension (`PI`, `NTK`, `YaRN`, `Llama-3`)
Let scale factor be $s = L_{\text{target}} / L_{\text{orig}}$:
- **Naive Linear `PI` ($\theta_i / s$)**: Compresses high-frequency local token distances too aggressively, blurring adjacent token discrimination unless fine-tuned heavily.
- **`YaRN` (NTK-by-Parts + Softmax Temperature Scaling)** & **Llama-3 Piecewise Scaling**:
  - Partition dimensions by wavelength $\lambda_i = 2\pi / \theta_i$:
    - **High frequency ($\lambda_i < L_{\text{orig}} / \beta_{\text{fast}}$)**: **Do not interpolate** ($\gamma_i = 1$, preserves exact local n-gram resolution).
    - **Low frequency ($\lambda_i > L_{\text{orig}} / \beta_{\text{slow}}$)**: Interpolate linearly ($\theta_i / s$).
    - **Middle frequencies**: Smooth linear ramp between $\theta_i / s$ and $\theta_i$.
  - **YaRN Attention Temperature Multiplier**: Multiply `Q` and `K` (or `cos`/`sin` cache directly!) by $\sqrt{1/\tau} = 0.1 \ln(s) + 1.0$, sharpening attention entropy as context expands.

## 3. Multimodal 2D/3D `mRoPE` & Interleaved `iRoPE` / `NoPE`
- **`mRoPE` (Qwen2-VL / Qwen2.5-VL / Video DiTs)**:
  - Partition rotary head dimensions into 3 sections `(d_t, d_h, d_w)` (e.g., `[16, 24, 24]` for $d_h = 128$). Pass `[3, batch, seq]` position IDs: for text tokens all 3 coordinates equal `(pos, pos, pos)` (**mathematically identical to standard 1D RoPE!**); for image/video patches pass `(t_idx, row_idx, col_idx)`, and advance subsequent text positions by `max(t, h, w) + 1`.
- **`iRoPE` & `NoPE` (Llama-4 / Hybrid Long-Context)**:
  - Interleave RoPE local/chunked layers with **`NoPE` layers** (causal mask alone breaks permutation symmetry and encodes implicit token order!) + inference-time position-dependent logit temperature scaling $\tau(t) = 1 + \alpha \log(1 + \lfloor t / L_{\text{floor}} \rfloor)$ on `NoPE` layers for multi-million-token length extrapolation without RoPE phase wraparound.
- **`ALiBi` (`-m_h * |i - j|`)**: Zero rotary ops; assign geometric head slopes $m_h = 2^{-8 h / H}$ (for power-of-2 $H$; interpolate two $2^{-8/H}$ schedules when $H$ is not a power of 2). Implement via `FlexAttention` `score_mod` or FlashAttention `alibi_slopes` — never materialize an $[H, S, S]$ float bias tensor!

## 4. Verification
- **Shift-Invariance Property Test (`RoPE`)**: Assert `(apply_rope(q, pos=m) * apply_rope(k, pos=n)).sum() == (apply_rope(q, pos=m+delta) * apply_rope(k, pos=n+delta)).sum()` within `1e-5` in FP32 even at `delta = 100_000`!
- For `mRoPE`: verify `position_ids = stack([pos_1d, pos_1d, pos_1d])` produces **exact** (`atol=1e-6`) output parity with standard 1D `apply_rotary_pos_emb`.

## Related skills
- `multi-head-grouped-and-latent-attention` — Decoupled RoPE inside DeepSeek `MLA`.
- `sparse-windowed-and-sink-attention` — RoPE cache-slot re-indexing for `StreamingLLM`.
- `flash-paged-and-distributed-attention` — `FlexAttention` `score_mod` for zero-memory `ALiBi` and relative biases.
