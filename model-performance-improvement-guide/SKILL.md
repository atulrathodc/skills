---
name: model-performance-improvement-guide
description: Diagnose and improve neural model performance across both Accuracy/Quality (reasoning, calibration, convergence, data signal) and Speed/Efficiency (Roofline TTFT/TPOT, throughput, VRAM, quantization, kernels).
triggers: [model performance, improve model performance, roofline model, arithmetic intensity, ttft, tpot, itl, tokens per second, accuracy vs latency, pareto frontier, model bottleneck]
aliases: [model-performance-guide, improve-model-performance, roofline-diagnosis, latency-vs-accuracy]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[accuracy|latency|throughput|memory or target-model]"
---

# Model Performance Improvement Master Guide (Quality & Systems Roofline)

"Improving model performance" spans two orthogonal axes — **Predictive Quality / Accuracy** and **Hardware Speed / Throughput / Memory Efficiency**. Always measure and classify the bottleneck *before* picking an optimization technique.

## 1. Bottleneck Diagnosis → Technique Routing Matrix
| Observed Bottleneck | Root Cause Regime | Highest-ROI Techniques | Detailed Playbook |
| :--- | :--- | :--- | :--- |
| **High `TPOT` / slow single-stream `tok/s`** | **HBM Memory-Bandwidth Bound** (low arithmetic intensity $\approx 1\text{–}4$ FLOPs/Byte) | **Weight-Only `W4A16` (`AWQ`/`GGUF`/`MLX`)**, **`EAGLE-3`/`MTP` Speculative Decoding**, **`GQA`/`MLA`**, **`CUDA Graphs`** | `weight-activation-and-kv-quantization`, `speculative-and-parallel-decoding` |
| **High `TTFT` on long prompts / slow ViT/DiT** | **Compute (`TFLOP/s`) Bound** (high arithmetic intensity $> 150$ FLOPs/Byte) | **`FP8` / `W8A8` Tensor Cores**, **Prefix `RadixAttention` Cache**, **`ToMe` / Block-Sparse (`NSA`/`MoBA`)**, **`Chunked Prefill`** | `serving-batching-and-kv-system-optimization`, `pruning-sparsity-and-dynamic-compute` |
| **Low multi-user throughput / KV OOM** | **KV-Cache Capacity & Scheduling Bound** | **Continuous Batching**, **`FP8`/`INT4` (`KIVI`) KV Quant**, **`P/D` Disaggregation**, **Paged/Radix KV** | `serving-batching-and-kv-system-optimization` |
| **Low GPU utilization (`MFU < 30%`) / Python gaps** | **Host CPU Launch or Multi-GPU Comm Bound** | **`torch.compile`**, **`CUDA Graphs`**, **Fused Triton/`Liger` Kernels**, **NVLink `TP` + overlapped `FSDP2` + `SAC`** | `kernel-fusion-compiler-and-graph-optimization`, `distributed-training-and-parallelism-scaling` |
| **Hard reasoning / math / code errors at `pass@1`** | **Insufficient Test-Time Search or Decoding Noise** | **`PRM`-Guided Tree Search / `Best-of-N`**, **Execution-Feedback Revision**, **`Min-P` / `DoLa`**, **RLVR (`DAPO`)** | `test-time-scaling-and-decoding-quality` |
| **Slow training convergence / loss spikes / plateau** | **Optimizer Conditioning or LR Schedule Gap** | **`Muon` (2D hidden) + `AdamW`**, **`WSD` Cooldown + Checkpoint Averaging**, **`QK-Norm` + `Z-Loss`**, **`μP`** | `optimizer-stabilization-and-convergence-techniques` |
| **Val accuracy ceiling / confident wrong scores** | **Label Noise, Boilerplate Tokens, or Miscalibration** | **`Rho-1` Excess-Loss Token Selection**, **Confident-Learning Label Audit**, **Verified Synthetic Data**, **Temperature Calibration + Ensembling** | `data-centric-and-calibration-performance` |

## 2. Roofline Arithmetic Intensity Check (Do the Math First!)
Compare your operation's arithmetic intensity $I = \frac{\text{FLOPs}}{\text{Bytes Moved}}$ against the hardware **Ridge Point** $I^* = \frac{\text{Peak Tensor TFLOP/s}}{\text{Peak HBM TB/s}}$ (e.g., H100 BF16: $989 / 3.35 \approx 295$ FLOPs/Byte; Apple M3 Max FP16: $\approx 70$ FLOPs/Byte):
- For dense linear GEMM $[B_{\text{tok}}, K] \times [K, N]$ with $b_w$-byte weights ($K, N \gg B_{\text{tok}}$): $I \approx \frac{2 B_{\text{tok}} K N}{b_w K N} = \frac{2 B_{\text{tok}}}{b_w}$.
- At **`batch_tokens = 1` (`BF16`, $b_w = 2$)**: $I \approx 1 \ll 295$ — **99.6% of Tensor Core compute sits idle waiting on HBM!** Shrinking weight bytes ($b_w: 2 \to 0.5$ via 4-bit) or verifying $4$ draft tokens in parallel ($B_{\text{tok}}: 1 \to 5$) scales speed **linearly**!
- At **`batch_tokens >= 256`**: $I \ge 256$ (Compute-Bound) — weight-only W4A16 dequantization **no longer speeds up GEMMs** (and can add dequant overhead); switch to native **`FP8` / `INT8` (`W8A8`) Tensor Cores** or **structured pruning**!

## 3. Benchmarking Discipline
- Always separate **warm-up iterations** ($\ge 3$ runs for JIT / CUDA Graph / Metal shader compilation) from timed runs, synchronize device clocks (`torch.cuda.synchronize()` / `mx.eval(...)`) before reading wall timers, and report **both** Systems metrics (`TTFT`, `P50/P99 TPOT`, `tok/s`, `Peak VRAM`) **and** Quality parity (`eval metric delta` on the same seed/dataset).
