---
name: learnable-adaptive-and-spline-activations
description: Build and regularize learnable, parametric, rational, and Kolmogorov-Arnold Network (KAN) edge activations (PReLU, Swish-Beta, xIELU, Maxout, Pade PAU, B-Spline KAN, Chebyshev KAN, FastKAN RBF, FourierKAN, GR-KAN).
triggers: [prelu, xielu, learnable activation, parametric relu, maxout, pade activation, rational activation, kan, kolmogorov arnold, bspline activation, fastkan, chebykan, gr-kan]
aliases: [prelu, kan-activations, spline-activations, xielu, rational-activations, maxout]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[prelu|xielu|pau|kan|fastkan]"
---

# Learnable, Rational & Spline (KAN) Activations Playbook

Use this skill when activation shapes are learned during training — per-layer/per-channel parametric activations (`PReLU`, `Swish-β`, `xIELU`, `Maxout`), safe rational approximations (`PAU` / `GR-KAN`), and Kolmogorov-Arnold Network (`KAN`) basis-function layers.

## 1. Parametric & Rational Node Activations
- **`PReLU` ($\max(0, x) + a_c \min(0, x)$)**:
  - Initialize $a_c = 0.25$ (channel-wise `num_parameters=C` in ConvNets/Audio, or shared scalar `num_parameters=1` when overfitting is a risk).
  - **CRITICAL Optimizer Rule**: **Exclude all `PReLU.weight` (and any learnable activation scalars $\alpha, \beta$) from `weight_decay`!** Applying L2 weight decay drives $a_c \to 0$, silently degenerating `PReLU` back into plain `ReLU` (and in `Swish-β` drives $\beta \to 0$, collapsing `x * sigmoid(βx)` into a linear $0.5 x$ layer!).
- **`xIELU` (Expanded Integral of ELU — Trainable LLM Activation)**:
  $$f(x) = \begin{cases} \alpha_p x^2 + \beta x & x > 0 \\ \alpha_n \left(e^{\min(x, \epsilon)} - 1 - x\right) + \beta x & x \le 0 \end{cases}$$
  - Uses softplus-reparameterized per-layer scalars ($\alpha_p = \operatorname{softplus}(\hat{\alpha}_p)$, $\alpha_n = \beta + \operatorname{softplus}(\hat{\alpha}_n)$) so layers near the input can learn sharper nonlinear gating while deep layers learn near-linear residual pass-through. Implement via fused CUDA/Triton/Metal op so per-layer scalars add $< 1\%$ memory overhead.
- **Safe Rational / Padé Activation Units (`PAU` & `GR-KAN` Group-Rational)**:
  $$R(x) = \frac{P_m(x)}{1 + |Q_n(x)|} = \frac{\sum_{i=0}^m a_i x^i}{1 + \left|\sum_{j=1}^n b_j x^j\right|}$$
  - **Never use raw polynomial division $P(x)/(1 + Q(x))$**: real roots where $Q(x) = -1$ create vertical asymptote poles ($\pm\infty$ `NaN` explosions!). Always wrap the denominator in $1 + |Q(x)|$ (or $1 + Q(x)^2$) and evaluate polynomials with **Horner's method** (`a0 + x * (a1 + x * (a2 + ...))`) to prevent high-power $x^6$ FP16/BF16 overflow.
- **`Maxout` ($\max_{k=1..K} (x W_k + b_k)$)**: Universal piecewise-linear convex approximator immune to dead units (gradient always flows through the winning piece $k^*$), at $K\times$ linear parameter cost (typically $K=2$).

## 2. Kolmogorov-Arnold Networks (`KAN`) Edge Basis Activations
KANs replace fixed node activations with learnable univariate functions on edges: $\phi_{q,p}(x) = w_b \operatorname{SiLU}(x) + w_s \sum_{g=1}^{G} c_{q,p,g} B_g(x)$:
1. **Basis Selection for Speed vs Expressivity**:
   - **Cox–de Boor B-Splines (Original KAN)**: Exact local support & grid-refinement friendly, but recursive evaluation is branching/memory-heavy on GPUs ($O(G \cdot k \cdot d_{\text{in}} \cdot d_{\text{out}})$).
   - **FastKAN (Gaussian RBFs $\exp(-((x - \mu_g)/h)^2)$)**: Drop-in radial basis approximation to cubic B-splines using one broadcast + `exp` + single `Linear` GEMM — **3–5× faster** on GPU/Apple Silicon.
   - **ChebyKAN ($T_n(\tanh(x))$)** & **GR-KAN (Group-Shared Rational)**: Group-share basis coefficients across 8–16 channels (`GR-KAN` / `KAT` Kolmogorov-Arnold Transformer) so parameter count and throughput match standard MLPs.
2. **Grid Drift Guardrail (Why Naive KANs Stall)**:
   - B-splines and RBFs evaluate to **`0` (with zero gradient!) outside their fixed grid `[grid_min, grid_max]`** (typically `[-1, 1]` or `[-2, 2]`), and Chebyshev polynomials explode outside `[-1, 1]` unless wrapped in $\tanh(x)$.
   - Always normalize inputs before a KAN layer (`LayerNorm` / `RMSNorm` or `tanh` squash for ChebyKAN) **or** run periodic quantile-based `update_grid_from_samples(x)` (solving least-squares spline coefficients onto the new activation distribution).

## 3. Verification
- Verify optimizer parameter groups explicitly place all activation scalars/spline coefficients in `{"params": act_params, "weight_decay": 0.0}`.
- Check pole-freedom and boundary behavior over `x = linspace(-50, 50, 1001)` and assert non-zero basis support coverage (`in_grid_fraction > 0.98`) on live activations.

## Related skills
- `activation-functions-guide` — precision, Horner evaluation, and architecture selection.
- `computational-science-and-simulation` — symbolic regression and PDE discovery with KANs.
- `rectified-and-exponential-activations` — fixed `LeakyReLU`, `ReLU²`, and `ELU` baselines.
