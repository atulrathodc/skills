---
name: intrinsic-curiosity-and-open-ended-self-learning
description: Build reward-free exploration, unsupervised skill-discovery, and open-ended co-evolving systems using Random Network Distillation (RND), Go-Explore archives, Mutual-Information Skill Learning (DIAYN/METRA), Quality-Diversity (MAP-Elites/CMA-ME), and Environment-Agent Co-Evolution (POET/PLR/OMNI-EPIC).
triggers: [intrinsic motivation, curiosity driven learning, random network distillation, rnd, noisy tv problem, go-explore, diayn, unsupervised skill discovery, quality diversity, map-elites, open-ended learning, poet, omni-epic, prioritized level replay]
aliases: [intrinsic-curiosity, random-network-distillation, quality-diversity, map-elites, open-ended-learning, diayn-skill-discovery]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[rnd-curiosity|diayn-skills|map-elites|omni-epic]"
---

# Intrinsic Curiosity, Skill Discovery & Open-Ended Evolution Playbook

Use this skill when extrinsic rewards are extremely sparse, deceptive, or completely absent — driving a model to **explore autonomously, discover diverse reusable behaviors, or invent an open-ended universe of stepping-stone environments**.

## 1. Epistemic Curiosity Without the "Noisy-TV" Trap (`RND` & `Go-Explore`)
1. **Why Forward-Prediction Curiosity (`ICM`) Fails on Stochastic Noise**:
   - Rewarding raw next-state prediction error $\|\hat{s}_{t+1}(s_t, a_t) - s_{t+1}\|^2$ causes the agent to stare forever at any stochastic noise source ("Noisy TV": fluttering leaves, random RNG banners, unpredicted NPC jitter) because irreducible aleatoric entropy stays high forever!
2. **`RND` (Random Network Distillation — Pure Epistemic Novelty)**:
   - Freeze a randomly initialized neural network $f_{\text{target}}(s_{t+1})$ (deterministic function of $s_{t+1}$!) and train predictor $\hat{f}_\theta(s_{t+1})$ on visited states: $r_t^{\text{int}} = \|\hat{f}_\theta(s_{t+1}) - f_{\text{target}}(s_{t+1})\|_2^2$.
   - Even if a Noisy TV emits random screens, repeated visits shrink deterministic regression error $\|\hat{f}_\theta - f_{\text{target}}\|^2 \to 0$, cleanly separating **epistemic novelty** from environment randomness!
   - **Mandatory `RND` Normalizations**: Whiten observations $((s - \mu_s)/\sigma_s$ clipped to $[-5, 5]$) before feeding into $f_{\text{target}}$, normalize intrinsic rewards by a running EMA of **return std** (never subtract mean — intrinsic rewards must stay non-negative, and use **non-episodic** discount $\gamma_{\text{int}} = 0.99$ without `done` terminal mask so the agent doesn't commit suicide to avoid boring familiar states!), and use **two separate Value Critic heads** ($V_{\text{ext}} + V_{\text{int}}$)!
3. **Curing Detachment & Derailment (`NGU` / `Go-Explore` Archive)**:
   - Once `RND` consumes novelty along a corridor leading to a deep frontier room, the agent forgets how to return ("detachment"). Maintain an **Archive of Diverse Frontier States** (hashed / quantized latent cells), **first return deterministically** (reset simulator or run goal-conditioned policy without exploration noise!), **then explore** outward from the frontier!

## 2. Unsupervised Skill Discovery (`DIAYN` & `METRA` — Zero Task Reward!)
Pretrain an agent to master dozens of distinct controllable behaviors $z \sim p(z)$ before any task is specified:
- **`DIAYN` ("Diversity Is All You Need")**: Maximize mutual information $I(S; Z) + H(A \mid S, Z)$ by rewarding the policy $\pi(a \mid s, z)$ with $r_z(s) = \log q_\phi(z \mid s) - \log p(z)$, where discriminator $q_\phi$ tries to infer which latent skill ID $z$ produced state $s$ — forcing different skills $z_1, z_2$ to visit **strictly disjoint, distinguishable state regions**!
- **`METRA` (Wasserstein Distance-Maximizing Skills)**: Replaces `DIAYN` local categorical jitter with a 1-Lipschitz representation $\phi(s)$ (`spectral_norm` or dual Lagrange multiplier $\|\phi(s') - \phi(s)\|_2 \le 1$) maximizing $(\phi(s') - \phi(s))^T z$, learning long-range directional locomotion/manipulation primitives across continuous latent directions $z$!

## 3. Open-Ended Quality-Diversity (`MAP-Elites`) & Environment Co-Evolution (`PLR` / `OMNI-EPIC`)
Scalar single-objective optimization gets trapped in deceptive local optima; **Open-Endedness** preserves stepping stones across behavioral space:
- **`MAP-Elites` / `CMA-ME` Quality-Diversity Archive**: Define 2–4 orthogonal **Behavioral Descriptors** $b(x) \in \mathbb{R}^k$ (e.g., code latency vs memory footprint; gait duty-factor vs torso height; prompt complexity vs domain category), discretize into a Voronoi/grid archive (`CVT-MAP-Elites` for $k > 3$), and keep the highest-fitness elite *within each behavioral cell* — illuminating the entire Pareto/behavior space simultaneously!
- **Prioritized Level Replay (`PLR` / `ACCEL`) & `OMNI-EPIC`**: Score procedural or LLM-generated environments by **Positive Value Loss / Regret** ($\max(0, \text{GAE}_t)$ = how much the agent can still learn on this level!), evolving new levels via mutations of high-regret archive levels while rejecting impossible or already-mastered tasks.

## 4. Verification
- Measure **State-Space / Archive Coverage (`QD-Score` = sum of fitness across all populated archive cells)** and downstream zero-shot adaptation speed, verifying zero Noisy-TV fixation when a synthetic white-noise distractor channel is injected into observations.

## Related skills
- `self-play-and-zero-data-curriculum-learning` — `Absolute Zero` Proposer–Solver learnability curriculum for LLMs.
- `self-evolving-agentic-memory-and-skill-synthesis` — `MAP-Elites` stepping-stone archives inside evolutionary code discovery (`AlphaEvolve`).
