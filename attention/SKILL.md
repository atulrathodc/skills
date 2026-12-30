---
name: attention
description: Master index and architectural quick-start for neural attention mechanisms across Transformers, LLMs, Vision, Multimodal Diffusion, Graphs, State-Space Hybrids, and CNNs.
triggers: [attention, self-attention, attention mechanism, attention layer]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[attention-variant or module-path]"
---

# Attention Mechanisms Master Overview

Use this skill as the quick-start router when designing, debugging, or optimizing attention layers, and load the matching specialized playbook below for deep math, sharding, and kernel invariants.

## 1. Core invariants for Any Attention Layer
1. **Separate Prefill vs Decode Bottlenecks**: Prefill is compute-bound ($O(S^2 d)$ GEMMs); autoregressive decode is HBM-bandwidth-bound ($O(S \cdot H_{kv} \cdot d_h)$ KV-cache reads). Pick `GQA`, `MQA`, or `MLA` to shrink KV traffic, not just FLOPs.
2. **Stabilize Logits Before Softmax**: Upcast softmax accumulators to `float32`, apply `QK-Norm` (per-head `RMSNorm` on $Q, K$) when training multimodal/high-LR models, and guard fully masked rows against `-inf - (-inf) = NaN`.
3. **Verify Numeric & Mask Parity**: Always test fused kernels (`SDPA`, `FlashAttention`, `FlexAttention`, `MLX`) against an eager `float32` reference (`torch.allclose` at `1e-5` FP32 / `1e-2` BF16) on non-square `(S_q != S_kv)` and left/right-padded masks.

## 2. Specialized Attention Playbooks
- `attention-mechanisms-guide` — Architecture selection matrix, roofline math, `QK-Norm`, μP scaling, and entropy/sink diagnostics.
- `multi-head-grouped-and-latent-attention` — `MHA`, `GQA`, `MQA`, DeepSeek `MLA` (low-rank KV + matrix absorption), and `Differential Attention`.
- `flash-paged-and-distributed-attention` — `FlashAttention-2/3`, `FlashDecoding`, PyTorch `FlexAttention`/`SDPA`, `PagedAttention`, `RadixAttention`, and `Ring/Ulysses` Context Parallelism.
- `sparse-windowed-and-sink-attention` — `Sliding Window (SWA)`, `StreamingLLM` attention sinks, `BigBird`/`Longformer`/`Dilated`, DeepSeek `NSA`, and `MoBA`.
- `linear-recurrent-and-hybrid-attention` — Kernelized `Linear Attention`, `Lightning Attention`, `RetNet`, `GLA`, `Gated DeltaNet`, and `Mamba-2 SSD` hybrid ratios.
- `positional-attention-encodings` — `RoPE` (interleaved vs half-split), `YaRN`/NTK scaling, `ALiBi`, `mRoPE` (2D/3D VLMs), and `iRoPE`/`NoPE`.
- `cross-multimodal-and-diffusion-attention` — Encoder-Decoder `Cross-Attention` (static KV cache), `Perceiver`/Q-Former latents, and `MMDiT` (Flux/SD3) joint attention.
- `spatial-vision-and-graph-attention` — `Swin` shifted windows, Multi-Scale `Deformable Attention`, 3D/Axial Video attention, and Graph `GATv2`.
- `additive-and-feature-channel-attention` — `Bahdanau`/`Luong` alignment, MIL gated pooling, and CNN `SE-Net`, `ECA`, `CBAM`, `Coordinate Attention`, `SimAM`.
