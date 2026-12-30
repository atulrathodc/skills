---
name: kernel-fusion-compiler-and-graph-optimization
description: Eliminate Python/CPU launch overhead and HBM memory round-trips using torch.compile (fixing graph breaks & recompilation storms), CUDA Graphs, Triton/Metal operator fusion (Liger-Kernel chunked Cross-Entropy, RMSNorm+Residual, SwiGLU), and Tensor Core memory alignment.
triggers: [torch.compile, torchinductor, graph break, cuda graphs, cudagraph, kernel fusion, triton kernel, liger kernel, fused cross entropy, fused rmsnorm, memory coalescing, tensor core alignment, nhwc]
aliases: [torch-compile-optimization, cuda-graphs, kernel-fusion, liger-kernel, tensor-core-alignment]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[torch-compile|cuda-graphs|triton-fusion|alignment]"
---

# Kernel Fusion, `torch.compile` & `CUDA Graphs` Optimization Playbook

Use this skill when profiling (`torch.profiler` / Nsight Systems / Metal System Trace) reveals small-kernel HBM bandwidth thrashing, Python dispatch gaps between GPU kernels, `torch.compile` recompilation stalls, or misaligned Tensor Core fallbacks.

## 1. `torch.compile` (`TorchInductor`) Without Graph Breaks or Recompile Storms
1. **Hunt & Eliminate Graph Breaks First**:
   - Run with `TORCH_LOGS="graph_breaks,recompiles"` or `torch._dynamo.explain(model)(*inputs)`.
   - **Common Culprits**: `.item()` / `if tensor.sum() > 0:` data-dependent Python branches on GPU tensors (replace with `torch.where`), `print()` / logging inside `forward`, in-place mutations on views crossing autograd boundaries, and unguarded third-party C++/NumPy calls.
2. **Prevent Dynamic-Shape Recompilation Storms**:
   - Passing varying sequence lengths `S = 13, 14, 15...` with static shape specialization triggers a multi-second Triton compilation per length!
   - Either pad inputs to **power-of-2 / coarse shape buckets** (`[128, 256, 512, 1024, 2048, 4096]`) **or** mark sequence dimensions explicitly via `torch._dynamo.mark_dynamic(input_ids, 1)` (`dynamic=True`), and compile **individual repeating `TransformerBlock` modules** rather than one giant unrolled 80-layer graph (cuts compile time $10\times$ with identical kernel fusion!).
3. **Choose the Right Mode**:
   - Training (variable shapes / FSDP): `torch.compile(block, mode="default")` (fuses elementwise/reductions cleanly without fragile CUDA Graph buffer collisions).
   - Fixed-bucket low-latency inference: `mode="reduce-overhead"` or `"max-autotune"` (autotunes Triton GEMM tile configs + captures CUDA Graphs).

## 2. `CUDA Graphs` for Decode (Crushing CPU Launch Overhead)
- A 32-layer Transformer decode step launches $300+$ tiny kernels taking only $3\text{–}10\;\mu\text{s}$ each on an H100, while Python + CUDA driver launch takes $8\text{–}15\;\mu\text{s}$ per kernel — making the GPU **>50% CPU-bound**!
- **Capture Rules**:
  - Pre-allocate **static input/output/KV-index tensor buffers** for fixed batch buckets (`B ∈ [1, 2, 4, 8, 16, 32, 64]`), copy live token IDs and `cache_position` into the static buffers (`static_ids.copy_(live_ids)`), and call `graph.replay()`!
  - **Invariants**: Zero host-device synchronization (`.cpu()`, `.item()`), zero dynamic memory allocations, and fixed memory addresses inside the captured region (use a shared `graph_pool_handle` across bucket graphs so static workspaces share VRAM!).

## 3. Four Highest-ROI Fused Kernels (Training & Inference)
1. **Fused Chunked Linear Cross-Entropy (`LigerFusedLinearCrossEntropyLoss` / `Cut-Cross-Entropy`)**:
   - Computes `lm_head` projection + `LogSoftmax` + `NLL` + backward gradients in sequence chunks (`chunk_size = 1024`) inside SRAM without **ever** materializing `[B * S, Vocab]` FP32 logits — saves **2–8 GB VRAM** and speeds up large-vocab (`128K–256K`) LLM training by **20%+**!
2. **Fused `Add + RMSNorm` (+ Optional FP8/INT8 Quantize)**: Fuses residual addition `h = x + r`, FP32 variance reduction, weight multiply, and next-layer input quantization into **1 HBM read + 1 HBM write** (instead of 4 round-trips).
3. **Fused `QKV RoPE + Paged KV-Cache Scatter`**: Applies rotary embeddings in registers and writes directly into paged KV blocks without intermediate contiguous copies.
4. **Fused `SwiGLU` / `GeGLU` with Backward Recompute**: Saves $33\text{–}50\%$ FFN activation HBM.

## 4. Tensor Core Alignment & Memory-Layout Rules
- **Pad All Matrix Dimensions (`M, N, K`) to Multiples of `64` or `128`** (`pad_to_multiple_of=64` on `vocab_size`, `d_ff` multiples of `128`/`256`): an unaligned `vocab_size = 32001` forces cuBLAS/Cutlass onto slow unvectorized scalar/simt alignment epilogues ($2\text{–}3\times$ slower LM-head GEMM!).
- **Data Loader & Vision Layout**: Use `model.to(memory_format=torch.channels_last)` (`NHWC`) for FP16/BF16 Conv2d Tensor Cores, `DataLoader(..., pin_memory=True, num_workers>=4, persistent_workers=True)`, and `.to(device, non_blocking=True)`.
- **Apple Silicon `MLX`**: Wrap pure functional blocks with `@mx.compile` (`shapeless=True` only when graph structure is strictly shape-independent) so elementwise chains fuse into single Metal compute encoders.

## 5. Verification
- Profile 5 steady-state steps after warmup (`torch.profiler.profile`), assert **0 unexpected recompilations** during steady state, confirm GPU stream busy time $> 90\%$, and verify fused kernel numeric parity (`torch.allclose` forward + `.grad` backward) against eager FP32.

## Related skills
- `mlx-kernels` — custom Metal compute kernels for Apple Silicon MLX.
- `gated-linear-unit-activations` — `SwiGLU` intermediate-size hardware alignment.
