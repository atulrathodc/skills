---
name: self-bootstrapping-reasoning-and-self-rewarding
description: Train LLMs to self-improve iteratively via STaR (Self-Taught Reasoner with hint rationalization), Quiet-STaR token-level thought bootstrapping, ReST-EM, SPIN (Self-Play Fine-Tuning against previous checkpoints), and Meta/Self-Rewarding LLM loops.
triggers: [star reasoning, self-taught reasoner, quiet-star, rest-em, reinforced self-training, spin finetuning, self-play fine-tuning, self-rewarding, meta-rewarding, iterative self-improvement, rationalization]
aliases: [star-reasoning, quiet-star, rest-em, spin-self-play, self-rewarding-llm]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[star|quiet-star|rest-em|spin|self-rewarding]"
---

# Self-Bootstrapping Reasoning (`STaR`, `ReST-EM`, `SPIN`) & Self-Rewarding LLMs Playbook

Use this skill when iteratively bootstrapping an LLM's reasoning, coding, alignment, or judging capabilities using its **own generated trajectories** across outer-loop Expectation–Maximization (`EM`) or adversarial self-play rounds.

## 1. `STaR` (Self-Taught Reasoner) & `ReST-EM` (Verified Outer-Loop Self-Training)
Given problems with checkable final answers $(x_i, y_i^*)$ (or unit tests) but **zero human chain-of-thought rationales**:
1. **`E-Step` (Parallel Rollout + Outcome Filtering)**: Sample $K \in [8, 32]$ diverse CoT trajectories $(\hat{r}_{i,k}, \hat{y}_{i,k}) \sim \pi_{\theta_{t-1}}(\cdot \mid x_i)$ at $T = 0.7\text{–}0.8$; retain valid traces where $\hat{y}_{i,k} == y_i^*$.
   - **Cap Per-Prompt Trajectory Dominance (`ReST-EM` Weighting)**: Easy prompts produce $32/32$ valid traces while hard frontier prompts produce $1/32$! Downweight or subsample to **at most $M_{\max} = 2\text{–}4$ shortest/cleanest diverse correct traces per prompt** so easy problems don't flood $95\%$ of gradient steps!
2. **`STaR` Backward Rationalization (Unlocking `0/32` Hard Problems)**:
   - For problems where all $K$ rollouts failed, prompt the model *with the ground-truth answer hint* $(x_i, \text{Hint: } y_i^*)$ to generate a backward rationale $\tilde{r}_i \to y_i^*$.
   - **CRITICAL Anti-Leak Rule**: Strip the hint completely from the prompt before adding $(x_i \to \tilde{r}_i, y_i^*)$ to the SFT set, **AND filter out any rationalized trace that mentions `"Given the hint"` or jumps to $y_i^*$ without valid intermediate derivation** (verify intermediate steps or check log-likelihood under unhinted prompt!).
3. **`M-Step` — MANDATORY Reset-to-Base $\theta_0$ Rule**:
   - Fine-tune starting from the **original clean base checkpoint $\theta_0$** (NOT continuing optimizer steps on $\theta_{t-1}$!), or early-round memorizing errors lock the policy into narrow low-entropy modes by round 3!

## 2. `Quiet-STaR` (Unsupervised Thought Bootstrapping on Raw Web Text)
Learns implicit internal reasoning across *arbitrary unlabeled pretraining documents* with **zero QA pairs or verifiers**:
- At every token position $t$ in parallel (using a custom block-diagonal diagonal-lookahead attention mask!), generate $N = 4\text{–}8$ short internal thoughts `<|startthought|> c_{t, 1..T_c} <|endthought|>`, mix post-thought hidden state with base hidden state via a zero-initialized learned gate, and score how much thought $j$ improves **future $n_{\text{true}} = 4$ ground-truth tokens' log-likelihood** relative to the mean across the $N$ thoughts ($A_{t,j} = r_{t,j} - \bar{r}_t$), reinforcing helpful thoughts (`A > 0`) via `REINFORCE`!

## 3. `SPIN` (Self-Play Fine-Tuning — Extracting Extra Gains After SFT Saturates)
Once standard SFT on human demonstrations $D_{\text{SFT}} = \{(x, y_{\text{real}})\}$ plateaus:
- Treat round-$t$ checkpoint $\pi_{\theta_t}$ as the **Opponent Generator** sampling synthetic completions $y_{\text{syn}} \sim \pi_{\theta_t}(\cdot \mid x)$, and train $\pi_{\theta_{t+1}}$ via contrastive logistic loss (with $\pi_{\theta_t}$ as reference!) to rank **real human $y_{\text{real}}$ strictly above self-generated $y_{\text{syn}}$**:
  $$\mathcal{L}_{\text{SPIN}}(\theta, \theta_t) = \mathbb{E}\!\left[ \log\!\left(1 + \exp\!\left(-\beta \left[ \log\frac{\pi_\theta(y_{\text{real}}|x)}{\pi_{\theta_t}(y_{\text{real}}|x)} - \log\frac{\pi_\theta(y_{\text{syn}}|x)}{\pi_{\theta_t}(y_{\text{syn}}|x)} \right]\right)\right) \right]$$
- Stop after $2\text{–}3$ rounds once $y_{\text{syn}}$ becomes indistinguishable from $y_{\text{real}}$ (continuing past Nash convergence overfits surface punctuation!).

## 4. `Self-Rewarding` & `Meta-Rewarding` Language Models (Preventing Self-Praise Drift)
When the model acts as **both Policy Actor and LLM-as-a-Judge** (`Actor -> Generate N responses -> Judge own responses -> DPO`):
- **Three Guardrails Against Wireheading & Verbosity Inflation**:
  1. **Additive Pointwise Discrete Rubric (`1–5` Integer Criteria Checklist)** instead of holistic continuous floats, evaluated across **both `(A, B)` and `(B, A)` swapped orderings** (drop inconsistent flip ties!).
  2. **Explicit Length-Penalty / Tie Bucket**: Reject pairs where the longer response wins solely by word count ($> 1.3\times$ length without higher information-density rubric points).
  3. **`Meta-Rewarding` Judge Calibration**: Sample multiple critiques/judgments per pair and train the **Judge capability itself** via DPO to prefer consistent, rubric-grounded critiques over superficial self-praise!

## 5. Verification
- Evaluate every outer iteration $t = 1..4$ on an **external non-self judge / deterministic benchmark** and verify `pass@1` rises **without** `pass@16` collapsing or average token length doubling.

## Related skills
- `self-learning-models-guide` — Model Autophagy Disorder (`MAD`) laws and anchor replay.
- `reinforcement-and-verifiable-reward-finetuning` — online `DAPO` / `Dr.GRPO` single-loop alternative to outer-loop `ReST-EM`.
