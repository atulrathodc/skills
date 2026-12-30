---
name: spatial-vision-and-graph-attention
description: Implement 2D/3D spatial vision, video, and graph attention mechanisms (Swin Windowed & Shifted-Window Attention, Multi-Scale Deformable Attention, Factorized Axial / 3D Spatiotemporal Attention, Graph GATv2 & Graphormer).
triggers: [swin, shifted window attention, window attention, deformable attention, multi-scale deformable attention, axial attention, spatiotemporal attention, graph attention, gat, gatv2, graphormer]
aliases: [swin-attention, deformable-attention, axial-attention, graph-attention, gatv2, vision-attention]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[swin|deformable|axial|gatv2]"
---

# Spatial Vision, 3D Video & Graph Attention Playbook

Use this skill for dense high-resolution 2D/3D computer vision backbones (`Swin v1/v2`, `SAM-2` windowed ViT, `Deformable DETR`/`Mask2Former`/`BEVFormer`), video transformers (`Axial` / `Divided Space-Time`), and non-Euclidean graph neural networks (`GATv2`, `Graphormer`).

## 1. Windowed & Shifted-Window Self-Attention (`Swin v1 / v2`)
Dense self-attention over $H \times W$ pixels scales as $O((H W)^2)$ (impossible at $1024 \times 1024$). Partition into $M \times M$ windows ($M = 7, 8, 16$) for $O(M^2 \cdot H W)$ linear scaling:
1. **Cyclic Shift + Sub-Window Region Masking Bug**:
   - Shifting feature maps via `torch.roll(x, shifts=(-M//2, -M//2), dims=(1, 2))` wraps top-row pixels onto the bottom row and left-column pixels onto the right column!
   - **NEVER run unmasked window attention after `torch.roll`!** Precompute a `[num_windows, M*M, M*M]` region ID mask (assigning distinct IDs `0..8` to the $3 \times 3$ border/interior regions before rolling/partitioning) and add `-100.0` wherever `region_id[i] != region_id[j]`, then reverse-roll by `(+M//2, +M//2)` after attention!
   - Pad `H, W` (`F.pad` on right/bottom only) when `(H % M != 0) or (W % M != 0)` before window partition, and slice `[:H, :W]` immediately after reverse-roll.
2. **`Swin-v2` Scaling**: Replace raw dot-product with **Scaled Cosine Attention** $\frac{\cos(q_i, k_j)}{\tau} + B(\Delta x, \Delta y)$ (learnable per-head $\tau > 0.01$ clamped via `log_tau`) + log-spaced continuous MLP relative-position bias so models pretrained at $256^2$ transfer smoothly to $1024^2+$ windows.

## 2. Multi-Scale Deformable Attention (`Deformable DETR` / `Mask2Former` / `BEV`)
Eliminates dense key-query dot products entirely across multi-scale feature pyramids $\{X^l\}_{l=1}^L$ ($O(N_q \cdot M \cdot L \cdot K)$ with $K = 4$ sampled points per head/level):
$$\operatorname{MSDeformAttn}(z_q, \hat{p}_q, \{X^l\}) = \sum_{m=1}^M W_m \left[ \sum_{l=1}^L \sum_{k=1}^K A_{mlqk} \cdot W'_m X^l\!\left(\phi_l(\hat{p}_q) + \Delta p_{mlqk}\right) \right]$$
- **Critical Initialization Rules (Model Diverges Without All Three!)**:
  1. Initialize `sampling_offsets.weight.zero_()` and set **`sampling_offsets.bias`** to a polar radial grid (`8` compass directions $(\cos\theta_m, \sin\theta_m)$ scaled by $1..K$) so heads sample diverse local receptive neighborhoods at step 0 instead of collapsing onto $(0, 0)$!
  2. Initialize `attention_weights.weight.zero_()` and `attention_weights.bias.zero_()` (uniform $1/(L K)$ weights at step 0).
  3. Normalize reference points $\hat{p}_q \in [0, 1]^2$ and scale $\Delta p$ by `[1 / W_l, 1 / H_l]` per pyramid level before `F.grid_sample(..., align_corners=False)` (or fused `MultiScaleDeformableAttnFunction` CUDA kernel).

## 3. 3D Video Factorized / Axial Attention
- When full 3D spatiotemporal attention $O((T H W)^2)$ exceeds VRAM, factorize cleanly as **Spatial Attention** (`[B*T, H*W, D]`) $\to$ **Temporal Attention** (`[B*H*W, T, D]`) (or 3D window blocks `[T_w, H_w, W_w]`), zero-initializing the temporal residual projection (`adaLN-Zero` / zero-gate) when inflating a pretrained 2D image backbone into a 3D video model!

## 4. Graph Attention (`GATv2` over Sparse Edge Lists — Never `GATv1` Dense Matrices!)
- **Always prefer `GATv2` over original `GAT`**:
  - Original `GAT` computes $\mathbf{a}^T \operatorname{LeakyReLU}(W h_i \| W h_j) = \operatorname{LeakyReLU}(\dots)$ where linear $W$ and $\mathbf{a}$ collapse when unconditioned, forcing **static** neighbor ranking (every query node $i$ ranks neighbors $j$ in the exact same order!).
  - **`GATv2`** applies `W` *after* combining $i$ and $j$: $e_{ij} = \mathbf{a}^T \operatorname{LeakyReLU}(W_l h_i + W_r h_j)$ — achieving true **dynamic** query-conditioned graph attention at identical cost!
- **Sparse Scatter-Softmax Implementation (`edge_index [2, E]`)**:
  - Never allocate a dense $[V, V]$ adjacency mask ($V = 100\text{K}$ nodes = 40 GB!). Compute `e` on `E` edges (plus self-loops `(i, i)`!), subtract per-destination-node scatter-max `m_i = scatter_reduce(e, dst, reduce="amax")`, exponentiate `exp(e - m[dst])`, divide by `scatter_add(exp_e, dst)[dst] + 1e-12`, and aggregate `scatter_add(alpha * v[src], dst)`.

## 5. Verification
- For `Swin`: test non-divisible input resolution `(H=53, W=67, window_size=8)` and verify pixels at `(0, 0)` have **zero** gradient coupling to `(H-1, W-1)` in a single shifted-window layer!
- For `GATv2`: verify edge weights per destination node sum to `1.0 ± 1e-5` and isolated nodes (with self-loops) produce zero `NaN`s.

## Related skills
- `positional-attention-encodings` — 2D/3D spatial `mRoPE` and continuous relative position biases.
- `cross-multimodal-and-diffusion-attention` — 2D/3D `MMDiT` joint video/image diffusion blocks.
