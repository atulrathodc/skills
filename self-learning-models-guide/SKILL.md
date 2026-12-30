---
name: self-learning-models-guide
description: Design, ground, and safeguard self-learning AI models across Self-Supervised, Pseudo-Labeling, STaR/SPIN Self-Bootstrapping, Zero-Data Self-Play (Absolute Zero/AlphaZero), Dreamer/MuZero Imagination, Curiosity/Open-Ended Evolution, Continual/Lifelong Learning, Test-Time Adaptation, Active BALD, and Self-Evolving Skill Agents.
triggers: [self-learning, self learning model, autonomous learning, self-improving model, model collapse, model autophagy, confirmation bias, self-training loop, bootstrap learning]
aliases: [self-learning-guide, autonomous-learning-models, anti-model-collapse, self-improving-ai]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[feedback-signal, data-regime, or deployment-mode]"
---

# Self-Learning Models Master Taxonomy & Anti-Collapse Guide

A **self-learning model** improves its own representations, policy, weights, or procedural skill library without requiring human-annotated labels for every training example. Because ungrounded recursive self-training degenerates rapidly (**Model Autophagy Disorder / `MAD`**), every self-learning loop **must** choose the right grounding mechanism.

## 1. Self-Learning Paradigm Selection Matrix
| Available Signal / Environment | Best Self-Learning Paradigm | Grounding Signal | Playbook |
| :--- | :--- | :--- | :--- |
| **Massive raw unlabeled text / images / audio / video** | **Self-Supervised Contrastive, Masked, or `JEPA` Learning** | Cross-view / masked-context mutual information | `self-supervised-contrastive-and-masked-learning`, `self-supervised-world-models-and-jepa-training` |
| **Small labeled seed ($1\%$) + huge unlabeled pool ($99\%$)** | **Semi-Supervised Pseudo-Labeling (`FixMatch`, `FreeMatch`, `Noisy Student`)** | Strong-vs-weak augmentation invariance + class-distribution alignment | `semi-supervised-and-pseudo-label-self-training` |
| **Prompts + deterministic answer check (or SFT pairs)** | **Reasoning Bootstrap (`STaR`, `ReST-EM`, `Quiet-STaR`, `SPIN`, `Self-Rewarding`)** | Outcome verifier / real-vs-synthetic `SPIN` discriminator / meta-judge | `self-bootstrapping-reasoning-and-self-rewarding` |
| **Zero human prompts + code/proof/game simulator** | **Competitive & Proposer–Solver Self-Play (`AlphaZero`, `Absolute Zero` `AZR`, `PSRO`)** | Sandbox executor / game rules + historical opponent league | `self-play-and-zero-data-curriculum-learning` |
| **High-cost physical / simulated RL control** | **World-Model Latent Imagination (`DreamerV3`, `MuZero`, `TD-MPC2`)** | Grounded multi-step latent dynamics + value equivalence | `world-model-imagination-and-dyna-self-learning` |
| **Sparse / zero extrinsic reward environment** | **Intrinsic Curiosity & Open-Ended Quality-Diversity (`RND`, `DIAYN`, `MAP-Elites`, `OMNI-EPIC`)** | Epistemic prediction error (`RND`) + behavioral niche archive | `intrinsic-curiosity-and-open-ended-self-learning` |
| **Non-stationary sequential task stream over time** | **Continual / Lifelong Self-Learning (`DER++`, `O-LoRA`, `Continual Backprop`)** | Dark logit replay + orthogonal subspaces + dormant-neuron recycling | `continual-lifelong-and-online-self-learning` |
| **Unlabeled shifted test stream at inference** | **Test-Time Adaptation & Self-Editing (`SAR`/`CoTTA`/`MEMO`, `SEAL`)** | Sharpness-filtered marginal entropy + stochastic source restoration | `test-time-adaptation-and-self-editing-models` |
| **Tiny oracle/lab budget to query high-value experiments** | **Epistemic Active Learning (`BALD`, `BatchBALD`, `BADGE`)** | Posterior ensemble disagreement minus aleatoric entropy | `active-learning-and-epistemic-query-models` |
| **Autonomous coding / research / tool-using agent** | **Self-Evolving Procedural Memory & Skill Synthesis (`Voyager`, `AlphaEvolve`)** | Sandboxed execution pass/fail + held-out fitness suite | `self-evolving-agentic-memory-and-skill-synthesis` |

## 2. The Physics of Recursive Model Collapse (And the 3 Mandatory Laws to Break It)
Training generation $t+1$ naively on raw unfiltered outputs of generation $t$ ($\theta_{t+1} \leftarrow \text{fit}(x \sim p_{\theta_t})$) provably **truncates distribution tails** at every generation, collapsing variance $\sigma^2 \to 0$ and amplifying subtle hallucinations into 99%-confident delusions ("confirmation bias"). Never ship a self-learning loop without **at least one** of these three anchors:
1. **Asymmetric Verification Anchor ($P \ne NP$ Verification-Generation Gap)**: Generating a proof, algorithm, or trajectory is hard, while *verifying* it in Lean 4, Python unit tests, or a physics engine is deterministic ($0\%$ false-positive drift!).
2. **Reset-to-Base + Fresh Real-Data Anchor**: At outer self-training iteration $k$, **re-initialize weights from the clean base checkpoint $\theta_0$** (training on the accumulated verified pool $D_0 \cup \hat{D}_1 \dots \cup \hat{D}_k$) rather than chaining drift-upon-drift $\theta_0 \to \theta_1 \to \dots \to \theta_{20}$, and retain $\ge 10\text{–}25\%$ real anchor data!
3. **Diversity & Entropy Floor**: Track generation diversity (`pass@k / pass@1`, distinct-$n$-grams, embedding `RankMe`, behavioral archive coverage) at every iteration — halt or inject exploration temperature whenever diversity contracts while self-scored reward rises!
