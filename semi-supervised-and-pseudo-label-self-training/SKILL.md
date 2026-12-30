---
name: semi-supervised-and-pseudo-label-self-training
description: Bootstrap high-accuracy models from tiny labeled seeds and massive unlabeled pools via Noisy Student iterative self-training, Consistency-Regularized Pseudo-Labeling (FixMatch, FlexMatch, FreeMatch), Mean Teacher EMA, Distribution Alignment, and Multi-View Co-Training.
triggers: [semi-supervised learning, pseudo-labeling, pseudo labels, self-training, noisy student, fixmatch, flexmatch, freematch, mean teacher, co-training, consistency regularization, distribution alignment]
aliases: [noisy-student, fixmatch-freematch, pseudo-labeling, semi-supervised-learning, mean-teacher]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[noisy-student|fixmatch|freematch|co-training]"
---

# Semi-Supervised Pseudo-Labeling, `Noisy Student` & `FreeMatch` Self-Training Playbook

Use this skill when labeled data $D_L$ is scarce ($50\text{–}5,000$ examples) while unlabeled domain data $D_U$ is abundant ($100\text{K}–100\text{M}$ examples) across vision, speech ASR, NLP classifiers, NER, or tabular tasks.

## 1. Offline Iterative Self-Training (`Noisy Student` Paradigm)
Why naive self-training (predict labels on $D_U$ $\to$ retrain same model cleanly) plateaus after 1 round: without strong perturbation, the Student simply converges back to the Teacher's exact decision boundary!
- **Four Mandatory `Noisy Student` Rules**:
  1. **Clean Teacher $\to$ Noisy Student Asymmetry**: Run the Teacher in **clean `eval()` mode** (zero dropout, clean/multi-crop test-time augmentation) to generate calibrated **soft probability targets** (or temperature-sharpened targets) on $D_U$. Train the Student **from scratch** on $D_L \cup \hat{D}_U$ under **heavy input + model noise** (`RandAugment` / `SpecAugment` / back-translation + `Dropout` + `Stochastic Depth / DropPath`), forcing the Student to generalize smoothly across neighborhoods around Teacher predictions!
  2. **Equal-or-Larger Student Capacity**: Make generation $k+1$ Student **equal or $1.5\text{–}2\times$ wider/deeper** than generation $k$ Teacher so it has capacity to absorb $10\times$ more data without underfitting.
  3. **Confidence + Uncertainty Filtering**: Retain unlabeled samples where Teacher confidence exceeds threshold **and** MC-Dropout / ensemble variance is low; **balance class counts** (or sample inverse to pseudo-label class frequency) so majority classes don't swamp rare classes!
  4. **Never Contaminate Validation**: Hold out a 100% human-verified validation/test split untouched by pseudo-labeling across all outer generations ($2\text{–}4$ iterations usually saturate gains).

## 2. Online Single-Stage Consistency Self-Training (`FixMatch` $\to$ `FreeMatch`)
Combines confidence-filtered pseudo-labeling and augmentation consistency in **one single training run** (`batch = B_L labeled + μ * B_L unlabeled`, typically $\mu = 7$):
$$\mathcal{L}_u = \frac{1}{\mu B_L} \sum_{i=1}^{\mu B_L} \mathbb{1}\!\big(\max_c p_\theta(y \mid \alpha(u_i)) \ge \tau_c\big) \; \operatorname{CE}\!\Big(\hat{y}_i,\;\; p_\theta\big(y \mid \mathcal{A}(u_i)\big)\Big)$$
- **Weak (`α`) vs Strong (`𝒜`) View Asymmetry (`stop_gradient` on Weak View!)**:
  - Weak view $\alpha(u_i)$ (e.g., simple flip/crop or clean text) generates target $\hat{y}_i$ inside `torch.no_grad()`; Strong view $\mathcal{A}(u_i)$ (`RandAugment` + `Cutout`, feature dropout, or masked span corruption) receives the gradient!
- **Curing Fixed-Threshold ($\tau = 0.95$) Minority-Class Starvation (`FreeMatch` + `Distribution Alignment`)**:
  - Hard classes have max softmax scores $< 0.70$ early in training — a static $\tau = 0.95$ rejects **100% of minority-class unlabeled samples**, collapsing the model to majority classes!
  - **`Distribution Alignment` (`DA`)**: Before thresholding, normalize weak predictions by the running EMA ratio of prior class distribution to model marginal predictions: $\tilde{p} = \operatorname{Normalize}\!\big(p_w \cdot \frac{p_{\text{prior}}(y)}{\text{EMA}[\bar{p}_w(y)]}\big)$!
  - **`FreeMatch` Self-Adaptive Class Thresholds**: Set global threshold $\tau_t = \text{EMA}[\max_c p_w]$ and modulate per class $c$: $\tau_t(c) = \frac{\tilde{p}_t(c)}{\max_{c'} \tilde{p}_t(c')} \cdot \tau_t$ — admits informative minority pseudo-labels early and tightens automatically to $> 0.95$ as accuracy matures!

## 3. Orthogonal Multi-View `Co-Training` (Breaking Single-Model Confirmation Bias)
- Train two architecturally or feature-distinct models $f_1(x^{(1)}), f_2(x^{(2)})$ (e.g., Text Title/DOM view vs Visual Screenshot view; GBDT vs Neural MLP on tabular; Acoustic ASR vs Lexicon LM): Model 1's high-confidence predictions label training examples for Model 2 (where Model 2 is uncertain!) and vice versa — preventing either model from reinforcing its own blind spots.

## 4. Verification
- Log **Pseudo-Label Utilization Mask Rate** (overall & **per-class**!) and **True Impurity Rate** (evaluated secretly against ground-truth labels on a diagnostic unlabeled subset without feeding labels to training) — healthy runs reach $> 70\%$ mask utilization with $< 5\text{–}10\%$ pseudo-label error.

## Related skills
- `data-centric-and-calibration-performance` — `Temperature Scaling` so Teacher pseudo-label confidence thresholds reflect true probability.
