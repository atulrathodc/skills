---
name: fine-tuning-methods-guide
description: Select, budget VRAM, tune hyperparameters, and prevent catastrophic forgetting across all fine-tuning paradigms (CPT, Full SFT, LoRA/DoRA/QLoRA, ReFT/OFT, DPO/SimPO/ORPO/KTO, GRPO/DAPO RLVR, Distillation, and Model Merging).
triggers: [fine-tuning, finetuning, fine tune, choose fine-tuning, vram budget, catastrophic forgetting, post-training pipeline, fine-tuning hyperparameters, lora vs full finetuning]
aliases: [fine-tuning-guide, choose-finetuning, finetuning-types, post-training-guide]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[task-goal, data-type, or gpu-budget]"
---

# Fine-Tuning Methods Selection, VRAM Math & Hyperparameter Guide

Use this master playbook to choose the right adaptation paradigm (or decide when RAG/prompting suffices), compute exact GPU/Unified-Memory budgets before launching runs, set method-specific learning rates, and prevent catastrophic forgetting.

## 1. End-to-End Adaptation Decision Matrix
| Goal & Available Data | Recommended Method | Typical LR | Detailed Playbook |
| :--- | :--- | :--- | :--- |
| **Fresh volatile facts / citations** | **RAG + Reranker** (do *not* fine-tune volatile facts into weights!) | — | `embeddings-and-reranking` |
| **New domain corpus / new language / 128K+ context** | **Continual Pre-Training (`CPT`)** + 10% replay buffer | `1e-5 – 5e-5` | `continual-pretraining-and-domain-adaptation` |
| **Teach format, tool calls, style, or domain task (1K–100K demos)** | **`LoRA` / `DoRA` / `rsLoRA`** (or `QLoRA` if VRAM-bound; **Full SFT** / `LISA` when $> 100\text{K}$ dense samples) | LoRA: `1e-4 – 3e-4`<br>Full: `5e-6 – 2e-5` | `low-rank-and-quantized-peft`, `full-and-freeze-supervised-finetuning` |
| **Ultra-tiny param budget ($< 0.02\%$) or Diffusion identity** | **`LoReFT`** / **`IA³`** (LLMs) or **`OFT` / `BOFT`** (Diffusion) | `5e-4 – 5e-3` | `prompt-representation-and-subspace-peft` |
| **Paired `(chosen, rejected)` or binary `👍/👎` UX logs** | **`DPO` + NLL anchor**, **`SimPO`** (no ref VRAM), **`ORPO`**, or **`KTO`** (unpaired) | `2e-7 – 1e-6` | `preference-and-offline-alignment-tuning` |
| **Verifiable math, code, SQL, or agent execution rewards** | **Online RLVR (`GRPO` / `Dr.GRPO` / `DAPO` / `RLOO`)** | `5e-7 – 2e-6` | `reinforcement-and-verifiable-reward-finetuning` |
| **Compress 70B/R1 teacher into fast 1B–8B student** | **CoT Rejection SFT + On-Policy `GKD` / Reverse-KL Logit KD** | `1e-5 – 5e-5` | `distillation-and-teacher-student-finetuning` |
| **VLM, Diffusion (`Flux`/`SD3`), Whisper, or Embeddings** | **Modality-staged PEFT / DreamBooth Min-SNR / Matryoshka InfoNCE** | `1e-5 – 1e-4` | `multimodal-diffusion-and-embedding-finetuning` |
| **Combine Math + Code + Chat specialists at $0$ GPU training cost** | **`DARE-TIES`** / **`SLERP`** weight merging or **`S-LoRA`** multi-adapter serving | — | `model-merging-and-multi-adapter-serving` |

## 2. Exact Training VRAM Budget Formulas (Per Billion Parameters $P$ in Billions)
- **Full Fine-Tuning (BF16 mixed precision + FP32 AdamW)**:
  - Weights ($2P$ GB) + Grads ($2P$ GB) + FP32 Master & Adam $m, v$ ($12P$ GB) = **$\approx 16P\text{–}18P$ GB** *before* activations (e.g., 7B Full-FT $\approx 120+$ GB across ZeRO-3 / FSDP shards; 8-bit paged AdamW + grad checkpointing cuts this to $\approx 8P\text{–}10P$ GB).
- **BF16 `LoRA` ($r = 16\text{–}32$, $< 1\%$ trainable)**:
  - Frozen BF16 base ($2P$ GB) + tiny adapter AdamW ($\approx 0.15P$ GB) + Checkpointed Activations = **$\approx 2.3P\text{–}3.0P$ GB** (7B fits on 24 GB GPU / Mac).
- **4-bit `QLoRA` (NF4 + double quant + grad checkpointing + Unsloth/Liger fused Cross-Entropy)**:
  - Frozen NF4 base ($0.55P$ GB) + adapters + activations = **$\approx 0.8P\text{–}1.2P$ GB** (7B fits in 8–10 GB; 70B fits in 48 GB!).
  - *Tip*: The final LM-head logit tensor `[B, S, Vocab=152000]` in FP32 consumes **2.4 GB alone** at `B*S = 4096`! Always use **Fused Linear Cross-Entropy** (`liger_kernel` / `chunked_cross_entropy`) so full vocab logits are never materialized!

## 3. Four Non-Negotiable Fine-Tuning Invariants
1. **Tokenizer & Chat-Template Byte Parity**: Verify special tokens (`<|im_start|>`, `<|eot_id|>`, `<think>`), BOS/EOS placement (`add_special_tokens=False` when chat template already inserts BOS — **double-BOS silently ruins perplexity!**), and `pad_token_id != eos_token_id` (or mask only excess padding so real EOS token still receives loss!).
2. **Strict Decontamination & Group Split**: Deduplicate by conversation/document ID and MinHash against all target eval benchmarks *before* splitting train/val.
3. **Always Run a General Capability Regression Canary**: Measure both target task score **and** a held-out general instruction/coding/safety canary so catastrophic forgetting or verbosity hacking is caught immediately.
4. **Save Reproducible Metadata**: Record base model revision SHA, exact chat template Jinja string, `LoRA` config, seed, and quantizer alongside checkpoints.
