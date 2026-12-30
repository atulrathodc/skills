---
name: world-model-imagination-and-dyna-self-learning
description: Build sample-efficient Model-Based RL agents that self-learn dynamics models and train or plan inside imagined latent rollouts (DreamerV3 RSSM with symlog/unimix, MuZero/EfficientZero value-equivalent MCTS, TD-MPC2 implicit control latents, and MBPO short branched rollouts).
triggers: [dreamerv3, dreamer, rssm, muzero, efficientzero, value equivalence, td-mpc2, mppi planning, mbpo, dyna rl, model-based rl, latent imagination, symlog]
aliases: [dreamerv3, muzero-planning, td-mpc2, latent-imagination-rl, dyna-world-model]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[dreamerv3|muzero|td-mpc2|mbpo]"
---

# World-Model Latent Imagination (`DreamerV3`, `MuZero`, `TD-MPC2`) Playbook

Use this skill when environment interactions are expensive, slow, or continuous (robotics, game control, autonomous systems, resource scheduling) — self-learning a compact **latent world model** from replay experience and optimizing policies **inside parallel imagined latent rollouts** ($10\text{–}100\times$ higher sample efficiency than model-free PPO/SAC).

## 1. `DreamerV3` (Recurrent State-Space Model `RSSM` + Imagined Actor-Critic)
Learns across diverse domains with **fixed hyperparameters** thanks to four scale-invariant architectural mechanisms:
1. **Discrete Categorical `RSSM` Latent State ($32$ Categoricals $\times$ $32$ Classes + Deterministic `GRU` $h_t$)**:
   - Continuous Gaussian latents blur multimodal future outcomes and suffer KL explosion; $32 \times 32$ discrete one-hot categoricals (straight-through gradients + **`1%` Uniform `Unimix`**: $0.99 \cdot \operatorname{softmax}(z) + 0.01 / 32$) prevent zero-probability KL `log(0)` spikes permanently!
2. **Asymmetric `KL-Balancing` + `Free Bits` (`free_nats = 1.0`)**:
   $$\mathcal{L}_{\text{KL}} = 0.5 \, \max\!\Big(1,\; \operatorname{KL}\big(\operatorname{sg}(q_\phi(z_t|h_t, x_t)) \;\|\; p_\theta(z_t|h_t)\big)\Big) + 0.1 \, \max\!\Big(1,\; \operatorname{KL}\big(q_\phi(z_t|h_t, x_t) \;\|\; \operatorname{sg}(p_\theta(z_t|h_t))\big)\Big)$$
   - Putting $5\times$ higher weight on training the **dynamics prior $p_\theta$ toward the stop-grad posterior** (instead of collapsing the encoder posterior toward an untrained prior!) + clamping KL below `1.0 nat` prevents posterior collapse on simple static backgrounds!
3. **`Symlog` & Two-Hot `Symexp` Scale Invariance**:
   - Compress arbitrary inputs and reward/value magnitudes spanning $10^{-3}..10^{6}$ via $\operatorname{symlog}(x) = \operatorname{sign}(x)\ln(|x| + 1)$, and predict rewards & critic values via **Cross-Entropy over exponentially spaced `symexp` two-hot bins** (`[-20..+20]` in symlog space) — eliminates gradient explosion on spiky rewards without reward clipping!
4. **Parallel 15-Step Imagined Rollouts**: Start from thousands of real replay posterior states $(h_t, z_t)$ in parallel on GPU, unroll $H = 15$ steps purely through prior $p_\theta(\hat{z}_{t+k} \mid \hat{h}_{t+k})$ using Actor $\pi_\psi$, and backpropagate $\lambda$-return gradients directly through differentiable dynamics (or percentile-normalized REINFORCE for discrete actions)!

## 2. Value-Equivalent Latent Planning (`MuZero` / `EfficientZero` & `TD-MPC2`)
When observations contain heavy task-irrelevant visual clutter, reconstructing every pixel (`Dreamer` decoder) wastes model capacity:
- **`MuZero` / `EfficientZero`**: Dynamics $g(s_k, a_k) \to (r_k, s_{k+1})$ and Prediction $f(s_k) \to (\mathbf{p}_k, v_k)$ have **zero pixel decoder**, trained solely to predict $K=5$-step future rewards, MCTS visit policies, and bootstrapped values + **`EfficientZero` SimSiam Temporal Consistency Loss** aligning predicted latent $s_{k+1}$ with encoded real observation $h(o_{t+k+1})$ (`stop_grad`)!
- **`TD-MPC2` (Continuous Control Champion)**: Combines a decoder-free implicit latent dynamics MLP (`SimNorm` simplex-group normalization preventing latent norm explosion!) with **online Model Predictive Path Integral (`MPPI`) planning** at decision time, seeded with a learned policy prior $\pi_\psi$ for warm-started terminal value $Q(z_H, a_H)$!

## 3. Bounding Compounding Model Error (`MBPO` Short-Horizon Rule)
- Learned dynamics error compounds exponentially with rollout horizon $H$ ($\epsilon_{\text{total}} \sim O(H^2 \epsilon_{\text{step}})$) — policies trained on 100-step ungrounded model dreams quickly **exploit hallucinatory dynamics bugs** ("model exploitation"!).
- **Strict Rule**: Keep imagined training rollouts **short ($H = 1\text{–}15$ steps) branched from real replay buffer states** (never purely from $t=0$ over 500 steps!), or use ensemble epistemic disagreement penalty $\tilde{r}(s, a) = \hat{r}(s, a) - \lambda \operatorname{std}_{m}(\hat{s}'_m)$ in offline model-based RL (`MOPO`) so the policy avoids unvisited out-of-distribution dynamics holes!

## 4. Verification
- Plot **Open-Loop Multi-Step Latent/Reward Prediction Error at horizons $h \in \{1, 5, 15\}$** on held-out real trajectories alongside real-environment episode returns (if imagined critic value soars to $+\infty$ while real return drops, the Actor found an ungrounded dynamics hallucination!).

## Related skills
- `self-supervised-world-models-and-jepa-training` — pretraining high-res `V-JEPA` visual world models from unlabeled video.
