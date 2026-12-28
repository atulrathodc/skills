---
name: computational-science-and-simulation
description: Verify scientific hypotheses, physical scaling laws, chemical/biological models, and mathematical conjectures through reproducible numerical simulations and symbolic/statistical checks.
aliases: [scientific-simulation, numerical-verification, in-silico-experiment]
triggers: [simulate hypothesis, numerical check, dimensional analysis, monte carlo, differential equation, in silico, verify equation]
allowed-tools: Bash, Read, Write, Edit, scientific_search, scientific_paper
---

# Computational Science & In-Silico Verification Playbook

## 1. Dimensional, Limiting-Case & Conservation Checks
- Before trusting or proposing any analytical relation, verify dimensional homogeneity, asymptotic limits ($x \to 0$, $x \to \infty$), and conservation laws (mass/charge/energy/probability normalization).

## 2. Reproducible In-Silico Verification
- Write self-contained verification scripts (under `_temp/` for scratch checks or inside the user's workspace when deliverables are requested) with fixed random seeds, analytical benchmark comparisons, parameter sweeps, and explicit numerical tolerances.
- Report exact observed outputs, convergence behavior, and failure regimes honestly — never extrapolate beyond the simulated regime without stating the assumption.
