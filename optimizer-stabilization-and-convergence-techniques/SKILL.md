---
name: optimizer-stabilization-and-convergence-techniques
description: Accelerate training convergence, improve final generalization accuracy, and eliminate loss spikes using Muon (Newton-Schulz orthogonalized momentum), WSD Trapezoidal Cooldown, Checkpoint Soup / EMA Averaging, Maximal Update Parameterization (mup), QK-Norm, and Z-Loss.
triggers: [muon optimizer, newton-schulz, schedule-free, soap optimizer, wsd schedule, warmup stable decay, checkpoint averaging, model soup, ema weights, mup, maximal update parameterization, z-loss, loss spike]
aliases: [muon-optimizer, wsd-schedule, mup-scaling, checkpoint-averaging, z-loss-stabilization, schedule-free-optimizer]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[muon|wsd-cooldown|ema-soup|mup|loss-spikes]"
---

# Optimizer Conditioning, `WSD` Cooldown, `μP` & Loss-Spike Stabilization Playbook

Use this skill to reach target validation loss in **$30\text{–}45\%$ fewer tokens**, extract free $+0.5\text{–}3.0$ point final eval boosts via cooldown + weight averaging, transfer hyperparameters cleanly across model scales (`μP`), and cure BF16/FP8 training divergence.

## 1. High-Efficiency Optimizers (`Muon` + `AdamW` Hybrid & `Schedule-Free`)
1. **`Muon` (MomentUm Orthogonalized by Newton–Schulz — $1.35\text{–}1.8\times$ Token Efficiency)**:
   - Standard `AdamW` updates on 2D hidden matrices often have low effective rank (dominated by a few large singular directions). `Muon` applies 5 iterations of bfloat16 **Newton–Schulz quintic polynomial orthogonalization** to Nesterov momentum $M_t$, snapping all singular values of the update near $1$ so rare feature directions learn concurrently!
   - **MANDATORY Parameter Partition Rule (Never Apply `Muon` Everywhere!)**:
     - Apply **`Muon` ONLY to internal 2D matrix weights** (`q/k/v/o_proj`, `gate/up/down_proj`, Conv filters reshaped to 2D; match RMS update scale $\approx 0.2 \sqrt{\max(d_{\text{out}}, d_{\text{in}})}$ so standard `AdamW` LR & weight-decay values transfer cleanly; for fused `[Q;K;V]` or `[Gate;Up]` tensors, orthogonalize **each logical matrix slice separately**!).
     - Keep **standard `AdamW` (`β1=0.9, β2=0.95`)** on `embed_tokens`, `lm_head`, 1D `RMSNorm`/`LayerNorm` gains, biases, and scalar gates!
2. **Tuned `AdamW` & `Schedule-Free AdamW`**:
   - For LLMs/ViTs, set `betas=(0.9, 0.95)` (default `0.999` reacts too slowly to sudden gradient spikes!), `eps=1e-8` in FP32 optimizer states (never `1e-8` in pure FP16 where it underflows to `0`!), and **exclude all 1D norms, biases, and embeddings from `weight_decay`**.
   - Use **`Schedule-Free` (`RAdamScheduleFree` / `AdamWScheduleFree`)** when total step horizon $T$ is unknown upfront — remember to call `optimizer.eval()` before validation/saving (switches weights to the Polyak-interpolated iterate $x_t$!) and `optimizer.train()` before resuming steps!

## 2. `WSD` (Warmup–Stable–Decay) Cooldown & Free Checkpoint Averaging (`EMA` / `Soup`)
- **Why `WSD` Beats Fixed Cosine when Exploring Budgets**: Cosine commits you to an exact end step $T_{\max}$ at step 0. **`WSD`** warms up ($1\text{–}3\%$), holds LR **constant** (`Stable` phase — branchable at any checkpoint!), then runs a steep **$10\text{–}20\%$ `1 - sqrt` or linear `Decay` (Cooldown) to $0$** while upsampling highest-quality clean math/code/domain data during the cooldown window (routinely jumps validation benchmarks by **$+3\text{–}5\%$**!).
- **Free Accuracy via Weight Averaging (`EMA` / `SWA` / Cooldown Checkpoint Soup)**:
  - Average the weights of $5\text{–}10$ evenly spaced checkpoints saved along the final `Cooldown` trajectory (or maintain an offline CPU FP32 **Exponential Moving Average `EMA`**, $\beta_{\text{EMA}} \in [0.999, 0.9999]$) — suppresses stochastic SGD noise in flat minima for a **free $+0.5\text{–}1.5\%$ accuracy gain at zero inference cost**!

## 3. `μP` (Maximal Update Parameterization) & Loss-Spike Prevention
- **`μP` Zero-Shot Width Transfer**: Under standard parameterization (`SP`), optimal LR shifts downward unpredictably as width $d$ grows. Under **`μP`** (input/norm LR $= O(1)$, **hidden 2D matrix LR $\propto 1 / d_{\text{in}}$**, output `lm_head` multiplier $\propto 1 / d$, attention scale $1 / d_{\text{head}}$), tune optimal LR/init cheaply on a **50M proxy width** and transfer unchanged to **7B–70B**!
- **Curing Mid-Training Loss Spikes**:
  1. **`QK-Norm`** (per-head `RMSNorm` on $Q, K$) + **`Z-Loss`** ($\lambda_z \log^2\!\big(\sum_v e^{z_v}\big)$ with $\lambda_z = 10^{-4}$ on final LM logits and MoE router logits) keeps pre-softmax logits bounded near $0$ in BF16/FP8.
  2. **Spike-Skip / Adaptive Grad-Norm Guard**: Track moving median of global `grad_norm`; if `grad_norm > 5× moving_median` (corrupted batch / HTML/base64 garbage doc), clip aggressively (`max_norm = 1.0`) or zero/skip that micro-batch and log the exact offending sample ID!

## 4. Verification
- Log per-layer **Update-to-Weight RMS Ratio** ($\|\Delta W\|_{\text{RMS}} / \|W\|_{\text{RMS}}$, healthy range $\approx 10^{-3}\text{–}10^{-2}$ during stable training), global `grad_norm`, `max_logit`, and compare raw final checkpoint vs `EMA` / `Cooldown-Average` checkpoint on validation before shipping.

## Related skills
- `hyperparameter-optimization`, `scaling-law-planning`, `loss-anomaly-detection` — baseline sweep & Chinchilla planning notes.
- `attention-mechanisms-guide` — `QK-Norm` and `1/d_h` μP attention scaling.
