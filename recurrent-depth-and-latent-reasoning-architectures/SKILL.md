---
name: recurrent-depth-and-latent-reasoning-architectures
description: Build and train parameter-efficient Recurrent-Depth / Looped Transformers (Huginn Prelude-Core-Coda with input injection & truncated BPTT) and Continuous Latent Chain-of-Thought architectures (Coconut latent reasoning & Adaptive Compute Halting).
triggers: [recurrent depth, looped transformer, huginn, prelude core coda, universal transformer, coconut, chain of continuous thought, latent reasoning, adaptive computation time, pondering, weight tying depth]
aliases: [looped-transformer, recurrent-depth-llm, coconut-latent-reasoning, continuous-cot, universal-transformer]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[looped-depth|coconut-latent|act-ponder]"
---

# Recurrent-Depth (Looped) & Continuous Latent-Reasoning (`Coconut`) Training Playbook

Use this skill when designing models that **scale sequential reasoning depth at test time in continuous latent space** without emitting verbose discrete CoT tokens or inflating unique parameter counts (`Huginn` Recurrent-Depth, `Coconut`, Looped algorithmic Transformers).

## 1. Recurrent-Depth Transformers (`Huginn` Prelude $\to$ $R\times$ Shared Core $\to$ Coda)
Instead of fixing computation depth to $L$ distinct layer weights, decouple **knowledge storage (unique parameters)** from **iterative reasoning steps (recurrent loop count $R$ at runtime)**:
1. **Three-Stage Architecture + Mandatory Input-Anchor Skip**:
   - **Prelude ($L_p \approx 2\text{–}4$ unshared blocks)**: Maps discrete tokens into initial static context embedding $e = \operatorname{Prelude}(x) \in \mathbb{R}^{S \times d}$.
   - **Recurrent Core ($L_c \approx 4$ shared blocks, unrolled $R$ times)**: Initialize latent state $s_0 \sim \mathcal{N}(0, \sigma^2)$ (or $s_0 = e$), and at each iteration $r = 1..R$:
     $$s_r = \operatorname{Core}\!\Big(\operatorname{RMSNorm}\big(\operatorname{Adapter}([s_{r-1};\; e])\big)\Big)$$
     - **CRITICAL Invariant (Input Injection of $e$ at EVERY Step $r$!)**: Without concatenating/adding the static Prelude anchor $e$ back into every recurrent iteration $r$, repeated weight-shared transformations lose the input prompt ("pathological state forgetting") or collapse to a trivial constant fixed point! Use Peri-`RMSNorm` inside `Core` so state norm $\|s_r\|_2$ stays strictly $O(1)$ even when $R$ is scaled from $8$ to $128$ at test time!
   - **Coda ($L_o \approx 2\text{–}4$ unshared blocks + `LM-Head`)**: Decodes final latent $s_R$ into token logits.
2. **Randomized-Unroll + Truncated Depth-BPTT Training Recipe**:
   - If trained at fixed $R = 16$, the model memorizes an exact 16-step pipeline and **breaks at $R = 32$**! Sample loop depth randomly every step from a heavy-tailed distribution: $\tau \sim \mathcal{N}(\log \bar{R} - \frac{1}{2}\sigma^2, \sigma^2)$, $R \sim \operatorname{Poisson}(e^\tau) + 1$ ($\bar{R} = 16\text{–}32$).
   - **Bounding VRAM via Truncated Backprop Through Depth**: Run warmup steps $r = 1..(R - K_{\text{grad}})$ inside `with torch.no_grad():`, detach $s_{R - K_{\text{grad}}}$, and run autograd-tracked iterations only for the final $K_{\text{grad}} = 8$ recurrent loops! Caps activation memory to $L_p + K_{\text{grad}} L_c + L_o$ regardless of how deep $R$ goes!

## 2. Continuous Latent Chain-of-Thought (`Coconut`) Curriculum Training
Standard discrete CoT projects a $4096$-dim hidden vector down to **1 single argmax token ID** at every thinking step — collapsing multi-path search superpositions (like BFS over graph/planning branches) into premature greedy commitment!
- **Mechanism**: Inside `<bot> ... <eot>` latent-thought spans, skip `lm_head` sampling and feed the **last-layer continuous hidden state $h_t \in \mathbb{R}^d$** (optionally normalized / projected through a lightweight transition adapter) directly as the next step's input embedding $E_{t+1} = h_t$!
- **Mandatory Staged Replacement Curriculum (Training Latent Thoughts From Scratch Fails!)**:
  - **Stage 0**: Train standard discrete step-by-step CoT (`step_1 \n step_2 \n ... \n answer`).
  - **Stage $k = 1..K$**: Replace the first $k$ discrete reasoning steps with $k \times c$ (`c = 1–2`) continuous latent thought steps `<bot> [latent x c*k] <eot>`, computing CE loss **only on the remaining discrete steps `(k+1)..K` and final answer**!
  - **KV-Cache Recompute Rule Across Stages**: Within stage $k$, generating latent thought $j+1$ depends differentiably on latent thought $j$'s forward pass — run the $c \cdot k$ latent steps sequentially (with gradients flowing across the $c \cdot k$ steps) and then evaluate all remaining discrete target tokens in 1 parallel teacher-forced pass!

## 3. Adaptive Halting (`KL-Stability` Exit at Inference)
- Avoid brittle ACT PonderNet halting penalties during pretraining if possible: a randomized-depth `Huginn` model naturally converges toward a fixed point in latent space — at inference, halt per-token dynamically as soon as $\operatorname{KL}\!\big(p_{\text{Coda}}(s_r) \;\|\; p_{\text{Coda}}(s_{r-1})\big) < \epsilon_{\text{halt}}$ (easy tokens exit at $R=4$; hard math/code tokens loop to $R=64$!).

## 4. Verification
- **Monotonic Test-Time Depth Scaling Check**: Evaluate validation loss and GSM8K/ARC accuracy across $R \in \{1, 2, 4, 8, 16, 32, 64\}$ on the *same* checkpoint — loss **must decrease monotonically (and never diverge at $R = 2 \bar{R}$)**!

## Related skills
- `test-time-scaling-and-decoding-quality` — comparing latent recurrent depth against discrete `PRM` tree search.
- `modern-dense-transformer-architecture-training` — Peri-`RMSNorm` stabilization for weight-tied blocks.
