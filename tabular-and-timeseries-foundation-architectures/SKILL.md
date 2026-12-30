---
name: tabular-and-timeseries-foundation-architectures
description: Build, pretrain, and deploy In-Context Tabular Foundation Models (TabPFN-v2 2-way row/column attention on synthetic SCM priors), Modern Tabular Deep Learning (TabM BatchEnsemble + Periodic PLR numerical embeddings), and Time-Series Foundation Models (PatchTST, Chronos, Moirai, TimesFM with RevIN & quantile/Student-t heads).
triggers: [tabpfn, tabular foundation model, tabicl, tabm, realmlp, plr numerical embeddings, time series foundation model, patchtst, chronos, moirai, timesfm, revin, reversible instance normalization, probabilistic forecasting]
aliases: [tabpfn-architecture, timeseries-foundation-models, patchtst-chronos, tabm-plr, revin-forecasting]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[tabpfn-icf|tabm-plr|timeseries-patchtst|chronos]"
---

# Tabular (`TabPFN-v2`, `TabM`) & Time-Series (`PatchTST`, `Chronos`, `Moirai`) Architectures Playbook

Use this skill when designing or training foundation models and state-of-the-art neural architectures for **structured tabular datasets** and **multivariate / zero-shot time-series forecasting**.

## 1. In-Context Tabular Foundation Models (`TabPFN-v2` / `TabICL`)
`TabPFN-v2` performs **Bayesian Posterior Predictive Inference in a single Transformer forward pass** ($D_{\text{train}} \cup X_{\text{test}} \mapsto p(y_{\text{test}} \mid X_{\text{test}}, D_{\text{train}})$) with **zero gradient updates at deployment**, outperforming tuned `XGBoost`/`CatBoost` on datasets up to $10\text{K}–50\text{K}$ rows:
1. **2-Way Alternating Cell-Level Attention Architecture**:
   - Represent the table as a 3D cell tensor $H \in \mathbb{R}^{N_{\text{rows}} \times F_{\text{cols}} \times d}$ (grouping $k$ features per cell + encoding `NaN` missingness indicator bit + adding random feature-ID orthogonal vectors to break column symmetry while staying **permutation-equivariant across columns**!). Inject ground-truth target $y_{\text{train}}$ embeddings **only** into rows $1..N_{\text{train}}$.
   - Each block alternates:
     1. **Inter-Feature Attention (per row, across $F$ columns)**: Every feature cell in row $i$ attends to all other features in row $i$.
     2. **Inter-Row Attention (per column, split Train vs Test mask!)**: Training rows $1..N_{\text{train}}$ attend bidirectionally to **training rows only**; Test rows $N_{\text{train}}+1..N$ **cross-attend strictly to training rows $1..N_{\text{train}}$** (guarantees zero test-set leakage, $O(N_{\text{train}}^2 + N_{\text{test}} N_{\text{train}})$ complexity, and allows caching training-row KV states to score millions of test rows!).
2. **Prior-Data Fitted Pre-Training (`Synthetic SCM` Generator)**:
   - Pretrain entirely offline on millions of procedurally generated **Structural Causal Models (`SCMs`)** (random DAGs with nonlinear MLP/tree/discretized edge mechanisms, heavy-tailed noise, missing-at-random masks, outliers, and warped monotonic transforms) minimizing Cross-Entropy on `y_test` (using piecewise Riemann-bar / quantized bucket distribution heads for continuous regression!).

## 2. Gradient-Trained Modern Tabular DL (`TabM` + `PLR` Numerical Embeddings)
When training a compact dedicated neural model directly on a large tabular dataset ($100\text{K}–10\text{M}$ rows):
- **Never feed raw normalized scalar floats $x_j \in \mathbb{R}$ directly into `Linear -> ReLU`!** Append **Piecewise-Linear (`PLE`) or Periodic (`PLR`: $\operatorname{ReLU}(\operatorname{Linear}([\cos(2\pi c_k x_j), \sin(2\pi c_k x_j)]))$ with $\sigma_c$ log-uniformly initialized)** per-feature numerical embeddings so axis-aligned decision thresholds (where GBDTs excel!) become linearly separable at layer 1!
- **`TabM` (`BatchEnsemble` Rank-1 Multi-Head MLP)**: Share bulk $W \in \mathbb{R}^{d_{\text{out}} \times d_{\text{in}}}$ across $K = 16$ implicit ensemble members via cheap per-member multiplicative vectors $(r_k \odot x) W^T \odot s_k + b_k$ — trains $16$ diverse ensemble predictors in **one single batched GEMM** at $< 1.2\times$ single-MLP cost!

## 3. Time-Series Foundation Architectures (`PatchTST`, `TimesFM`, `Moirai`, `Chronos`)
1. **Mandatory `RevIN` (Reversible Instance Normalization — Without This, Zero-Shot Fails!)**:
   - Real time series span `0.001` CPU ratios to `1e9` revenue dollars with non-stationary level shifts. Compute per-series per-window `(mean_t, std_t)` over the **observed lookback window only** (guarding `std + 1e-5`), normalize before patching, and **invert `pred * std_t + mean_t` on the forecast distribution**!
2. **Time-Patching + Any-Variate Attention & Probabilistic Heads**:
   - Group $P = 16\text{–}32$ consecutive timestamps into 1 patch token (reduces sequence length $16\times$ and gives local slope/seasonality semantics — single timestamps carry zero local derivative!).
   - **Channel-Independent (`PatchTST` / `TimesFM` / `Chronos`)** avoids overfitting spurious cross-variate correlations on small series; **`Moirai` Any-Variate Attention** flattens $C$ variates $\times N$ patches using a binary **`same_variate_id` relative attention bias** so 1 model handles any $C \in [1, 100]$ dynamically!
   - **Never train foundation forecasters on point MSE alone**: output **Multi-Quantile Pinball Loss** ($q \in \{0.1, 0.2, \dots, 0.9\}$), **Mixture of Student-$t$ / Negative-Binomial likelihoods** (handles heavy-tailed spikes & count zeros!), or mean-scaled discrete bin Cross-Entropy (`Chronos`).

## 4. Verification
- **Tabular**:Assert test-row predictions in `TabPFN` are **100% invariant** to permuting columns, permuting training rows, or appending other dummy test rows to the batch (proves zero test-to-test attention leak!).
- **Time-Series**: Enforce strict **rolling-origin causal backtesting** (zero future timestamp scaler fit!) and benchmark against `SeasonalNaive` + `AutoETS` / `CatBoost-Lag` baselines on `MASE` and `CRPS` / `WQL` probabilistic quantile scores.

## Related skills
- `data-centric-and-calibration-performance` — `Stacking` `TabM`/`TabPFN` with `LightGBM`/`CatBoost` + out-of-fold calibration.
