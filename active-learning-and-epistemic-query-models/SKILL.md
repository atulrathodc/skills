---
name: active-learning-and-epistemic-query-models
description: Build self-directed Active Learning and Optimal Experiment Design loops that acquire maximum-information samples using Epistemic Mutual Information (BALD, BatchBALD), Diverse Gradient Embeddings (BADGE), Deep Ensembles / Laplace LoRA, and Bayesian Optimization.
triggers: [active learning, epistemic uncertainty, aleatoric uncertainty, bald, batchbald, badge active learning, query by committee, core-set selection, optimal experiment design, pool-based active learning, acquisition function]
aliases: [active-learning, bald-batchbald, badge-acquisition, epistemic-uncertainty, optimal-experiment-design]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[bald|badge-batch|deep-ensemble|experiment-design]"
---

# Active Learning, Epistemic Uncertainty (`BALD`/`BADGE`) & Experiment Design Playbook

Use this skill when a model controls **which unlabeled data points, wet-lab assays, simulations, or human annotations to query next** under a strict labeling or experimental budget — achieving $3\text{–}10\times$ higher data efficiency than random sampling.

## 1. Epistemic vs Aleatoric Uncertainty (Why Max-Entropy Sampling Fails!)
- **The Predictive-Entropy Trap**: Acquiring unlabeled samples with maximum single-model predictive entropy $H(y \mid x) = -\sum_c p(c|x)\log p(c|x)$ consistently selects **blurry, corrupted, misformatted, or inherently ambiguous `50/50` boundary noise (`Aleatoric Uncertainty`)** — labeling those points teaches the model almost nothing!
- **`BALD` (Bayesian Active Learning by Disagreement — Pure Epistemic Signal)**:
  - Maintain a posterior ensemble of $M = 5\text{–}10$ models $\{\theta_1, \dots, \theta_M\}$ (via **Deep Ensembles**, **Multi-Head `TabM` BatchEnsemble**, **Last-Layer Laplace Approximation**, or stochastic **MC-Dropout** forward passes) and score **Mutual Information** $\mathbb{I}(y;\; \theta \mid x)$:
    $$\alpha_{\text{BALD}}(x) = \underbrace{H\!\left(\frac{1}{M}\sum_{m=1}^M p_{\theta_m}(y \mid x)\right)}_{\text{Total Marginal Entropy}} - \underbrace{\frac{1}{M}\sum_{m=1}^M H\!\big(p_{\theta_m}(y \mid x)\big)}_{\text{Expected Aleatoric Entropy}}$$
  - **Why it works**: An unlearnable noisy/ambiguous image makes *every* ensemble member output `[0.5, 0.5]` $\implies \alpha_{\text{BALD}} = H(0.5) - H(0.5) = \mathbf{0}$ (ignored!). A clean novel corner case makes Member 1 confident `[0.99, 0.01]` and Member 2 confident `[0.01, 0.99]` $\implies \alpha_{\text{BALD}} = \ln 2 - 0 = \mathbf{\max}$ (acquired immediately!).

## 2. Batch-Mode Acquisition Diversity (`BADGE` & `BatchBALD`)
In deep learning we acquire labels in batches of $B = 64\text{–}5,000$ before retraining. **Picking Top-$B$ individual `BALD` scores fails** because it selects $B$ near-duplicate frames of the *exact same* uncertain cluster (`Batch Mode Redundancy`)!
- **`BADGE` (Batch Active Learning by Diverse Gradient Embeddings — Zero-Hyperparameter Default)**:
  1. For each unlabeled candidate $x \in U$, compute its hard pseudo-label $\hat{y} = \arg\max p_\theta(y \mid x)$ and form the **last-layer hallucinated loss gradient embedding** $g_x = \frac{\partial}{\partial W_{\text{last}}} \operatorname{CE}(p_\theta(x), \hat{y}) = (p_\theta(x) - e_{\hat{y}}) \otimes h(x)$ (projected via random Johnson-Lindenstrauss sketch if $C \cdot d$ is large!).
     - *Notice*: Uncertain points have large $\|p_\theta(x) - e_{\hat{y}}\|_2 \implies$ **large vector norm $\|g_x\|_2$**; semantically similar points point in the **same gradient direction**!
  2. Select $B$ query points via **`k-Means++` seeding** ($D^2$ distance sampling) over $\{g_x\}$ — automatically picks points with **both large gradient magnitude (uncertainty) AND orthogonal directions (batch diversity)** in $O(|U| B)$ time!
- **`Core-Set` (`k-Center Greedy` in Penultimate Feature Space)**: Preferred in the **cold-start (`0` initial labels)** round (where uncertainty estimates on an untrained model are meaningless!): run `k-Medoids` / `TypiClust` density-weighted clustering over frozen SSL (`DINOv2` / embedding) features first!

## 3. Closed-Loop Scientific & Hyperparameter Optimal Experiment Design (`BO`)
- For continuous/combinatorial search spaces (materials discovery, protein mutations, compiler/kernel tuning), fit a calibrated surrogate (**Gaussian Process `Matérn-5/2`** for $d \le 20$ or **Deep Ensemble / `PFN` Surrogate** for high-$d$ structured inputs) and maximize **Log-Expected Improvement (`LogEI` — numerically stable even when improvement $< 10^{-30}$ where standard `EI` vanishes to `0.0`!)** or **`qEHVI`** (multi-objective Pareto hypervolume) over batch candidates!

## 4. Verification
- Always plot the **Learning Curve (`Test Metric` vs `Cumulative Queried Labels N`)** against a **Stratified Random Sampling baseline** across $\ge 3$ seeds (retraining from clean $\theta_0$ or warm-starting with `Shrink-and-Perturb` so early tiny rounds don't lock weights into poor basins!).

## Related skills
- `data-centric-and-calibration-performance` — `Temperature Scaling` so uncertainty scores aren't distorted by miscalibration.
- `computational-science-and-simulation` — closed-loop in-silico simulation oracles for scientific experiment design.
