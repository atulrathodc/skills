---
name: self-play-and-zero-data-curriculum-learning
description: Build competitive multi-agent Self-Play systems (AlphaZero MCTS, Fictitious Self-Play, PSRO League Training) and Zero-Human-Data Asymmetric Proposer-Solver Self-Play models (Absolute Zero Reasoner AZR, R-Zero, SPAG) grounded in deterministic verifiers.
triggers: [self-play, alphazero, fictitious self-play, psro, league training, absolute zero reasoner, azr, proposer solver self-play, zero data reasoning, r-zero, spag, asymmetric self-play]
aliases: [alphazero-self-play, absolute-zero-reasoner, proposer-solver-self-play, league-self-play, psro-fsp]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[absolute-zero-azr|alphazero-mcts|psro-league]"
---

# Competitive Self-Play (`AlphaZero`/`PSRO`) & Zero-Data Proposer–Solver (`Absolute Zero`) Playbook

Use this skill when training models to superhuman mastery **without human demonstrations or human-curated problem prompts**, using symmetric game rules or asymmetric **Proposer $\leftrightarrow$ Solver** self-play grounded in a deterministic code/math/theorem sandbox.

## 1. Zero-Human-Data Proposer–Solver Self-Play (`Absolute Zero Reasoner` `AZR` / `R-Zero`)
How an LLM learns frontier coding, math, and deductive/inductive reasoning starting from **zero human training problems**:
1. **Dual-Role Single-Model Architecture + Deterministic Sandbox**:
   - One shared policy $\pi_\theta$ alternates between two prompted roles backed by a **hermetic deterministic executor** (Python sandbox / Lean 4 kernel / SQL engine):
     - **Proposer Role ($\pi_\theta^{\text{prop}}$)**: Samples a candidate program/theorem + inputs (seeded from a growing diverse archive of past valid tasks to prevent mode collapse!) across **3 complementary cognitive modes**:
       1. *Deduction*: Given `(program P, input x)` $\to$ execute sandbox to get ground-truth `y = P(x)`, task Solver to predict `y`!
       2. *Abduction*: Given `(program P, output y)` $\to$ task Solver to invert and find a valid `x` such that `P(x) == y`!
       3. *Induction*: Given I/O pairs `{(x_k, P(x_k))}` + spec $\to$ task Solver to synthesize code `P'` passing held-out test inputs!
     - **Solver Role ($\pi_\theta^{\text{solve}}$)**: Rolls out $G = 8$ attempts on valid proposed tasks and receives binary verified outcome reward $r_{\text{solve}} \in \{0, 1\}$.
2. **Learnability Frontier Reward for the Proposer (The Engine of Automatic Curriculum!)**:
   - Measure the Solver's empirical pass rate $\bar{p} = \frac{1}{G}\sum_{g=1}^G r_{\text{solve}}^{(g)}$ on the proposed task:
     $$r_{\text{proposer}} = \begin{cases} -\text{penalty} & \text{if proposed program fails syntax, times out, is non-deterministic, or trivial constant} \\ 0 & \text{if } \bar{p} = 0 \; (\text{too hard/unsolvable}) \;\text{ or }\; \bar{p} = 1 \; (\text{already trivial!}) \\ 4 \bar{p} (1 - \bar{p}) \; (\text{or } 1 - | \bar{p} - 0.5 |) & \text{peaks at } \bar{p} = 0.5 \text{ frontier!} \end{cases}$$
   - Jointly update both roles via task-role-stratified `RLVR` (`TRR++` / `Dr.GRPO` normalizing advantages **separately per role & task mode**!). As the Solver gets smarter, `p=1` tasks drop to `0` Proposer reward, forcing the Proposer to invent progressively deeper algorithms automatically!
3. **Mandatory Anti-Cheat Sandbox Filters**:
   - Determinism check (run `P(x)` twice with different random seeds — reject if outputs differ!), non-triviality check (reject identity/constant outputs or massive serialized blobs), and strict execution timeout + memory + forbidden-syscall (`os`, `sys`, `time`, `random`) AST ban!

## 2. Two-Player & Multi-Agent Competitive Self-Play (`AlphaZero`, `FSP`, `PSRO` Leagues)
- **`AlphaZero` Policy-Value Self-Play Loop**:
  - Dual-head network $f_\theta(s) = (\mathbf{p}, v \in [-1, 1])$ guides **PUCT MCTS** ($Q(s,a) + c_{\text{puct}} P(s,a)\frac{\sqrt{\sum_b N(s,b)}}{1 + N(s,a)}$) with **Dirichlet root noise** (`0.75 * P + 0.25 * Dir(α)`) for exploration; MCTS visit-count distribution $\boldsymbol{\pi}_{\text{MCTS}} \propto N(s, a)^{1/\tau}$ becomes the **amplified policy target** $-\boldsymbol{\pi}_{\text{MCTS}}^T \log \mathbf{p}$ alongside game outcome MSE $(z - v)^2$!
  - **Champion Gate**: Only promote candidate checkpoint $\theta_{\text{new}}$ when it beats current best $\theta_{\text{best}}$ by $\ge 55\%$ win-rate over 200+ duplicate-seed games (or use continuous KataGo-style Kata-selfplay with auxiliary board ownership targets for $5\times$ faster convergence).
- **Curing Non-Transitive Rock–Paper–Scissors Cycling (`PSRO` & League Training)**:
  - Latest-vs-Latest `1v1` self-play (`π_t` vs `π_t`) forgets how to beat `π_{t-50}` and cycles forever in imperfect-information games!
  - Maintain a **Frozen Historical Menagerie** + **Prioritized Fictitious Self-Play (`PFSP`)** (sampling past opponents proportional to $(1 - \text{win\_rate})^\gamma$, focusing practice on opponents that currently exploit you!) + dedicated **Main Exploiters** (`AlphaStar` League) to expose brittle blind spots!

## 3. Verification
- Track **True Elo / Glicko-2 against a fixed frozen gauntlet of milestone checkpoints** (`ckpt_0, ckpt_100, ckpt_500` + external baseline): rising win-rate against `π_{t-1}` while losing to `ckpt_100` immediately diagnoses cyclic forgetting!

## Related skills
- `ai-sandbox-and-code-execution` — hermetic AST & resource-capped sandboxes for `AZR` code proposers.
- `reinforcement-and-verifiable-reward-finetuning` — `DAPO` / `Dr.GRPO` gradient update mechanics.
