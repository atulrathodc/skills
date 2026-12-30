---
name: continual-lifelong-and-online-self-learning
description: Enable lifelong sequential task learning without Catastrophic Forgetting or Loss of Plasticity using Dark Experience Replay (DER++), Elastic Weight Consolidation (EWC), Orthogonal Subspace LoRA (O-LoRA/InfLoRA), Wake-Sleep Consolidation, and Continual Backprop (CBP) Dormant Neuron Recycling.
triggers: [continual learning, lifelong learning, online learning, dark experience replay, der++, elastic weight consolidation, ewc, orthogonal lora, o-lora, loss of plasticity, continual backprop, dormant neurons, wake sleep learning]
aliases: [continual-learning, lifelong-learning, dark-experience-replay, orthogonal-lora, plasticity-loss-cbp]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[der-replay|o-lora|plasticity-cbp|wake-sleep]"
---

# Continual, Lifelong & Plasticity-Preserving Self-Learning Playbook

Use this skill when a model must learn **continuously across an evolving stream of tasks, users, or time periods** ($T_1 \to T_2 \to \dots \to T_K$) without suffering **Catastrophic Forgetting** of old skills *or* **Loss of Plasticity** on new skills.

## 1. Solving Stability: Preventing Catastrophic Forgetting
1. **`DER++` (Dark Experience Replay — Strongest General Replay Baseline)**:
   - Maintain a bounded **Reservoir-Sampling Buffer** $\mathcal{M}$ (guarantees exact uniform sample probability $M / N_{\text{seen}}$ over unbounded streams in $O(1)$ memory without knowing stream length!).
   - Store not just $(x, y)$, **but also the model's pre-softmax logits $z_{\text{past}}$ at the time of insertion**! Add dark-knowledge trajectory matching alongside fresh stream loss:
     $$\mathcal{L} = \operatorname{CE}(f_\theta(x_t), y_t) + \alpha \|f_\theta(x_{\text{buf}}) - z_{\text{past}}\|_2^2 + \beta \operatorname{CE}(f_\theta(x_{\text{buf}}), y_{\text{buf}})$$
   - *Why logits beat labels*: In Class-Incremental Learning, new task heads overwrite old class boundaries unless inter-class dark logit geometry $z_{\text{past}}$ anchors them (guard against stale-logit bias via balanced final-head calibration `BiC`/`WA` weight normalization!).
2. **Parameter-Isolated & Orthogonal Subspace Adapters (`O-LoRA` / `InfLoRA` — Replay-Free!)**:
   - When privacy/GDPR forbids storing past user examples in a replay buffer, allocate a lightweight task/epoch LoRA branch $(B_t, A_t)$ and constrain new input subspace $A_t \in \mathbb{R}^{r \times d}$ to lie in the **orthogonal complement** of all previous tasks' subspaces:
     $$\mathcal{L}_{\text{orth}} = \lambda \sum_{i=1}^{t-1} \|A_t A_i^T\|_F^2 \quad (\text{or project } A_t \leftarrow A_t - A_t U_{\text{old}} U_{\text{old}}^T \text{ exactly via SVD of past inputs!})$$
   - Guarantees $\Delta W_t x_{\text{old}} \approx 0$ so new weight updates cannot overwrite directions activated by past tasks!
3. **Curvature Regularization (`EWC` / `SI` / ` Kronecker K-FAC`)**:
   - Penalize $\frac{\lambda}{2} \sum_j F_j (\theta_j - \theta^*_{\text{old}, j})^2$ weighted by empirical Fisher diagonal $F_j = \mathbb{E}[(\partial \log p / \partial \theta_j)^2]$; works well for **Task-Incremental / Domain-Shift RL**, though insufficient *alone* for Class-Incremental classification without tiny replay or orthogonal adapters.

## 2. Solving the Other Half: Curing **Loss of Plasticity** (`Continual Backprop` / `ReDo`)
Standard deep networks trained across $50+$ sequential tasks or non-stationary RL regimes **gradually lose the ability to learn new tasks** (validation accuracy on Task 50 drops far below a fresh random network trained on Task 50 alone!) due to **dormant/dead units, unbounded weight norm inflation, and feature rank collapse**:
1. **Dormant Neuron Recycling (`ReDo` / `Continual Backprop` `CBP`)**:
   - Every $K$ thousand steps, compute each hidden neuron's normalized activation utility $u_i = \frac{\mathbb{E}[|h_i|]}{\frac{1}{H}\sum_j \mathbb{E}[|h_j|]} \cdot \|w_{\text{out}, i}\|_1$.
   - For the bottom $\rho \approx 0.1\%\text{–}1\%$ **dormant neurons** ($u_i < \tau_{\text{dormant}}$, sustained over maturity age $> m$ steps): **re-initialize incoming weights $w_{\text{in}, i}$ from fresh Kaiming init and zero outgoing weights $w_{\text{out}, i} = 0$** (plus reset their Adam $m, v$ moments to `0`!) — injects fresh newborn learning capacity with **zero instant jump** in current network output!
2. **`Shrink-and-Perturb` + `RMSNorm` + Spectral/L2 Regenerative Weight Decay**:
   - Penalize $\|\theta - \theta_{\text{init\_dist}}\|_2^2$ (or periodic $\theta \leftarrow (1 - \lambda)\theta + \sigma \epsilon$, $\lambda \approx 10^{-4}$) + `LayerNorm`/`RMSNorm` + `Concatenated ReLU` (`CReLU`) / `GELU` to stop pre-activation drift into saturated flat zones.

## 3. Wake–Sleep Episodic-to-Parametric Memory Consolidation
- **Awake (Zero-Latency Fast Learning)**: Write new facts, user corrections, and verified trajectories immediately into a non-parametric **Episodic Vector/Graph Store (RAG)** — $100\%$ instant recall with zero risk of corrupting weights on a batch of size 1!
- **Sleep (Periodic Offline Consolidation)**: Once episodic buffer accumulates $\ge N$ verified items, generate synthetic multi-angle self-study QA + replay mix and distill into an `O-LoRA` / `DER++` parametric adapter while pruning consolidated episodic duplicates.

## 4. Verification
- Always report the full **$K \times K$ Continual Accuracy Matrix $R_{i,j}$** (accuracy on task $j$ after training through task $i$): verify **Backward Transfer (`BWT` = $\frac{1}{K-1}\sum_{j<K}(R_{K,j} - R_{j,j})$)** stays $> -3\%$ **AND** **Forward Plasticity ($R_{k,k}$ vs Scratch Baseline)** does not decay with $k$!

## Related skills
- `continual-pretraining-and-domain-adaptation` — bulk domain `CPT` with 10–15% replay.
- `low-rank-and-quantized-peft` — multi-adapter management and `LoRA` merging.
