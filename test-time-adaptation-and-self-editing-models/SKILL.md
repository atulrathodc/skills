---
name: test-time-adaptation-and-self-editing-models
description: Adapt deployed models live on unlabeled out-of-distribution test streams without source data via Test-Time Entropy Minimization (TENT), Sharpness-Aware & Anti-Collapse TTA (SAR, EATA, CoTTA), Single-Sample Marginal Entropy (MEMO), and Self-Editing Language Models (SEAL).
triggers: [test-time adaptation, tta, tent, entropy minimization, eata, sar tta, cotta, memo adaptation, source-free domain adaptation, seal self-editing, self-adapting llm, distribution shift]
aliases: [test-time-adaptation, tent-eata-cotta, memo-tta, seal-self-editing, online-domain-adaptation]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[sar-eata|cotta|memo-single|seal-llm]"
---

# Test-Time Adaptation (`TTA`) & Self-Editing Models (`SEAL`) Playbook

Use this skill when a deployed model encounters **unexpected real-world distribution shifts at inference time** (corrupted camera weather/fog, new microphone/hospital scanner, new domain jargon or document rules) and must **self-adapt online on unlabeled test inputs** without access to original training data.

## 1. Online Stream Test-Time Adaptation (`TENT` $\to$ `SAR` / `EATA` / `CoTTA`)
1. **Why Vanilla `TENT` Collapses in Production**:
   - `TENT` updates only Normalization affine parameters ($\gamma, \beta$, $< 0.1\%$ of weights) by minimizing batch prediction entropy $H(\hat{y}) = -\sum_c p_c \log p_c$.
   - **Three Fatal Production Traps**: (a) at `batch_size = 1` or temporally correlated video streams (e.g. 500 consecutive road/sky frames), `BatchNorm` batch statistics collapse completely!; (b) noisy out-of-distribution outlier inputs produce huge erratic entropy gradients; (c) over 10,000+ unlabeled test steps, weights drift monotonically into predicting a **single trivial constant class**!
2. **Production-Safe `SAR` / `EATA` / `CoTTA` Recipe (All Four Guardrails Required)**:
   - **Norm Architecture Requirement**: Use `GroupNorm` / `LayerNorm` / `RMSNorm` (or running-EMA mixed `BN` stats $\mu = 0.9 \mu_{\text{source}} + 0.1 \mu_{\text{test}}$) — **never pure `batch_size=1` `BatchNorm`**!
   - **Reliable Sample Filtering (`EATA` / `SAR`)**: Compute loss **only** on test samples with reliable intermediate entropy $H(x) < E_0 \approx 0.4 \ln(C)$ (skip uninformative $H \approx 0$ samples *and* high-entropy OOD garbage spikes!) + deduplicate redundant consecutive stream predictions via cosine feature filter.
   - **Sharpness-Aware Minimization (`SAM` in `SAR`)**: Optimize toward **flat** low-entropy minima so single corrupted frames cannot destabilize affine gains.
   - **Stochastic Source Restoration (`CoTTA` Anti-Drift Anchor)**: At every test step, stochastically restore a tiny random fraction ($p = 0.01$) of trainable weights back to their **frozen pretrained source values $\theta_0$** ($W \leftarrow M \odot \theta_0 + (1 - M) \odot W$), mathematically bounding worst-case long-stream drift!

## 2. Episodic Single-Instance Adaptation (`MEMO` — Zero Cross-Sample Contamination!)
When requests arrive independently from untrusted multi-tenant users (where adapting weights across requests could leak User A's data or poison User B!):
- **`MEMO` (Marginal Entropy Minimization over One Test Point)**:
  1. Snapshot initial weights $\theta_0$ (or fast functional `torch.func.functional_call` adapter state).
  2. Generate $K = 16\text{–}32$ data augmentations $\{\tilde{x}_1, \dots, \tilde{x}_K\}$ of the **single test input $x$**, compute the **marginal average probability distribution** $\bar{p}_\theta(y \mid x) = \frac{1}{K}\sum_{k=1}^K p_\theta(y \mid \tilde{x}_k)$, take $1\text{–}2$ gradient steps minimizing $H(\bar{p}_\theta)$ (simultaneously encourages **confident** predictions *and* **consistent** predictions across all $K$ views!), infer $p_{\theta_1}(y \mid x)$, and **immediately reset $\theta \leftarrow \theta_0$**!

## 3. Self-Editing Language Models (`SEAL` — Self-Directed Ephemeral Weight Edits)
When an LLM reads a dense new specification, API manual, or rulebook that must be internalized into fast weights:
- **Outer-Loop RL-Trained Self-Edit Policy**: Given new context $C$, the model itself emits a structured **Self-Edit Specification** (synthesizing logical implications, multi-hop counterfactual QA pairs, edge cases, **plus** target LoRA learning rate, epoch count, and loss mask), executes a rapid few-second ephemeral LoRA gradient update $\theta \to \theta'(C)$, and is trained end-to-end via outer-loop RLVR (`ReST-EM` / `GRPO`) rewarding **only Self-Edits whose post-update weights $\theta'(C)$ improve downstream task accuracy without degrading general canary prompts**!

## 4. Verification
- Stress-test online `TTA` on **10× longer streams than standard benchmarks**, **class-ordered non-IID bursts** (all Class 0 $\to$ all Class 1), **batch size `1`**, and **mixed $20\%$ random Gaussian/OOD outlier injection** — asserting accuracy beats frozen $\theta_0$ with zero single-class collapse!

## Related skills
- `ssm-mamba-xlstm-and-ttt-architecture-training` — architectures with native built-in Test-Time Training (`TTT` / `Titans`) inner-loop layers.
- `continual-lifelong-and-online-self-learning` — multi-task persistent lifelong consolidation.
