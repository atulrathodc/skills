---
name: hypothesis-generation-and-falsification
description: Formulate mechanistic, Popperian falsifiable scientific hypotheses ($H_0$ vs $H_1$) from literature anomalies and test them via discriminating predictions and experiments.
aliases: [scientific-hypothesis, popperian-falsification, discovery-protocol]
triggers: [generate hypothesis, falsifiable hypothesis, scientific anomaly, contradiction in papers, experimental design, null hypothesis]
allowed-tools: scientific_search, scientific_paper, innovation_matrix, pdf_fetch, Bash, Read, Write
---

# Mechanistic Hypothesis Generation & Falsification Playbook

## 1. Anomaly & Contradiction Triangulation
- Hunt for reproducible discrepancies where Paper A observes effect $X$ under regime $R_1$ while Paper B observes $\neg X$ under regime $R_2$: identify the hidden control parameter (temperature, pH, dimensionality, regularization regime, tissue microenvironment, symmetry breaking) that reconciles both observations.

## 2. Strict Falsifiability Contract
Every proposed discovery hypothesis MUST state:
1. **Null Hypothesis ($H_0$)**: The exact baseline mechanism or zero-effect prediction under standard theory.
2. **Alternative Mechanistic Hypothesis ($H_1$)**: The specific causal variable, conservation/scaling law, or pathway interaction proposed.
3. **Discriminating Observable**: A measurable quantity (slope, phase boundary, IC50 shift, complexity exponent, spectral peak) where $H_0$ and $H_1$ diverge outside measurement noise.
4. **Kill Criterion**: The exact experimental or numerical outcome that immediately falsifies $H_1$.
