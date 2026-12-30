---
name: flash-paged-and-distributed-attention
description: Implement and debug IO-aware hardware attention kernels, KV-cache paging, and multi-GPU sequence parallelism (FlashAttention-2/3, FlashDecoding Split-K, PyTorch FlexAttention/SDPA, PagedAttention, RadixAttention, Ring/Striped/Ulysses Context Parallelism).
triggers: [flash attention, flashattention, flashattention-2, flashattention-3, flash decoding, flexattention, flex_attention, sdpa, scaled_dot_product_attention, pagedattention, paged attention, radixattention, ring attention, context parallelism, sequence parallelism]
aliases: [flash-attention, flashattention, flex-attention, paged-attention, ring-attention, flash-decoding]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[flash|flex|paged|ring|ulysses]"
---

# Flash, Paged & Distributed Context-Parallel Attention Playbook

Use this skill when integrating or writing IO-aware attention kernels (`FlashAttention-2/3`, `FlashDecoding`, PyTorch `FlexAttention`/`SDPA`, MLX Metal SDPA), serving engines (`PagedAttention`, `RadixAttention`), or multi-GPU long-context training (`Ring` / `Striped` / `Ulysses` Context Parallelism).

## 1. `FlashAttention` (1 / 2 / 3) & `FlashDecoding` (Split-K)
- **Tiling + Online Softmax Invariant**: Tile $Q$ ($B_r$) and $K, V$ ($B_c$) in on-chip SRAM; never write the $S \times S$ score matrix to HBM. Store only output $O$ and log-sum-exp $L = m + \log(\ell) \in \mathbb{R}^{B \times H \times S}$ (in **FP32**) to recompute $P_{ij} = \exp(S_{ij} - L_i)$ on the fly during backward!
- **Tensor Layout & Contiguity Trap**:
  - `flash_attn_func(q, k, v)` expects **`[batch, seqlen, nheads, headdim]`** (`BSHD`) in `fp16` or `bf16` (or `fp8` in FA-3), **NOT** PyTorch SDPA's `[batch, nheads, seqlen, headdim]` (`BHSD`)! Passing `BHSD` into `flash_attn_func` without transposing swaps `seqlen` and `nheads` silently when shapes happen to be valid!
  - Variable-length packed batches (`flash_attn_varlen_func`) require `cu_seqlens_q` / `cu_seqlens_k` in **`int32`** (not `int64`), starting at `0`, monotonically non-decreasing, with accurate `max_seqlen_q`/`k`.
- **`FlashDecoding` (Autoregressive Decode with Long KV)**:
  - Standard FlashAttention parallelizes over `batch * nheads * q_tiles` — when `S_q == 1` and `batch` is small, most SMs sit idle!
  - Split $K, V$ along the sequence dimension into $C$ splits; each split computes `(O_c, LSE_c)` independently, followed by an exact associative LSE reduction:
    $$L = \log \sum_{c=1}^C \exp(\text{LSE}_c), \qquad O = \sum_{c=1}^C \exp(\text{LSE}_c - L) \, O_c$$

## 2. PyTorch `FlexAttention` & `SDPA` Backend Dispatch
- **`FlexAttention` (`torch.nn.attention.flex_attention`)**:
  - Express custom bias/modifications (ALiBi, soft-capping, sliding window, document packing, prefix-LM) via pure elementwise `score_mod(score, b, h, q_idx, kv_idx)` **plus** `create_block_mask(mask_mod, B, H, Q_LEN, KV_LEN)`!
  - **Performance Rule**: Cache `BlockMask` once per batch/document boundary (do **not** rebuild `create_block_mask` inside every Transformer layer!), and always wrap `flex_attention` with `torch.compile` (eager unfused fallback materializes $O(S^2)$ memory!).
- **`SDPA` Silent Math Fallback Check**: Wrap critical training paths with `torch.nn.attention.sdpa_kernel([SDPBackend.FLASH_ATTENTION, SDPBackend.CUDNN_ATTENTION])` during benchmarking to catch silent fallback to slow $O(S^2)$ `SDPBackend.MATH` (triggered by unsupported head dims $> 256$, non-contiguous strides, or unaligned bias masks).

## 3. `PagedAttention` & `RadixAttention` (Serving KV Memory)
- **PagedAttention (vLLM)**: Partition physical KV HBM into fixed-size blocks (e.g., `block_size = 16` tokens) indexed via a per-sequence `block_table` (`logical_block -> physical_block`), eliminating $> 60\%$ internal/external KV fragmentation and enabling copy-on-write beam/parallel sampling.
- **RadixAttention (SGLang)**: Maintain completed and active KV blocks in an LRU-evicted **Radix Tree** keyed by token-ID prefixes — automatically reuses system prompts, few-shot examples, multi-turn chat history, and tree-of-thought branches across requests.

## 4. Multi-GPU Context Parallelism (`Ring` / `Striped` / `Ulysses`)
- **DeepSpeed `Ulysses`**: All-to-All transpose from sequence-sharded `[B, S/P, H, D]` to head-sharded `[B, S, H/P, D]`, run standard local `FlashAttention`, All-to-All back. Fastest communication volume, bounded by $P \le H_{kv}$.
- **`Ring Attention` + Zigzag / Striped Causal Load Balancing**: Pass KV chunks around a P2P GPU ring overlapping `send/recv` with blockwise LSE-merged FlashAttention. **Never partition causal sequences into naive contiguous chunks `[0..S/P), [S/P..2S/P)`** — rank 0 would skip $P-1$ future blocks (idle!) while rank $P-1$ computes all $P$ blocks! Assign each rank $i$ symmetric complementary chunks `(i, 2P - 1 - i)` (**Zigzag Ring Attention**) for exact 100% FLOP balance across all GPUs.

## 5. Verification
- Verify associative LSE merge identity: `split_k_attention(Q, K, V, splits=4)` must match single-pass `FlashAttention` within `atol=1e-5` (FP32 LSE) / `1e-3` (BF16 output), and Zigzag Ring-2 output/grads must match single-GPU packed varlen output.

## Related skills
- `simplex-and-routing-activations` — Online Softmax running `(m, l)` equations.
- `multi-head-grouped-and-latent-attention` — GQA and MLA Split-K decode absorption.
- `kv-cache` — continuous batching and quantized FP8/INT4 KV cache policies.
