---
name: attention-mechanisms-guide
description: Select, scale, stabilize, and debug neural attention architectures across LLMs, Vision, Multimodal Diffusion, Audio, Graphs, and Long-Context inference with QK-Norm, mask invariants, and roofline math.
triggers: [attention architecture, choose attention, qk norm, qk-norm, attention entropy, entropy collapse, causal mask, attention mask, attention scaling, mup attention]
aliases: [attention-guide, choose-attention, attention-types, qk-norm]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[workload, context-length, or symptom]"
---

# Neural Attention Mechanisms Selection, Stabilization & Diagnostics Guide

Use this playbook to choose the right attention mechanism for a workload, size heads/KV caches for hardware arithmetic intensity, and diagnose training or inference bugs (mask inversion, `NaN` rows, entropy collapse, KV OOM).

## 1. Workload-to-Attention Decision Matrix
| Workload / Constraint | Recommended Attention | Why |
| :--- | :--- | :--- |
| **General Dense / MoE LLM ($S \le 128\text{K}$)** | `GQA` (4:1 or 8:1) or DeepSeek `MLA` + `FlashAttention-2/3` | Cuts KV-cache bandwidth 4–16× while matching `MHA` perplexity |
| **Ultra-Long Context ($128\text{K}\text{–}10\text{M}$)** | Hybrid `Gated DeltaNet`/`Mamba-2` + `GQA` (e.g. 3:1–7:1), or `NSA`/`MoBA` + `Ring Attention` | Sub-quadratic prefill + bounded or selective KV decode |
| **Infinite Streaming / Constant RAM** | `Sliding Window (SWA)` + `Attention Sinks` (`StreamingLLM`) | Strictly $O(W)$ KV memory without perplexity collapse |
| **Noise-Sensitive RAG / Retrieval LLM** | `Differential Attention` (`DiffAttn`) | Subtracts common-mode distractor attention noise |
| **Encoder-Decoder / ASR / VLM Adapter** | `Cross-Attention` (cached encoder KV) or `Perceiver` latent resampler | Decouples target decode length from dense media token count |
| **Text-to-Image / Video Diffusion** | Joint `MMDiT` (`QK-RMSNorm` per modality) + 2D/3D `mRoPE` | Bidirectional cross-modal token interaction at every layer |
| **High-Res Dense Detection / Segmentation** | `Swin` Shifted-Window or Multi-Scale `Deformable Attention` | $O(H W)$ complexity across multi-scale feature pyramids |
| **Graphs & Molecular / Relational Data** | `GATv2` (sparse edge scatter-softmax) or `Graphormer` | Dynamic neighbor ranking over arbitrary degree graphs |
| **Lightweight CNN / Mobile Backbone** | `ECA-Net`, `Coordinate Attention`, `SE-Net`, or `SimAM` | Channel/spatial recalibration at $< 1\%$ FLOP overhead |

## 2. Scaling, `QK-Norm` & Numerical Stability Guardrails
1. **Dot-Product Scaling (`1 / sqrt(d_h)` vs `1 / d_h`)**:
   - Standard Transformer scaling uses $s = d_h^{-1/2}$ (typically $d_h \in \{64, 128, 256\}$; keep $d_h$ a multiple of `64` up to `256` so FlashAttention SRAM tiles fit cleanly!).
   - Under **Maximal Update Parameterization ($\mu\text{P}$)**, switch attention scaling to $s = 1 / d_h$ (or $c / d_h$) so logit magnitudes stay $O(1)$ across width scaling.
2. **`QK-Norm` (Eliminating High-LR & Multimodal Logit Explosion)**:
   - Apply per-head `RMSNorm` (with learnable gain) to $Q$ and $K$ **before** RoPE/dot-product (`Q = q_norm(Q)`, `K = k_norm(K)` — used in ViT-22B, Gemma-3, Qwen3, Chameleon, Flux/SD3 MMDiT).
   - Bounds pre-softmax logits to $[-d_h, d_h]/\sqrt{d_h}$, eliminating attention entropy collapse (`max_prob -> 1.0`, `grad -> 0`) without needing tiny learning rates.
3. **Mask Semantics Mismatch (Top Source of Silent Attention Bugs)**:
   - **PyTorch `F.scaled_dot_product_attention(..., attn_mask=mask)`**: For **boolean** masks, `True` means **KEEP / ATTEND** and `False` means **MASK OUT**! (The exact opposite of `nn.MultiheadAttention(..., key_padding_mask=mask)` where `True` means **IGNORE / PAD**!).
   - Prefer additive float masks (`0.0` keep, `-inf` mask out) or `is_causal=True` (when $S_q == S_{kv}$ without left-padding). Note: during KV-cached chunked prefill where $S_q < S_{kv}$, `is_causal=True` in PyTorch SDPA aligns the causal diagonal to the **top-left** `(0, 0)` instead of bottom-right `(S_kv - S_q)` unless using `torch.nn.attention.bias.causal_lower_right`!

## 3. Roofline KV-Cache Budget Formula
$$\text{KV Bytes / Token} = 2 \times L \times H_{kv} \times d_h \times \text{sizeof}(\text{dtype}) \quad (\text{or } L \times (d_c + d_R) \times \text{sizeof}(\text{dtype}) \text{ for DeepSeek MLA})$$
Always compute worst-case `batch_size * max_seq_len * kv_bytes_per_token` before choosing $H_{kv}$ and $d_h$.

## 4. Verification
- Test 4 mandatory shapes: `(1) S_q == S_kv` causal prefill, `(2) S_q == 1, S_kv > 1` single-token KV decode, `(3) 1 < S_q < S_kv` chunked prefill / speculative verify, and `(4) batch with left-padding`.
- Assert step-by-step KV-cached greedy logits match full-sequence parallel prefill logits within `atol=1e-4` (FP32) / `1e-2` (BF16).

## Related skills
- `multi-head-grouped-and-latent-attention` — MHA, GQA, MQA, MLA, Differential Attention.
- `flash-paged-and-distributed-attention` — FlashAttention-2/3, FlexAttention, PagedAttention, Ring Attention.
- `simplex-and-routing-activations` — Safe/Online Softmax, Softmax1, Sparsemax, and Entmax.
