---
name: sparse-windowed-and-sink-attention
description: Design sub-quadratic token-sparse, sliding-window, streaming-sink, dilated, and hardware-aligned trainable block-sparse attention (Sliding Window SWA, StreamingLLM Attention Sinks, Longformer/BigBird, Dilated/LongNet, DeepSeek NSA, Moonshot MoBA).
triggers: [sliding window attention, swa, attention sink, streamingllm, sparse attention, block sparse attention, longformer, bigbird, dilated attention, native sparse attention, nsa, moba, mixture of block attention]
aliases: [sliding-window-attention, swa, sparse-attention, streaming-llm, native-sparse-attention, nsa, moba]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[swa|sink|nsa|moba|dilated]"
---

# Sparse, Sliding-Window, Sink & Block-Sparse Attention Playbook

Use this skill when scaling sequence length with sub-quadratic $O(S \cdot W)$ or $O(S \cdot B \cdot k)$ sparse attention patterns, infinite streaming KV caches, or trainable hardware-aligned block-sparse routing (`NSA`, `MoBA`).

## 1. Sliding Window Attention (`SWA`) & Interleaved Hybrid Schedules
- **Pure `SWA` vs Interleaved Local-Global**:
  - In pure `SWA` (window $W$, e.g. $4096$), token $t$ attends only to $[t - W + 1, t]$. Effective theoretical receptive field grows linearly with depth ($L \times W$), **but** exact needle-in-a-haystack retrieval beyond $W$ degrades sharply.
  - **Best Practice (Gemma-2 / Gemma-3 / Command-R / Llama-4)**: Interleave **local `SWA` layers with periodic full global attention layers** (e.g., `5:1` or `3:1` local-to-global ratio, with smaller $W = 1024$ on local layers) — cuts total KV-cache memory by **65–80%** while preserving 100% long-range retrieval!
- **Rolling Ring-Buffer KV Cache**: For `SWA` layers during decode, allocate a fixed circular buffer of length $W$ and overwrite slot `step % W` — never grow the KV tensor past $W$.

## 2. Attention Sinks & `StreamingLLM` (Infinite Generation Without Eviction Collapse)
- **Why Pure Window Eviction Collapses**: Softmax forces $\sum_j p_j = 1$; transformers learn to dump excess attention budget onto initial tokens (`token 0..3`, "attention sinks") even when semantically irrelevant. Evicting `token 0` causes catastrophic logit & perplexity explosion!
- **Two Exact Fixes**:
  1. **Training-Free (`StreamingLLM` Cache)**: Permanently pin the first $S_{\text{sink}} = 4$ tokens `[0, 1, 2, 3]` + the latest $W - 4$ rolling tokens. **CRITICAL RoPE Rule**: Apply RoPE using **in-cache contiguous positions `[0, 1, ..., W-1]`** (re-rotating keys relative to cache slots, *not* their original stream positions `[0, 1, 2, 3, 50000, 50001, ...]`), or out-of-distribution phase gaps break attention!
  2. **Architectural (Train-Time)**: Use `Softmax1` ($\frac{e^{x_i}}{1 + \sum e^{x_j}}$) or prepend a dedicated learnable **Sink KV Token** per head (`GPT-OSS` / learnable sink bias `s_h` in the softmax denominator: $\frac{e^{x_i}}{e^{s_h} + \sum_j e^{x_j}}$), eliminating activation outliers entirely.

## 3. Hardware-Aligned Dynamic Block-Sparse Attention (`NSA` & `MoBA`)
Token-level unstructured sparsity (`top-k` individual tokens) runs **slower** than dense FlashAttention on GPUs due to scattered non-coalesced HBM gathers! Always route at **contiguous Tensor-Core block granularity** (block size $B \in \{64, 128\}$):
- **DeepSeek `NSA` (Native Sparse Attention — End-to-End Trainable)**:
  - Combines **3 gated parallel attention branches** per query $q_t$:
    1. **Compressed Coarse Branch**: MLP/conv compresses contiguous $K, V$ blocks of stride $d$ into summary tokens capturing global context.
    2. **Selected Fine Branch**: Uses importance scores derived directly from the coarse attention map to gather top-$n$ fine KV blocks (shared across GQA head groups so all query heads in a group load the **same** KV blocks into SRAM once!).
    3. **Sliding Window Branch**: Local recent window $w$ via separate KV so local shortcut gradients don't starve sparse block selection learning.
- **Moonshot `MoBA` (Mixture of Block Attention)**:
  - Zero extra router parameters: compute block key centroids $\bar{k}_b = \frac{1}{B}\sum_{j \in \text{block } b} k_j$, score $s_b = q_t \cdot \bar{k}_b$, always include the current causal block containing $t$ + top-$k$ historical blocks, and dispatch packed variable-length block slices directly through `flash_attn_varlen`!

## 4. Fixed Strided & Dilated Patterns (`Longformer` / `BigBird` / `Dilated`)
- Combine local window + task-specific **Global Tokens** (`[CLS]`, prompt instructions — symmetric bidirectional: global attends to all, all attend to global). For **Dilated Attention**, vary dilation rate $r$ across heads within the same layer ($r \in \{1, 2, 4, 8\}$) so every layer integrates multiscale distances simultaneously.

## 5. Verification
- Verify causal leak-freedom: perturbing token $t + 1$ (including inside coarse compressed blocks or block centroids $\bar{k}_b$ in `NSA`/`MoBA`!) must change output at step $\le t$ by **strictly `0.0`**! (Never include future tokens inside a causal block centroid!).
- Benchmark real wall-clock speedup vs dense `FlashAttention-2` at target $S$ (block-sparse overhead typically crosses break-even at $S \ge 8\text{K}\text{–}16\text{K}$).

## Related skills
- `flash-paged-and-distributed-attention` — `FlexAttention` `BlockMask` and `flash_attn_varlen` kernels.
- `simplex-and-routing-activations` — `Softmax1` / learnable sink denominator math.
- `positional-attention-encodings` — RoPE slot re-indexing for rolling sink caches.
