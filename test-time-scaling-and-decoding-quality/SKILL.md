---
name: test-time-scaling-and-decoding-quality
description: Boost model accuracy, reasoning, and truthfulness without retraining via Parallel & Sequential Test-Time Compute Scaling (PRM Step-Beam/MCTS, Best-of-N Verifiers, Weighted Self-Consistency, Execution-Critique Loops) and Advanced Decoding (Min-P, Contrastive Decoding, DoLa, Activation Steering).
triggers: [test-time scaling, best-of-n, self-consistency, prm search, step beam search, mcts reasoning, min-p, min_p, contrastive decoding, dola, activation steering, representation engineering, budget forcing]
aliases: [prm-tree-search, min-p-sampling, contrastive-decoding, dola-decoding, activation-steering, best-of-n-verifier]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[best-of-n|prm-search|min-p|dola|steering]"
---

# Test-Time Compute Scaling, Verifier Search & Decoding Quality Playbook

Use this skill to unlock **$+5\text{–}30$ point accuracy gains at inference time** (zero weight updates!) by allocating adaptive test-time compute, step-level process verification, execution feedback, or hallucination-suppressing decoding samplers.

## 1. Parallel, Tree-Guided & Sequential Test-Time Compute Scaling
Match the test-time scaling strategy to **problem difficulty** (compute-optimal allocation):
1. **Easy / Medium Prompts $\to$ Sequential Self-Revision or Small `Best-of-N` ($N = 4$)**:
   - **Execution-Grounded Revision Loop (Code / SQL / Math / Formal Specs)**: Sample candidate $\to$ execute against real compiler / unit test / schema / symbolic solver $\to$ feed **exact minimal stderr/counterexample** back in-context for targeted repair ($1\text{–}3$ turns). *Warning*: Intrinsic "self-critique" *without* an external verifier or strong reasoning prior often flips right answers to wrong ones!
   - **Budget Forcing (`s1` Simple Test-Time Scaling)**: On reasoning models (`<think>`), if the model emits `</think>` too early on a hard problem, suppress `</think>` once or twice and append `"Wait, let me double-check each assumption and test an edge case:"` to force deeper verification; truncate cleanly when thinking budget hits ceiling.
2. **Medium-Hard Closed-Form Prompts $\to$ Confidence-Weighted `Self-Consistency`**:
   - Sample $N \in [8, 32]$ diverse paths ($T \in [0.6, 0.8]$, `Min-P = 0.05`), canonicalize final answers (`sympy` equivalence / AST normalization — string equality misses `"1/2"` vs `"0.5"`!), and sum verifier scores or length-normalized log-probs per equivalence class (beats raw unweighted vote counts!).
3. **Hard Multi-Step Problems $\to$ `PRM` Step-Level Beam Search / `REBASE` (Beats Naive `Best-of-N` at $3\times$ Lower FLOPs!)**:
   - Instead of paying full token cost for $N=64$ complete trajectories of which 55 derailed at step 2, split generation at step boundaries (`\n\n`), score partial prefixes with a **Process Reward Model (`PRM`)**, prune dead-end prefixes immediately, and branch remaining KV-cached prefixes via `RadixAttention` copy-on-write!

## 2. Next-Token Sampling & Hallucination-Suppression Decoders
- **`Min-P` Sampling (Replaces Static `Top-P` / `Top-K` for Diverse High-Temp Generation)**:
  - Keeps tokens $i$ whose probability satisfies $p_i \ge p_{\min} \cdot \max_j p_j$ (default **`min_p = 0.05 – 0.1`**).
  - *Why it wins*: When the model is confident on code syntax (`p_max = 0.96`), `top_p = 0.95` works, **but** when uncertain at a creative/branching token (`p_max = 0.12`), `top_p = 0.95` includes **hundreds of noisy low-probability tail tokens** causing incoherence! `Min-P` automatically tightens when confident (`>= 0.048`) and bounds tail noise when uncertain (`>= 0.006`), allowing higher temperatures ($T = 0.8\text{–}1.2$) without collapse.
- **`Contrastive Decoding` (`CD`) & `DoLa` (Decoding by Contrasting Layers — Truthfulness Boost)**:
  - **`CD`**: $\text{score}(x_t) = \log p_{\text{expert}}(x_t) - \alpha \log p_{\text{amateur}}(x_t)$ (masked to plausible tokens $p_{\text{expert}}(x_t) \ge \beta \max p_{\text{expert}}$ so $-\infty$ amateur log-probs never boost garbage tokens!). Subtracts surface-level repetition and common-misconception priors!
  - **`DoLa`** (Single-Model Zero-Extra-Checkpoint!): Contrasts final mature layer logits $L_N$ against an early/mid layer's premature `lm_head(norm(h_m))` logits ($m$ chosen dynamically via max Jensen-Shannon divergence), amplifying factual knowledge injected in late layers.

## 3. Inference-Time Activation Steering (`CAA` Contrastive Activation Addition)
- Compute mean hidden-state difference $v_l = \frac{1}{|D|}\sum_{(x^+, x^-)} \left(h_l(x^+) - h_l(x^-)\right)$ across 50–200 contrastive prompt pairs at middle layers ($l \approx 0.4 L .. 0.7 L$), normalize, and add $h_l \leftarrow h_l + \gamma v_l$ ($\gamma \in [-2, +2]$) during forward hooks to steer conciseness, refusal threshold, honesty, or tone without modifying weights.

## 4. Verification
- Always plot **Accuracy (`pass@1` / `maj@k` / `best@k`) vs Total Inference FLOPs or Wall-Clock Dollars** — verify `best@N` outperforms a $2\times$ larger model at equal latency/cost before deploying multi-sample search.

## Related skills
- `test-time-compute`, `rejection-sampling`, `process-reward-models` — quick baseline notes.
- `serving-batching-and-kv-system-optimization` — `RadixAttention` shared-prefix KV branching for `Best-of-N` and tree search ($0$ repeated prompt prefill cost!).
