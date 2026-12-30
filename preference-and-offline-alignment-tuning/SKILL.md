---
name: preference-and-offline-alignment-tuning
description: Align models with offline contrastive and reference-free preference methods (DPO + NLL anchor, IPO, SimPO, CPO, ORPO, KTO for unpaired thumbs-up/down feedback, APO, and iterative on-policy DPO) without verbosity hacking or log-prob collapse.
triggers: [simpo, ipo, orpo, kto, cpo, apo, preference optimization, offline alignment, chosen rejected, verbosity bias, likelihood displacement, iterative dpo, unpaired preference]
aliases: [simpo-alignment, ipo-alignment, preference-tuning, offline-alignment, apo-alignment, cdpo]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[dpo|simpo|ipo|orpo|kto]"
---

# Offline Preference & Reference-Free Alignment Playbook (`DPO`, `SimPO`, `IPO`, `ORPO`, `KTO`)

Use this skill when aligning an SFT (or base, for `ORPO`) model from pairwise `(prompt, chosen, rejected)` preferences or unpaired binary `(prompt, response, label ∈ {+1, -1})` user feedback without running an online RL critic loop.

## 1. Choosing the Exact Offline Preference Objective
| Method | Needs Frozen `π_ref`? | Input Data | Key Equation / Strength |
| :--- | :---: | :--- | :--- |
| **`DPO` + SFT Anchor (`RPO`)** | Yes | Paired $(y_w, y_l)$ | $-\log\sigma\!\big(\beta (\Delta_w - \Delta_l)\big) + \alpha \mathcal{L}_{\text{NLL}}(y_w)$ — prevents likelihood collapse! |
| **`IPO`** | Yes | Paired $(y_w, y_l)$ | $\left((\Delta_w - \Delta_l) - \frac{1}{2\beta}\right)^2$ — quadratic margin prevents overfitting deterministic pairs |
| **`SimPO`** | **No (Saves 50% Model VRAM!)** | Paired $(y_w, y_l)$ | $-\log\sigma\!\left(\frac{\beta}{|y_w|}\log\pi_\theta(y_w|x) - \frac{\beta}{|y_l|}\log\pi_\theta(y_l|x) - \gamma\right)$ — length-normalized, kills verbosity bias! |
| **`ORPO`** | **No** | Paired $(y_w, y_l)$ | $\mathcal{L}_{\text{SFT}}(y_w) - \lambda \log\sigma\!\left(\log\frac{\operatorname{odds}_\theta(y_w|x)}{\operatorname{odds}_\theta(y_l|x)}\right)$ — single-stage SFT + alignment |
| **`KTO`** | Yes | **Unpaired** $(y, \pm 1)$ | Prospect-theory utility relative to batch KL reference point $z_0$ — trains directly on production `👍/👎` logs! |
| **`APO-zero`** | Yes | Paired $(y_w, y_l)$ | Explicitly forces $\Delta_w > 0$ **and** $\Delta_l < 0$ when $y_w$ outranks current policy |

*(Above, $\Delta_y = \log\pi_\theta(y|x) - \log\pi_{\text{ref}}(y|x)$ summed over completion tokens only.)*

## 2. Three Classic Preference-Tuning Failure Modes & Exact Fixes
1. **Likelihood Displacement (Both `log π(y_w)` AND `log π(y_l)` Drop Simultaneously!)**:
   - Vanilla `DPO` only maximizes the *margin* $\Delta_w - \Delta_l$. When $y_w$ and $y_l$ share 90% of prefix tokens (common in math/code edits!), gradients push shared valid tokens **down**, causing gibberish/degeneration after 1–2 epochs!
   - **Fix**: Add a small SFT anchor `+ 0.1 * NLL(y_w)` (`RPO` / `DPO+NLL`), **or** mask identical shared prefix tokens, **or** use `APO-zero`, and cap training at **1 epoch** with tiny LR (`3e-7 – 1e-6` Full, `5e-6 – 2e-5` LoRA).
2. **Length / Verbosity Hacking**:
   - Sequence-summed log-ratios scale linearly with token length $|y|$, letting models inflate reward margin via bloated bullet-point padding.
   - **Fix**: Length-control preference pairs ($|y_w| \approx |y_l|$ when constructing datasets) **or** use **`SimPO`** ($\beta \in [2.0, 2.5]$, target margin $\gamma \in [0.5, 1.4]$, length-normalized average log-prob matches inference beam-search scoring!).
3. **Off-Policy Distribution Shift**:
   - Static third-party `(chosen, rejected)` datasets collected from GPT-4 are severely off-policy for your 8B SFT model.
   - **Fix (On-Policy / Iterative DPO)**: Sample $N = 5\text{–}8$ responses per prompt **from your own SFT policy** ($T = 0.8$), score with a strong Reward Model / Judge, pair best vs worst (with minimum score gap threshold so noisy ties are dropped!), and precompute `ref_logps` offline once to free `π_ref` VRAM during training!

## 3. Memory Trick When `π_ref` IS Required (`DPO` / `IPO` / `KTO`)
- **With LoRA**: Never load two copies of the base model! Compute `π_ref` log-probs by temporarily disabling the LoRA adapter (`with model.disable_adapter():`) on the **same single model in VRAM**!
- **With Full-FT**: Run one forward-only pass over the dataset before step 0 to save `(ref_chosen_logps, ref_rejected_logps)` as float32 columns in Parquet/Arrow, then unload `π_ref` completely (`0` extra VRAM during training).

## 4. Verification
- Monitor **4 mandatory live curves**: `rewards/margins` (must rise $> 0$), `rewards/accuracies` (target $0.65\text{–}0.85$; $> 0.98$ signals severe overfitting!), **`logps/chosen`** (must **not** plummet steeply!), and **mean generation token length** on a validation prompt set.

## Related skills
- `dpo`, `kto`, `orpo` — quick single-method summaries.
- `reinforcement-and-verifiable-reward-finetuning` — online `GRPO` / `DAPO` when deterministic verifiers exist.
- `llm-as-judge-and-eval-harnesses` — position-debiased (`A/B` + `B/A` swap) length-controlled win-rate evaluation.
