---
name: reinforcement-and-verifiable-reward-finetuning
description: Train reasoning, coding, math, and agentic models with Online RLHF and RL with Verifiable Rewards (PPO, RLOO, REINFORCE++, GRPO, Dr.GRPO, DAPO Clip-Higher & Dynamic Sampling, Process Reward Models, and vLLM-FSDP rollout sync).
triggers: [rlvr, verifiable rewards, dapo, dr.grpo, dr-grpo, rloo, reinforce++, online rlhf, clip-higher, dynamic sampling, entropy collapse, rollout engine, process reward model]
aliases: [rlvr-finetuning, dapo, dr-grpo, rloo-finetuning, reinforce-plus-plus, reasoning-rl-finetuning]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[grpo|dapo|dr-grpo|rloo|ppo]"
---

# Online RLHF & Verifiable-Reward Reasoning (`RLVR`) Playbook (`DAPO`, `Dr.GRPO`, `RLOO`, `PPO`)

Use this skill when training reasoning, coding, math, SQL, formal-proof, or multi-turn tool-using agents via online rollouts against deterministic execution verifiers (`RLVR`) or learned Outcome/Process Reward Models (`ORM`/`PRM`).

## 1. Choosing Between `DAPO` / `Dr.GRPO`, `RLOO` / `REINFORCE++`, and `PPO`
- **`GRPO` / `Dr.GRPO` / `DAPO` (Default for Verifiable Math, Code & Tool Agents)**:
  - Samples $G \in [8, 64]$ rollouts per prompt $q$; eliminates the value-critic network (saving ~40–50% model VRAM vs PPO).
- **`RLOO` (REINFORCE Leave-One-Out) & `REINFORCE++`**:
  - Uses exact unbiased leave-one-out baseline $A_i = r_i - \frac{1}{G - 1}\sum_{j \ne i} r_j$ (plus batch-wide advantage whitening in `REINFORCE++`); preferred when $G$ is small ($G = 2\text{–}4$) or rewards are continuous learned RM scores where intra-group `std` division distorts reward scale.
- **`PPO` (Actor + Value Critic)**:
  - Reserve for dense **token-level Process Reward Models (`PRM`)** or multi-turn long-horizon environments where per-step credit assignment ($V(s_t)$ + GAE $\lambda = 0.95$) significantly reduces variance over trajectory-level outcome rewards; always **warm up the Critic head for 50–100 steps** with frozen Actor first so random initial value estimates don't corrupt Actor step 1!

## 2. Frontier `DAPO` & `Dr.GRPO` Stabilization Fixes (Preventing Collapse & Length Hacking)
Naive `GRPO` suffers from rapid entropy collapse, zero-gradient prompt waste, and wrong-answer length inflation. Apply these 4 proven fixes (`verl` / `TRL` / `OpenRLHF`):
1. **Asymmetric `Clip-Higher` ($\varepsilon_{\text{low}} = 0.2,\; \varepsilon_{\text{high}} = 0.28$)**:
   - Symmetric PPO clipping $[0.8, 1.2]$ caps a rare `p = 0.01` "aha-moment" reasoning pivot token at `0.012`, starving exploration while `p = 0.9` tokens move freely, collapsing policy entropy to 0! Raising $\varepsilon_{\text{high}} = 0.28$ sustains reasoning diversity across thousands of steps.
2. **Eliminate Sample-Length & Difficulty-Std Bias (`Dr.GRPO` / Token-Level Normalization)**:
   - Dividing each rollout's loss individually by $\frac{1}{|o_i|}$ rewards **shorter correct** answers (fine) *and* **longer incorrect** answers (dilutes negative penalty per token, causing 16K-token rambling loops!).
   - Normalize policy loss across the **total active tokens in the global prompt-group batch** (or fixed max length $L_{\max}$), and examine removing intra-group `/ std(r)` (`Dr.GRPO`) so trivial `95%`-solved prompts aren't over-amplified relative to balanced `50%` frontier prompts.
3. **Dynamic Sampling (Zero-Variance Group Filtering)**:
   - When all $G$ rollouts succeed (`1/1`) or all fail (`0/0`), $A_i \equiv 0$ — contributing zero gradient while shrinking effective batch size and destabilizing updates! Over-sample prompts dynamically until every training batch contains $B$ prompts with **`0 < num_correct < G`**.
4. **Overlong Filtering / Soft Length Punishment**:
   - **Mask out loss on truncated rollouts** that hit `max_new_tokens` without finishing (punishing valid unfinished chain-of-thought as `-1` teaches the model to guess prematurely!), paired with a smooth linear soft-length penalty inside `[L_max - L_cache, L_max]`.

## 3. Verifier Hardening & Rollout-Trainer Engine Sync
- **Hermetic Anti-Hack Verifiers**: Never reward regex string matching alone (`"\\boxed{"` at end after listing 10 guesses, overwriting `assert` in Python unit tests, or emitting empty tests). Run code inside isolated sandboxes with hidden post-submission test suites, AST/import guards, and strict single-final-answer extraction.
- **Unbiased Non-Negative KL Estimator (`k3`)**: When including $\beta \operatorname{KL}(\pi_\theta \| \pi_{\text{ref}})$, compute $\exp(\log\pi_{\text{ref}} - \log\pi_\theta) - (\log\pi_{\text{ref}} - \log\pi_\theta) - 1 \ge 0$ (never raw $\log\pi_\theta - \log\pi_{\text{ref}}$, which goes negative and explodes if placed outside the surrogate!). For pure verifiable reasoning (`DAPO`), $\beta = 0.0$ (or `0.001`) lets the model depart from SFT priors to discover longer verification chains.
- **vLLM/SGLang ↔ FSDP Logprob Drift**: Inference engines (`vLLM` FP16/BF16 paged kernels) and training engines (`FSDP` FlashAttention) produce slightly different log-probs ($\Delta \approx 10^{-3}$). Always recompute `old_logps` with the **training engine** (or apply truncated importance sampling ratio $\min(\pi_{\text{train}} / \pi_{\text{rollout}}, c)$) before multi-epoch PPO updates!

## 4. Verification
- Track `pass@1`, `pass@16` (if `pass@1` rises while `pass@16` drops sharply, policy entropy collapsed into mode-sharpening without new reasoning!), policy entropy, mean rollout length, clip-fraction, and KL per step.

## Related skills
- `grpo`, `ppo`, `rlhf`, `mlx-grpo` — quick single-algorithm references.
- `ai-sandbox-and-code-execution` — secure execution sandboxes for code RLVR verifiers.
