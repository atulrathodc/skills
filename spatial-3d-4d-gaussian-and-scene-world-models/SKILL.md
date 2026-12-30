---
name: spatial-3d-4d-gaussian-and-scene-world-models
description: Build persistent 3D and dynamic 4D Geometric World Models with true object permanence using 3D/4D Gaussian Splatting (4DGS, Deformable-3DGS, PhysGaussian), Streaming Feed-Forward 3D Pointmap Memory (DUSt3R, CUT3R, Spann3R), and 3D-Grounded Video World Simulators.
triggers: [4d gaussian splatting, 4dgs, dynamic 3dgs, physgaussian, persistent 3d world model, dust3r, mast3r, cut3r, spann3r, 3d pointmap, object permanence, navigable 3d world, dynamic scene reconstruction]
aliases: [4d-gaussian-world-model, persistent-3d-world-model, dust3r-cut3r, dynamic-gaussian-splatting, object-permanence-3d]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[4dgs-dynamic|cut3r-pointmap|physgaussian|3d-video-hybrid]"
---

# Persistent 3D/4D Gaussian Splatting & Streaming Pointmap World Models Playbook

Use this skill when a world model must enforce **strict 3D geometric consistency, free-viewpoint $100+$ FPS rendering, metric depth/collision geometry, and permanent 3D object persistence** across $360^\circ$ camera rotations and multi-room exploration.

## 1. Dynamic 4D Gaussian Splatting World Models (`4DGS` / `Deformable-3DGS` / `CAT4D`)
Represent the world explicitly as $N$ canonical anisotropic 3D Gaussians $\mathcal{G}_0 = \{(\boldsymbol{\mu}_i \in \mathbb{R}^3,\; \mathbf{q}_i \in \mathbb{H},\; \mathbf{s}_i \in \mathbb{R}^3_+,\; \alpha_i \in (0, 1),\; \mathbf{c}_i)\}_{i=1}^N$ warped by a continuous spatiotemporal deformation/dynamics field $\mathcal{D}_\theta(\boldsymbol{\mu}_i, t, a_t)$:
1. **$SE(3)$ Local-Rigidity & Isometric Regularization (Prevents "Gaussian Soup" Drift!)**:
   - Unconstrained per-Gaussian $(\Delta \boldsymbol{\mu}_i, \Delta \mathbf{q}_i)$ overfits observed camera rays while exploding into floating needle artifacts from novel viewpoints!
   - **Enforce As-Rigid-As-Possible (`ARAP`) k-NN Graph Losses**: For every Gaussian $i$ and its $k=16$ canonical spatial neighbors $j \in \mathcal{N}(i)$ (weighted by $w_{ij} = \exp(-\|\boldsymbol{\mu}_i^0 - \boldsymbol{\mu}_j^0\|^2 / 2\sigma^2)$):
     $$\mathcal{L}_{\text{isometry}} = \sum_{i, j \in \mathcal{N}(i)} w_{ij} \Big| \|\boldsymbol{\mu}_i^t - \boldsymbol{\mu}_j^t\|_2 - \|\boldsymbol{\mu}_i^0 - \boldsymbol{\mu}_j^0\|_2 \Big|, \quad \mathcal{L}_{\text{rigid}} = \sum_{i,j} w_{ij} \big\| R(\mathbf{q}_i^t)(\boldsymbol{\mu}_j^0 - \boldsymbol{\mu}_i^0) - (\boldsymbol{\mu}_j^t - \boldsymbol{\mu}_i^t) \big\|_2$$
   - Parameterize scales via $\exp(\tilde{\mathbf{s}}_i)$ (clamping max aspect ratio $\max(\mathbf{s}_i)/\min(\mathbf{s}_i) \le 10$ to eliminate spiky sliver needles!) and normalize quaternions $\mathbf{q}_i / \|\mathbf{q}_i\|_2$ after every update.
2. **Continuum Mechanics on Gaussians (`PhysGaussian` — Zero Training Needed for Elastic/Granular Sim!)**:
   - Treat 3D Gaussian centers $\boldsymbol{\mu}_i$ directly as **Material Point Method (`MPM`) Lagrangian particles** carrying mass, velocity, and deformation gradient $\mathbf{F}_i$: step elastoplastic physics on a background Eulerian grid, and covary Gaussian covariance $\Sigma_i^t = \mathbf{F}_i \Sigma_i^0 \mathbf{F}_i^T$ directly from continuum strain!

## 2. Feed-Forward Streaming 3D Spatial Memory (`DUSt3R` $\to$ `Spann3R` / `CUT3R`)
Classical SLAM / COLMAP bundle adjustment crashes on textureless walls, dynamic objects, or zero-parallax rotations. **Pointmap Foundation World Models** regress dense 3D coordinates $\mathbf{X} \in \mathbb{R}^{H \times W \times 3}$ directly from uncalibrated RGB frames in `< 30 ms`:
- **`CUT3R` / `Spann3R` Recurrent Persistent 3D State**:
  - Maintain a compact **Recurrent Spatial State Token Bank** $S_t \in \mathbb{R}^{M \times d}$ summarizing the entire visited 3D world in a canonical reference frame!
  - As each new observation $I_t$ arrives (or when queried with a **virtual future target camera ray-map** $\mathbf{P}_{\text{virtual}}$!), cross-attend between frame tokens and persistent state $S_t$ to simultaneously: (a) output metric 3D pointmap + camera pose $T_t \in SE(3)$, (b) update $S_t \to S_{t+1}$ online in $O(1)$ compute per frame, and (c) hallucinate/predict unobserved 3D geometry behind occlusions!
- **Confidence-Weighted Scale-Invariant Regression**: Always output per-pixel confidence $C_i > 1$ (`1 + exp(c_i)`) minimizing $C_i \|\hat{\mathbf{X}}_i / \bar{z} - \mathbf{X}_i^* / \bar{z}^*\|_2 - \alpha \log C_i$ so sky/dynamic outliers automatically downweight without corrupting metric room geometry!

## 3. Hybrid 3D-Scaffolded Video World Models (Best of Both Worlds!)
- Pure 3DGS lacks rich generative imagination for newly entered rooms; pure 2D video diffusion forgets old rooms.
- **Hybrid Loop (`WonderWorld` / `Gen3C` Pattern)**: Maintain an explicit online 3D Gaussian / Surfel point cloud cache; for any new camera action $T_{t+1}$, **rasterize the partial 3D cache + occlusion mask** from $T_{t+1}$ in `< 2 ms`, and feed `(rendered_RGB, depth, visibility_mask)` into a Video Diffusion World Model to **inpaint only disoccluded / dynamic regions** while locking known 3D geometry at $100\%$ permanence, lifting newly generated pixels back into the 3D cache via metric depth!

## 4. Verification
- **360° Pan & Room-Revisit Test**: Rotate camera $0^\circ \to 90^\circ \to 180^\circ \to 270^\circ \to 360^\circ$ (or walk out and back in) — assert `PSNR > 28 dB` / `LPIPS < 0.08` between frame $0$ and frame $T_{360^\circ}$ and verify zero needle-splat aspect-ratio blowups from off-axis viewpoints.

## Related skills
- `interactive-video-diffusion-world-models` — `Plücker` camera conditioning for 3D-cache-guided video diffusion.
- `three-coder-webgl-pipeline` — rendering `.ply` / `.splat` 3D scenes interactively in WebGL/WebGPU.
