---
name: data-centric-and-calibration-performance
description: Improve model accuracy, sample efficiency, and reliability via Data-Centric AI (Confident Learning label-noise removal, SemDeDup, Rho-1 Excess-Loss Token Selection, Verified Synthetic Data & Difficulty Curriculum), Probability Calibration (Temperature Scaling, ECE), Threshold Optimization, and Heterogeneous Ensembling.
triggers: [data-centric, confident learning, label noise, semdedup, rho-1, selective language modeling, curriculum learning, probability calibration, temperature scaling, expected calibration error, ece, platt scaling, isotonic regression, model ensembling, stacking]
aliases: [data-centric-ai, rho1-token-selection, probability-calibration, temperature-calibration, model-ensembling, curriculum-learning]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[data-pruning|rho1|synthetic-curriculum|calibration|ensembling]"
---

# Data-Centric Quality, Curriculum, Calibration & Ensembling Playbook

When model architecture tweaks yield $< 0.5\%$ gain, **data signal density, label hygiene, post-hoc calibration, and heterogeneous ensembling** routinely deliver **$+3\text{–}15\%$ real-world performance gains** with zero inference architecture bloat.

## 1. High-Signal Data Pruning, Denoising & Token-Level Selection (`Rho-1`)
1. **Audit & Fix Noisy Ground-Truth Labels (`Confident Learning`)**:
   - Compute **out-of-fold cross-validated predicted probabilities** across the training set; flag samples where `given_label` has tiny model probability while another class has $> 0.90$ confidence! Real benchmarks and production datasets routinely contain $3\text{–}10\%$ mislabeled targets — removing or re-verifying the top $5\%$ highest-loss suspect errors outperforms doubling model size.
2. **Semantic Deduplication (`SemDeDup`) + Quality Classifier Filtering**:
   - Exact/MinHash deduplication misses near-duplicate templated boilerplate. Embed chunks with a fast encoder, cluster via $k$-means/FAISS, and drop cosine neighbors $> 0.92$ (retaining medium-hardness clusterdiverse points) so gradients aren't dominated by repetitive web/log templates.
3. **`Rho-1` Selective Language Modeling (Token-Level Excess-Loss Masking — $2\text{–}5\times$ Faster Convergence!)**:
   - Not all tokens in a clean document are worth training on: boilerplate glue tokens are already solved, while noisy random IDs/UUIDs are unlearnable!
   - Score tokens with a small clean **reference model**: $\Delta \mathcal{L}(x_t) = \mathcal{L}_{\text{base}}(x_t) - \mathcal{L}_{\text{ref}}(x_t)$ (**Excess Loss** = *learnable but not yet learned!*), and compute backprop loss **only on the top-$k\%$ ($50\text{–}70\%$) highest excess-loss tokens**!

## 2. Verified Synthetic Data Flywheels & Difficulty-Adaptive Curriculum
- **Frontier-Targeted Synthetic Generation**: Mine actual validation/production failure clusters, synthesize diverse new problems conditioned on distinct **personas / domain seeds / AST structures** (prevents mode collapse where an LLM generates the same 10 textbook examples!), and **gate every synthetic label through an executable verifier, solver, or multi-judge consensus**.
- **Pass-Rate Difficulty Filtering**: Score candidate problems with $N=8$ rollouts of the current student: drop `8/8` trivial problems (waste compute) and unverified `0/8` broken/ambiguous prompts, focusing training epochs on the **`1/8 – 5/8` ZPD (Zone of Proximal Development) frontier**!

## 3. Probability Calibration & Decision-Threshold Optimization
Modern deep networks (especially after multi-epoch SFT, focal loss, or imbalance) are **severely overconfident** ($p_{\text{pred}} = 0.98$ when empirical accuracy is $0.71$), breaking confidence abstention, cascading routers, and expected-value ranking!
- **Post-Hoc `Temperature Scaling` (Zero Accuracy Loss, Massive `ECE` Drop)**:
  - Freeze all model weights; optimize a **single scalar $T > 0$** (`z_cal = logits / T`, typically $T \in [1.2, 2.5]$) via L-BFGS minimizing NLL on a held-out calibration split (`1,000–5,000` samples). Preserves exact `argmax` top-1 rank while slashing **Expected Calibration Error (`ECE`)** and **Brier Score**!
  - For binary / tabular scorers, compare **Platt Scaling** (2-param logistic on log-odds) vs **Isotonic Regression** (non-parametric monotonic piecewise step — use Isotonic **only** when calibration set has $\ge 2,000+$ samples, or it overfits!).
- **Metric-Aligned Threshold & Loss Tuning**:
  - `0.5` is almost **never** the optimal binary decision threshold under class imbalance or asymmetric FP/FN business costs! Sweep threshold $\tau^*$ on out-of-fold calibrated probabilities to maximize target `F_β`, `PR-AUC`, or utility matrix (and prefer **Logit-Adjusted Cross-Entropy** $z_y + \tau \log \pi_y$ over naive oversampling to avoid probability miscalibration).

## 4. Heterogeneous Model Ensembling & Cascade Distillation
- Averaging 5 seeds of the *exact same* architecture yields modest gain; ensembling **structurally diverse model families** (e.g., **`LightGBM` + `CatBoost` + `RealMLP/TabNet`** on tabular, or **`DeBERTa Cross-Encoder` + `Bi-Encoder` + `BM25`** via out-of-fold Ridge/Logistic **Stacking** in log-odds space) consistently wins accuracy benchmarks — which can then be distilled back into a single fast deployment student!

## 5. Verification
- Measure **Reliability Diagrams + `ECE` (15-bin) + `Brier Score`** before and after calibration on an untouched test split (never evaluate calibration on the split used to fit $T$!), and verify strict group/temporal split isolation (`GroupKFold` / time-cutoff) so data-centric gains are never leakage illusions.

## Related skills
- `dataset-curation`, `data-deduplication`, `data-contamination`, `synthetic-data` — data pipeline primitives.
- `llm-routing-caching-and-cost-optimization` — using calibrated confidence scores to route easy queries to small models and hard queries to frontier models.
