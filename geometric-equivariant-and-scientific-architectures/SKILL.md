---
name: geometric-equivariant-and-scientific-architectures
description: Architect and train 3D E(3)/SE(3)-Equivariant Neural Networks (EGNN, PaiNN, MACE, EquiformerV2), AlphaFold-3 style Pairformer + SE(3)-Augmented Diffusion, Energy-Conserving Molecular Force Fields, and Resolution-Invariant PDE Neural Operators (FNO, GINO, UPT).
triggers: [equivariant neural network, e3nn, se3 equivariant, egnn, mace, equiformer, pairformer, molecular force field, interatomic potential, fourier neural operator, fno, deeponet, neural operator, scientific foundation model]
aliases: [equivariant-gnn, se3-architecture, fourier-neural-operator, fno-deeponet, molecular-force-field-training]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[egnn|mace-forcefield|af3-pairformer|fno-pde]"
---

# 3D Geometric Equivariant, Biomolecular & PDE Neural Operator Training Playbook

Use this skill when building models over 3D atomic coordinates, crystals, proteins, meshes, CFD/weather fluid fields, or partial differential equations where physical symmetries, conservation laws, and resolution invariance govern generalization.

## 1. 3D $E(3)$ / $SE(3)$ Equivariance vs Data-Augmented `DiT` (`MACE` vs `AlphaFold-3` Design Choice)
1. **Strict Geometric Equivariance (`EGNN`, `PaiNN`, `MACE`, `EquiformerV2`) — Best for Force Fields & Small-to-Medium Physical Data**:
   - Rotating input coordinates $\mathbf{r}_i \mapsto R \mathbf{r}_i + \mathbf{t}$ ($R \in SO(3)$) **must** leave scalar potential energy $E$ strictly invariant ($E(R\mathbf{r}) = E(\mathbf{r})$) and rotate 3D vectors/forces identically ($\mathbf{F}(R\mathbf{r}) = R \mathbf{F}(\mathbf{r})$).
   - **`EGNN` / `PaiNN` ($L=1$ Scalar-Vector)**: Fast $O(E \cdot d)$ message passing updating invariant scalars $s_i$ via pairwise distances $\|\mathbf{r}_i - \mathbf{r}_j\|$ and equivariant vectors $\mathbf{v}_i$ via radial-scaled relative displacements $(\mathbf{r}_i - \mathbf{r}_j)\phi(s_i, s_j, d_{ij})$ — **never apply standard elementwise `ReLU` or `LayerNorm` directly to 3D vector channels $\mathbf{v}_i$** (breaks rotational equivariance! Gate vectors only via scalar norm: $\mathbf{v}_i \cdot \sigma(\text{MLP}(\|\mathbf{v}_i\|_2, s_i))$!).
   - **Higher-Order Spherical Harmonics (`MACE` / `EquiformerV2`, $L_{\max} = 2\text{–}3$)**: Captures many-body angular bond torsion interactions in 2 message-passing hops via Clebsch-Gordan / `SO(2)` linear tensor products + Bessel radial basis with smooth polynomial cutoff envelope $f_{\text{cut}}(r_{ij} / r_{\max})$ (**mandatory $C^2$-smooth cutoff to `0` at $r_{\max}$**, or atoms crossing the neighbor radius cutoff cause discontinuous energy jumps!).
2. **Conservative Forces via Autograd (MANDATORY for Molecular Dynamics!)**:
   - **Default Physical Rule**: Predict scalar total energy $E = \sum_i E_i$ and compute forces via **reverse-mode autograd**: $\mathbf{F}_i = -\frac{\partial E}{\partial \mathbf{r}_i}$ (`create_graph=True` during training to minimize $\lambda_E |E - E^*|^2 + \lambda_F \|\mathbf{F} - \mathbf{F}^*\|_2^2$, typically $\lambda_F \approx 50\text{–}100 \gg \lambda_E$!). Direct non-conservative force heads have non-zero curl ($\nabla \times \mathbf{F} \ne \mathbf{0}$), injecting unbounded free energy until MD trajectories explode!
3. **Scalable $SE(3)$-Augmented Non-Equivariant `DiT` (`AlphaFold-3` / `MatterGen` Paradigm)**:
   - When scaling generative 3D structure diffusion to massive datasets, expensive spherical-harmonic tensor products bottleneck Tensor Cores: instead, combine an invariant **Pairformer** trunk (triangle multiplicative updates on pair matrix $z_{ij}$) with a **fast standard `adaLN-Zero` Atom Diffusion Transformer** trained with **fresh random 3D uniform $SO(3)$ rotation + translation centering applied to every sample at every denoising step**!

## 2. Resolution-Invariant PDE Neural Operators (`FNO`, `GINO`, `UPT`)
Standard CNNs/ViTs overfit to a fixed pixel grid $\Delta x$; **Neural Operators** learn mappings between continuous function spaces $u_0(x) \mapsto u_T(x)$:
- **`FNO` (Fourier Neural Operator) Spectral Layer**:
  $$v_{l+1}(x) = \sigma\!\Big( W v_l(x) + \mathcal{F}^{-1}\!\big( R_l \cdot \mathcal{F}(v_l)\big)(x) \Big)$$
  - Compute real FFT (`torch.fft.rfftn`), **truncate to the lowest $k_{\max}$ Fourier modes** ($k_{\max} = 12\text{–}32$), multiply by complex mode weights $R_l \in \mathbb{C}^{k_{\max} \times c \times c}$, zero-pad back to target resolution, and `irfftn` + add pointwise linear bypass $W v_l(x)$ (restores sharp non-periodic boundary shocks!).
  - **Irregular 3D CAD / Airfoil Meshes (`GINO` / `UPT` Perceiver-Operator)**: Map unstructured 3D point clouds onto a uniform latent grid (or `M` Perceiver latent tokens) via radius-graph GNN / Cross-Attention, run `FNO` / `DiT` in latent space, and query arbitrary continuous output coordinates $(x, y, z)$ via Cross-Attention!
- **Training Loss**: Minimize **Relative $H^1$ Sobolev Loss** ($\frac{\|u - u^*\|_2}{\|u^*\|_2} + \beta \frac{\|\nabla u - \nabla u^*\|_2}{\|\nabla u^*\|_2}$) rather than raw MSE (raw MSE ignores small-amplitude high-vorticity turbulence modes!).

## 3. Verification
- **Exact Equivariance Unit Test**: Draw a random $3 \times 3$ orthogonal rotation $R \in SO(3)$ (`det(R) = +1`), assert `|E(X @ R.T) - E(X)| < 1e-5` and `max |F(X @ R.T) - F(X) @ R.T| < 1e-5` in FP32!
- **Zero-Shot Super-Resolution Test (`FNO`)**: Train on $64 \times 64$ PDE grids and verify relative $L_2$ error stays flat when evaluated zero-shot on $256 \times 256$ grids.

## Related skills
- `periodic-implicit-and-spiking-activations` — $C^\infty$ smooth activation requirement (`SiLU`/`GELU`, never `ReLU`!) whenever differentiating forces $-\nabla_{\mathbf{r}} E$ with `create_graph=True`.
- `computational-science-and-simulation` — conservation law & dimensional checks.
