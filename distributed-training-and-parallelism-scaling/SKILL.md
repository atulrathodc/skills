---
name: distributed-training-and-parallelism-scaling
description: Scale multi-GPU and multi-node training to >50% MFU using 5D Parallelism (FSDP2/ZeRO, NVLink Tensor+Sequence Parallelism, Context Parallelism, 1F1B/Zero-Bubble Pipeline Parallelism, MoE Expert Parallelism), communication overlap, and Selective Activation Checkpointing.
triggers: [5d parallelism, fsdp2, dtensor, sequence parallelism, zero-1, zero-2, zero-3, zero bubble pipeline, 1f1b, expert parallelism, selective activation checkpointing, communication overlap, mfu, allgather, reducescatter]
aliases: [5d-parallelism, fsdp2-optimization, sequence-parallelism, selective-activation-checkpointing, mfu-optimization]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[num-gpus, model-size, or seq-length]"
---

# Distributed 5D Parallelism, Overlap & Selective Checkpointing Playbook

Use this skill to maximize **Model FLOPs Utilization (`MFU`)** and eliminate multi-GPU Out-Of-Memory (`OOM`) or collective-communication stalls across single-node and multi-node clusters.

## 1. The 5D Parallelism Topology Rules (Match Collective to Interconnect!)
| Parallelism Dimension | What It Shards | Collective Pattern | Interconnect Rule |
| :--- | :--- | :--- | :--- |
| **`DP` / `FSDP2` (`ZeRO-2/3`)** | Optimizer, Gradients (+ Weights in ZeRO-3 / FSDP2) | `AllGather` (fwd/bwd) + `ReduceScatter` (bwd) — **overlappable across layers!** | Scales across inter-node InfiniBand/RoCE (`HSDP` shards `ZeRO-3` intra-node + replicates `DDP` inter-node!) |
| **`TP` + `SP` (Tensor + Sequence)** | Intra-layer `Col`/`Row` matmuls + Norm/Dropout tokens | Blocking `AllGather` + `ReduceScatter` **on critical path 4× per block!** | **Keep `TP <= 8` strictly inside 1 NVLink/NVSwitch domain!** Never run `TP` across slow PCIe/Ethernet nodes! |
| **`CP` (Context Parallelism)** | Long sequences ($S \ge 32\text{K}$) across `S/CP` chunks | `Ulysses` (`AllToAll` heads) or `Zigzag Ring` (overlapped P2P KV) | Intra-node or fast rail-optimized RDMA |
| **`PP` (Pipeline Parallelism)** | Consecutive layer stages across nodes | Tiny point-to-point `(B_micro, S, D)` boundary activations! | **Best for cross-node scaling** ($PP \in [2, 16]$ with `1F1B` interleaved or **Zero-Bubble `ZB-1P`** splitting $dX$ vs $dW$ backward!) |
| **`EP` (Expert Parallelism)** | MoE routed FFN experts across GPUs | Token `Dispatch` + `Combine` `AllToAll` (`DeepEP` RDMA/NVLink overlap) | Overlap `AllToAll` with shared-expert / attention compute (`DualPipe`) |

## 2. Selective Activation Checkpointing (`SAC` — Beating the 33% Recompute Tax)
- **Full-Block Checkpointing** saves massive VRAM by discarding all intra-block activations and recomputing the entire Transformer block during backward — **costing +33% extra FLOPs**!
- **Selective Activation Checkpointing (`SAC`, PyTorch `context_fn` / Megatron `--recompute-granularity selective`)**:
  - **SAVE** outputs of compute-expensive `Linear` GEMMs (`QKV`, `OutProj`, `Gate/Up`, `Down`) and `FlashAttention` output + `LSE`.
  - **RECOMPUTE** memory-giant, FLOP-cheap ops: **`SwiGLU`/`GeGLU` intermediates**, **`RMSNorm`/`LayerNorm`**, **`Dropout`**, and **`RoPE`**!
  - Cuts activation VRAM by **$50\text{–}70\%$** at only **$2\text{–}8\%$ runtime overhead**! Apply full-block checkpointing only to the specific subset of $k$ layers needed to fit peak HBM (`offload_to_cpu` pinned DRAM before recomputing heavy GEMMs if PCIe Gen5 is idle!).

## 3. Communication-Compute Overlap & Throughput Checklist
1. **Use `FSDP2` (`fully_shard` per `TransformerBlock` + root `model`, `DTensor`-based)** over legacy flat-parameter `FSDP1`: deterministic memory lifecycle, zero `recordStream` allocator fragmentation, clean `TP + FSDP2` 2D composition, and automatic next-layer `AllGather` prefetching!
2. **Gradient Accumulation without Redundant Syncs**: When accumulating over $M$ micro-steps (`DP` / `ZeRO-1/2`), disable gradient `ReduceScatter`/`AllReduce` on micro-steps $1..M-1$ (`no_sync()` / `set_requires_gradient_sync(False)`) so collectives fire **once** per optimizer step!
3. **Bucket & Straggler Hygiene**: Set `TORCH_NCCL_ASYNC_ERROR_HANDLING=1`, pin each rank to its NUMA-local CPU cores & NIC, pre-tokenize/pack datasets offline so ranks never hit uneven sequence lengths (1 slow rank stalls all $N$ GPUs at every collective barrier!), and enable `expandable_segments:True` in `PYTORCH_CUDA_ALLOC_CONF` to eliminate reserved-vs-allocated allocator fragmentation.

## 4. Verification
- Compute true **hardware `MFU`** $= \frac{6 \cdot P_{\text{active}} \cdot \text{tokens/sec} \; (+\text{ causal attn } 12 L S d \text{ term at long } S)}{\text{NumGPUs} \cdot \text{Peak GPU TFLOP/s}}$ (target **42–58% MFU** on H100 BF16), and verify step-0..10 loss curve matches `1-GPU` / `DDP` reference within BF16 reduction tolerance.

## Related skills
- `fsdp`, `deepspeed`, `tensor-parallelism`, `pipeline-parallelism`, `expert-parallelism` — framework quick-starts.
- `flash-paged-and-distributed-attention` — `Zigzag Ring Attention` and `Ulysses` Context Parallelism.
