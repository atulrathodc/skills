---
name: distillation-and-teacher-student-finetuning
description: Compress large teacher or reasoning models into fast student models via Verified CoT Rejection Distillation, White-Box Logit KD (Forward vs Reverse/Skewed KL), On-Policy Generalized KD (GKD), Hidden-State Alignment, and Structured Pruning Healing.
triggers: [knowledge distillation, teacher student, logit distillation, reverse kl, minillm, on-policy distillation, gkd, generalized knowledge distillation, cot distillation, pruning distillation, minitron]
aliases: [knowledge-distillation, on-policy-distillation, gkd, logit-distillation, pruning-distillation]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[cot-sft|logit-kd|gkd|pruning-heal]"
---

# Knowledge, On-Policy (`GKD`) & Reasoning CoT Distillation Playbook

Use this skill when transferring reasoning, domain mastery, or general fluency from a frontier teacher (e.g., 70B–671B or RLVR-trained R1 model) into a low-latency student (0.5B–14B), or healing a depth/width-pruned checkpoint.

## 1. Black-Box Reasoning & Verified CoT Distillation (R1-Distill Paradigm)
When only text outputs from a teacher API or heterogeneous-tokenizer teacher are available:
1. **Rejection Sampling + Deterministic Verification Gate**:
   - Sample $N$ reasoning traces (`<think>...\n</think>\n<answer>`) from the teacher across diverse difficulty tiers, **and discard every trace that fails the ground-truth verifier / unit test / schema validator or contains mixed-language / repetitive loops**! Distilling unverified teacher hallucinations bakes confident errors directly into the student.
2. **Capacity-Matched Trace Formatting**:
   - Ultra-tiny students ($\le 1.5\text{B}$) can underperform on 16K-token meandering self-corrections; mix concise verified reasoning paths with self-correction traces, keep `<think>` and `</think>` special/structural delimiters 100% consistent, and follow SFT with a short lightweight student RLVR/DPO polish stage.

## 2. White-Box Logit Distillation (Same Tokenizer Required!)
When teacher $p_T$ and student $p_S$ share the **exact same vocabulary ID mapping**:
1. **Temperature $T^2$ Gradient Scaling Rule**:
   $$\mathcal{L} = (1 - \alpha)\, \mathcal{L}_{\text{CE}}(y, z_S) + \alpha \, T^2 \, D_{\text{KL}}\!\left(\operatorname{softmax}\!\left(\frac{z_T}{T}\right) \;\Big\|\; \operatorname{softmax}\!\left(\frac{z_S}{T}\right)\right)$$
   - Softening logits by temperature $T \in [1.5, 4.0]$ scales logit gradients by $1 / T^2$ — **always multiply the KL term by $T^2$** so gradient magnitude matches $\mathcal{L}_{\text{CE}}$ across temperatures!
2. **Forward KL vs Reverse KL / `JSD` (Why Forward KL Hallucinates in Generative LLMs)**:
   - **Forward KL** $\operatorname{KL}(p_T \| p_S)$ is **zero-avoiding / mode-covering**: wherever the 70B teacher puts non-zero mass across multiple valid phrasings, a 1B student lacking capacity spreads probability mass across *between-mode invalid valleys*, increasing open-ended generation hallucinations!
   - **Reverse KL** $\operatorname{KL}(p_S \| p_T)$ / **Generalized `JSD` ($\beta \in [0.5, 0.9]$)** is **mode-seeking**: forces the student to lock onto high-confidence modes of the teacher with sharp, coherent outputs.
3. **Offline Top-$K$ Teacher Logit Caching (`K = 64–128` + Remainder Bucket)**:
   - Co-loading a 70B teacher + 8B student in training VRAM wastes GPUs. Precompute the teacher's **top-$128$ token indices + FP16 log-probs** (captures $> 99.9\%$ of probability mass, placing remaining $1 - \sum_{k=1}^{128} p_k$ into one tail bucket) to disk once, then train the student offline at full speed!

## 3. On-Policy Generalized Knowledge Distillation (`GKD`) — Fixing Exposure Bias
- Offline teacher-forced SFT/KD evaluates the student **only on prefixes written by the teacher**; at inference, once the student makes one minor wording divergence, it enters out-of-distribution states and compounds errors ("exposure bias").
- **`GKD` Recipe** (`TRL GKDTrainer`): On fraction $\lambda \in [0.5, 1.0]$ of steps, **generate rollouts on-policy from the student** $y \sim p_S(\cdot | x)$ (via fast vLLM generation), then run **one parallel teacher forward pass** on $(x, y)$ and minimize token-level Reverse-KL / JSD between $p_S(\cdot | x, y_{<t})$ and $p_T(\cdot | x, y_{<t})$ — zero verifier or ground-truth answer required!

## 4. Structured Pruning + Distillation Healing (`Minitron` Recipe)
- Score layer importance (`1 - cosine_sim(block_in, block_out)`), FFN neuron L2 activations, and attention head importance on a 1,024-sample calibration set; drop least-important blocks/channels in one shot, then run **pure white-box Forward/JSD Logit KD** ($\alpha = 1.0$, no hard CE label loss!) for 1B–3B tokens to recover $> 95\%$ of base accuracy at fraction of pretraining cost.

## 5. Verification
- Assert `teacher.config.vocab_size == student.config.vocab_size` and verify 20 token strings map to identical IDs before running any logit KD!
- Compare student vs same-size SFT-only baseline on held-out generation evals at both `temperature=0.0` and `temperature=0.7`.

## Related skills
- `model-distillation`, `reasoning-distillation`, `mlx-distillation` — quick distillation references.
- `reinforcement-and-verifiable-reward-finetuning` — polishing distilled reasoning students with RLVR.
