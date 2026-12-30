---
name: modern-architectures-and-training-guide
description: Select and design latest neural architectures and multi-stage training paradigms across Dense Transformer++, Fine-Grained MoE, Hybrid SSM/Titans, Diffusion LLMs, Recurrent-Depth/Coconut, Byte-Latent BLT, Omni-Modal Transfusion, JEPA World Models, Scientific Equivariant, and TabPFN/Time-Series Foundation Models.
triggers: [architecture design, model training paradigm, latest architectures, frontier architecture, pretraining design, overtraining scaling law, depth to width ratio, mid-training, peri-norm]
aliases: [architecture-design-guide, modern-model-training, frontier-architectures, pretraining-architectures]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[modality, parameter-budget, or deployment-target]"
---

# Latest Neural Architectures & Training Paradigms Master Guide

Use this master blueprint when selecting a modern neural architecture and designing its end-to-end training pipeline (objective, scaling laws, width/depth sizing, normalization topology, and multi-stage curriculum).

## 1. Frontier Architecture & Training Paradigm Selection Matrix
| Target Capability / Constraint | Latest Architecture Design | Primary Training Objective | Playbook |
| :--- | :--- | :--- | :--- |
| **Edge / On-Device / `< 14B` Dense LLM** | **Transformer++** (Peri-`RMSNorm`, `QK-Norm`, `GQA` 8-KV, `SwiGLU`, `5:1` SWA+Global, `MTP` head, tied emb $\le 3\text{B}$) | 4-Stage `CLM` + `FIM` (50% code) + `MTP` auxiliary loss | `modern-dense-transformer-architecture-training` |
| **Frontier Quality per Active FLOP (`16B–1T` total, `2B–37B` active)** | **Fine-Grained + Shared-Expert `MoE`** ($64\text{–}256$ small experts + $1\text{–}2$ shared + dense layer 0 + `MLA`/`GQA`) | `CLM` + `MTP` + **Aux-Loss-Free Dynamic Bias Routing** in `FP8` | `fine-grained-moe-architecture-and-training` |
| **Million-Token Linear Memory & Adaptive State** | **Hybrid `Mamba-2` / `Gated DeltaNet` / `RWKV-7` + `GQA`** (`3:1–7:1`), or **`Titans` / `TTT`** fast-weight memory | Chunkwise parallel associative scan / inner-loop `TTT` gradient meta-loss | `ssm-mamba-xlstm-and-ttt-architecture-training` |
| **Parallel Token Decode, Bidirectional Edit, or Image/Video Gen** | **Discrete `Block-Diffusion LLM` (`LLaDA`/`BD3-LM`)** or **`MMDiT` + 3D Causal `VAE`** | $1/t$-weighted Masked NELBO (`dLLM`) or Logit-Normal **Rectified Flow + `REPA`** | `diffusion-llm-and-flow-matching-training` |
| **Tiny Parameter Footprint with Deep Algorithmic Reasoning** | **Looped Recurrent-Depth (`Huginn` Prelude–Core–Coda)** or **Continuous Latent CoT (`Coconut`)** | Randomized unroll depth $R$ + truncated BPTT / staged latent CoT replacement | `recurrent-depth-and-latent-reasoning-architectures` |
| **Raw UTF-8 Bytes, Multilingual, DNA, or Binary Streams** | **`BLT` (Byte Latent Transformer)** dynamic entropy-patched encoder-latent-decoder | Causal next-byte CE with entropy-threshold dynamic patch pooling | `tokenizer-free-byte-and-hierarchical-architectures` |
| **Native Any-to-Any Text + Image + Full-Duplex Voice** | **`Transfusion`** (shared backbone) + **`FSQ`/`LFQ`** or **`Moshi` Temporal+Depth `RVQ`** | Joint Text `CE` + Patch `Flow-Matching` / Acoustic Delay-Pattern `RVQ` CE | `native-omnimodal-and-vision-audio-training` |
| **Physical Dynamics, Robotics & Video Representation** | **`I-JEPA` / `V-JEPA 2`** + Action-Conditioned Latent Predictor (`LAM`) | Stop-grad EMA target latent L1/L2 prediction over large 3D multi-block masks | `self-supervised-world-models-and-jepa-training` |
| **3D Molecules, Materials, Proteins & PDEs** | **$E(3)$/$SE(3)$ Equivariant (`MACE`/`Equiformer`)**, **Pairformer+DiT**, or **`FNO`/`UPT`** | Energy-conserving $-\nabla_{\mathbf{r}} E$ force matching, $SE(3)$-aug flow, spectral Sobolev loss | `geometric-equivariant-and-scientific-architectures` |
| **Zero-Shot Tabular & Probabilistic Time-Series** | **`TabPFN-v2`** (2-way row/col attn), **`TabM`+`PLR`**, **`Chronos`/`Moirai`+`RevIN`** | Synthetic `SCM` causal-prior meta-training / multi-horizon patched quantile loss | `tabular-and-timeseries-foundation-architectures` |
| **Decoupled Billion-Fact Memory, Graphs & Hard Constraints** | **`UltraMem` / `PKM`** sparse memory layers, **`GraphGPS`+`RWSE`**, **KKT/Sinkhorn layers** | Sparse Tucker-key memory CE, graph structural masking, implicit KKT differentiation | `neuro-symbolic-graph-and-retrieval-native-architectures` |

## 2. Inference-Aware Scaling Laws & Aspect-Ratio Sizing
- **Inference-Optimal Over-Training**: Classical Chinchilla ($D \approx 20 N$ tokens) minimizes *training* FLOPs alone. When amortizing inference serving cost over millions of queries, train compact models far past Chinchilla (**$D = 150 N \text{ to } 1,000 N+$ tokens**, e.g., `8B` trained on `15T` tokens) using **`WSD` (Warmup–Stable–Decay)** schedules.
- **Depth-to-Width Aspect Ratio**: Keep $d_{\text{model}} / N_{\text{layers}} \in [64, 128]$ ($L \in [24, 80]$ for `1B–70B`), `head_dim = 128` (sweet spot for `FlashAttention-2/3` SRAM tiles), `d_ff` rounded to `256` multiples, and `vocab_size` ($100\text{K}–152\text{K}$ for multilingual+code efficiency) padded to multiples of `128`.
- **Multi-Stage Pretraining Curriculum**: Never train on a static mixture from step 0 to $T$: run **(1) Diverse Web/Code Bulk Stage (80%) $\to$ (2) Mid-Training STEM/Synthetic/Reasoning + Long-Context Stage (15%) $\to$ (3) High-Purity Cooldown Annealing + Checkpoint Soup (5%)**.
