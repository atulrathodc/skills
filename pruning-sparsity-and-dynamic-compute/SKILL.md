---
name: pruning-sparsity-and-dynamic-compute
description: Accelerate models via Structured Depth/Width Pruning (Minitron, ShortGPT, SliceGPT), Hardware 2:4 Semi-Structured Tensor-Core Sparsity (Wanda, SparseGPT), Training-Free Visual Token Merging (ToMe, FastV), Early Exiting (LayerSkip), and Mixture-of-Depths (MoD).
triggers: [structured pruning, unstructured pruning, 2:4 sparsity, semi-structured sparsity, wanda pruning, sparsegpt, slicegpt, shortgpt, token merging, tome, fastv, early exit, layerskip, mixture of depths, dynamic compute]
aliases: [structured-pruning, wanda-sparsegpt, semi-structured-2-4, token-merging-tome, mixture-of-depths, early-exit]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[structured|2:4-sparse|tome|early-exit|mod]"
---

# Pruning, Hardware 2:4 Sparsity, Token Merging & Dynamic Compute Playbook

Use this skill to permanently remove redundant weights, layers, channels, or runtime sequence tokens for **real wall-clock speedup** (avoiding theoretical FLOP reductions that run slower on GPUs).

## 1. The Cardinal Hardware Sparsity Rule (Why Unstructured 50% Zeros Give `1.0x` Speed!)
- **Unstructured weight pruning** (setting individual $W_{ij} = 0$) leaves dense tensor shapes intact and causes irregular memory indirection on GPUs — delivering **zero speedup** unless sparsity exceeds $> 85\text{–}90\%$ on specialized CPU (`DeepSparse`) or custom CSR decode kernels.
- **Two Formats That Deliver Real GPU / NPU Speedup Today**:
  1. **Hardware `2:4` Semi-Structured Sparsity** (at most 2 non-zeros per contiguous 4-element block along $K$): Accelerated natively in silicon by NVIDIA Ampere/Ada/Hopper/Blackwell Sparse Tensor Cores (`torch.sparse.to_sparse_semi_structured`, `cusparseLT`) for up to **$1.5\text{–}2.0\times$ GEMM speedup + $40\%$ weight compression**.
  2. **Structured Width & Depth Pruning** (dropping entire layers, GQA head groups, or FFN intermediate rows/cols): Produces **smaller dense matrices** that run faster out-of-the-box on **every** GPU, Apple Silicon Metal, CPU, and NPU with zero special kernels!

## 2. One-Shot Calibration Pruning (`Wanda`, `SparseGPT`) & Structured Healing (`Minitron`)
- **`Wanda` (Pruning by Weights AND Activations — Zero Backprop / Zero Hessian Inverse!)**:
  - Score every weight by $S_{ij} = |W_{ij}| \cdot \|X_j\|_2$ (where $\|X_j\|_2$ is the L2 norm of input feature $j$ across 128 calibration sequences) and compare **per-output-row** (or per `4`-element group for `2:4` sparsity). Runs in seconds on a 70B model without OOM!
- **`SparseGPT`**: One-shot Cholesky Hessian inverse updates remaining weights in each row to compensate for zeroed weights — slightly higher accuracy at extreme sparsity (`2:4` + `INT4` joint compression).
- **Structured Depth + Width Pruning (`ShortGPT` / `Minitron`)**:
  - **Depth (`Block Influence`)**: Measure $\text{BI}_l = 1 - \mathbb{E}\!\left[\frac{X_{\text{in}, l} \cdot X_{\text{out}, l}}{\|X_{\text{in}, l}\|_2 \|X_{\text{out}, l}\|_2}\right]$. Deep middle-to-late residual blocks often have $\text{BI}_l < 0.05$ (near-identity); never drop the first 2 or final 2 blocks!
  - **Width**: Rank FFN neurons (`gate/up` paired with `down` columns!) and whole `GQA` groups by mean activation L2 norm, keep hardware-aligned multiples (`% 128 == 0`), and **always follow >15% structured pruning with brief Teacher Logit KD healing** (`Minitron` recipe).

## 3. Runtime Token Pruning & Merging (`ToMe`, `FastV` — 2–4× ViT / Diffusion / VLM Speedup)
Sequence FLOPs scale as $O(S)$ in MLPs and $O(S^2)$ in Attention — dropping redundant tokens accelerates the **unchanged** model immediately:
- **`ToMe` (Token Merging — Training-Free ViT & Diffusion Acceleration)**:
  - Split tokens into alternating sets $A, B$, compute cosine similarity using already-computed attention Key vectors $K$, match top-$r$ most similar pairs via **1-step Bipartite Soft Matching** (parallel, non-iterative!), merge via weighted average, and add **Proportional Attention** ($\operatorname{softmax}(Q K^T / \sqrt{d} + \log s)$ where $s_j$ tracks merged token count!).
- **VLM Visual Token Pruning (`FastV` / `SparseVLM`)**:
  - In VLMs, after Transformer Layer 2, $> 70\%$ of image patch tokens receive near-zero attention from text/instruction tokens. Prune bottom-$R\%$ lowest-attended visual tokens at Layer 2–3 to slash prefill FLOPs **and** shrink KV cache by $50\text{–}75\%$!

## 4. Dynamic Conditional Compute (`Mixture-of-Depths` `MoD` & `LayerSkip` Early Exit)
- **`Mixture-of-Depths` (`MoD`)**: A lightweight scalar linear router per block selects only the top-$C$ tokens ($k/S$, e.g. $12.5\%\text{–}50\%$) to enter Attention + FFN while remaining tokens bypass via the residual skip connection — guaranteeing **static, deterministic tensor shapes**! (Train router with auxiliary predictor or causal z-loss so token selection during autoregressive decode doesn't depend on future tokens' top-$k$ rank!).
- **`LayerSkip` (Unified Early Exit + Self-Speculation)**: Train with progressive layer-dropout + early-exit LM-head loss so easy tokens exit at layer $L_{\text{early}} < L$, or use the early-exit draft tokens to self-speculate and verify through remaining layers $L_{\text{early}}..L$!

## 5. Verification
- Verify pruned tensor dimensions remain divisible by `64`/`128` (pruning `d_ff = 11008 -> 8806` drops Tensor Core alignment and can run **slower** than `8832`!).
- Measure end-to-end latency (`ms/token` or `img/sec`) with `CUDA` / `Metal` synchronization alongside task accuracy before and after KD healing.

## Related skills
- `distillation-and-teacher-student-finetuning` — `Minitron` logit KD healing after structured pruning.
- `speculative-and-parallel-decoding` — pairing `LayerSkip` early-exit heads with lossless verification.
