---
name: neuro-symbolic-graph-and-retrieval-native-architectures
description: Architect and train Sparse Memory-Layer LLMs (UltraMem / Product-Key Memory PKM / RETRO), Hybrid Graph Transformers (GraphGPS with Random-Walk RWSE & SignNet), and End-to-End Differentiable Optimization & Logic Constraint Layers (KKT CvxpyLayers, Sinkhorn, Semantic Loss).
triggers: [memory layers, product key memory, pkm, ultramem, retro architecture, graphgps, graph transformer, rwse, random walk structural encoding, laplacian pe, differentiable optimization, cvxpylayers, sinkhorn layer, neuro-symbolic]
aliases: [product-key-memory, ultramem-architecture, graphgps-training, rwse-graph-transformer, differentiable-optimization-layers]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[ultramem-pkm|graphgps|diff-opt-kkt]"
---

# Sparse Memory-Layer (`UltraMem`), `GraphGPS` & Differentiable-Constraint Architectures

Use this skill when decoupling billion-fact parametric memory from FLOPs (`PKM` / `UltraMem`), building scalable molecular/relational Graph Transformers (`GraphGPS`), or embedding **guaranteed mathematical/logical constraints** inside differentiable neural layers.

## 1. Billion-Slot Sparse Memory Layers (`PKM`, `Memory+`, `UltraMem`)
MoE still pays full matrix-multiply FLOPs per activated expert ($d \times d_{\text{expert}}$). **Sparse Memory Layers** replace selected dense FFNs with **$M = 1\text{M}–16\text{M}$ tiny key-value vector slots** activating only top-$k = 32\text{–}64$ vectors per token (adding $10\times$ factual knowledge capacity at **$< 2\%$ FLOP overhead** and avoiding cross-node MoE token routing!):
1. **$O(\sqrt{M})$ Sub-Linear 2D Cartesian / Tucker Lookup (`PKM` $\to$ `UltraMem`)**:
   - Scanning $M = 10^6$ keys linearly costs $10^6 d$ FLOPs. Instead, split query $q \in \mathbb{R}^d$ into two half-queries $(q^{(1)}, q^{(2)})$ against **two tiny codebooks** $C^{(1)}, C^{(2)} \in \mathbb{R}^{\sqrt{M} \times d/2}$ ($\sqrt{M} = 1024$!).
   - **`UltraMem` Tucker-Decomposed Scoring Fix**: Vanilla `PKM` scores grid pair $(i, j)$ additively ($s_{ij} = q^{(1)}\cdot c^{(1)}_i + q^{(2)}\cdot c^{(2)}_j$), suffering rank-1 topological grid bottlenecks. `UltraMem` inserts a tiny learned $r \times r$ Tucker core matrix coupling row/col top-$m$ candidates before final Top-$k$ value bag lookup (`EmbeddingBag` weighted sum) + **virtual memory expansion**!
2. **Training Invariants That Prevent Dead-Memory Slot Collapse**:
   - Initialize Value table $V \in \mathbb{R}^{M \times d_v}$ with small std $\sigma \approx 1/\sqrt{k \cdot d}$ (or zero-init output linear), apply **`BatchNorm1d` (without affine!) or temperature-scaled `LayerNorm` on sub-key scores** during early warmup so all $\sqrt{M}$ row/col keys receive uniform traffic, and update sparse `EmbeddingBag` value rows with a **`5x–10x` higher learning rate (`SparseAdam` / high-LR SGD/AdamW with `weight_decay = 0` on unused rows!)** because each individual memory slot is touched sparse fractions of steps!

## 2. Hybrid Graph Transformers (`GraphGPS` = Local `MPNN` + Global Attention + `RWSE`)
Pure Message-Passing GNNs (`GCN`/`GIN`) suffer **over-smoothing** and **exponential over-squashing** across graph bottlenecks; pure full-attention Graph Transformers lose local inductive edge structure!
- **`GraphGPS` Parallel Block**: At every layer $l$, run **in parallel**:
  $$h_i^{(l+1)} = \operatorname{MLP}\!\Big( \operatorname{Norm}\big(h_i^{(l)} + \operatorname{LocalMPNN}(h^{(l)}, E, e_{ij})\big) + \operatorname{Norm}\big(h_i^{(l)} + \operatorname{GlobalAttn}(h^{(l)})\big) \Big)$$
  - Use edge-feature-aware `GINE` / `GatedGCN` for `LocalMPNN` and `FlashAttention` / `Performer` (masked by batch graph ID `cu_seqlens`!) for `GlobalAttn`.
- **CRITICAL Positional Encoding Rule (`RWSE` vs Laplacian Eigenvector Sign Ambiguity!)**:
  - Graph Laplacian eigenvectors $L v_k = \lambda_k v_k$ are non-unique: **$-v_k$ is an equally valid eigenvector** (and repeated eigenvalues have arbitrary $O(m)$ orthogonal rotations)! Feeding raw `eigh(L)` eigenvectors into a Transformer overfits training sign choices and **collapses at test time**!
  - **Fix**: Prepend **`RWSE` (Random-Walk Structural Encoding)**: diagonal return probabilities $[P_{ii}, (P^2)_{ii}, \dots, (P^{20})_{ii}]$ where $P = D^{-1} A$ (**100% deterministic, sign-invariant, and captures $k$-ring cycle topology**!), and if adding `LapPE`, either randomly flip eigenvector signs $\pm 1$ every step or pass through sign-invariant `SignNet` ($\rho(\phi(v_k) + \phi(-v_k))$)!

## 3. Differentiable Optimization & Hard-Constraint Layers (`KKT`, `Sinkhorn`)
When soft penalty losses ($\lambda \|\text{violation}\|^2$) cannot tolerate even $0.1\%$ constraint violation (portfolio/power-grid dispatch, combinatorial matching, collision-free robotics, physics conservation):
- **Implicit `KKT` Convex Optimization Layer (`CvxpyLayers` / `OptNet`)**: Embed $z^*(\theta) = \arg\min_{z \in \mathcal{C}(\theta)} f_\theta(z)$ as the layer forward pass; compute exact backward gradients $\frac{\partial z^*}{\partial \theta}$ in $O(1)$ solver calls by differentiating the **Karush–Kuhn–Tucker (`KKT`) optimality linear system** at $z^*$ (never unroll 100 interior-point iterations in autograd!). Add tiny Tikhonov damping $+\epsilon \|z\|_2^2$ ($\epsilon = 10^{-4}$) to strictly convexify LP objectives whose piecewise-constant solutions otherwise have zero/undefined Jacobians!
- **Log-Domain `Sinkhorn` Permutation / Matching Layer**: Project cost matrix $S / \tau$ onto the Birkhoff polytope of doubly-stochastic matrices via $T = 20\text{–}50$ alternating row/column `logsumexp` normalizations in **FP32** (never raw `exp` division!).

## 4. Verification
- **UltraMem/PKM**: Log unique memory slot coverage over 1,000 steps (target $> 85\%$ slots accessed, zero NaN sparse grads).
- **GraphGPS**: Permute node ordering $P X, P A P^T$ and negate random Laplacian eigenvectors — assert output predictions are **strictly invariant** (`atol=1e-5`).
- **Differentiable KKT Layer**: Run finite-difference `torch.autograd.gradcheck` in `float64` around active boundary constraints!

## Related skills
- `spatial-vision-and-graph-attention` — sparse scatter-softmax `GATv2` implementation.
- `structured-outputs-and-constrained-decoding` — discrete grammar constraints at LLM token-decoding time.
