---
name: self-supervised-world-models-and-jepa-training
description: Design and train non-generative Self-Supervised Learning (SSL) backbones and Action-Conditioned Latent World Models (I-JEPA, V-JEPA 2, DINOv2 Sinkhorn+KoLeo, VICReg/SIGReg, and Latent Action Models LAM for robotics & video planning).
triggers: [jepa, i-jepa, v-jepa, world model, latent world model, dinov2, self-supervised learning, representation collapse, ema target encoder, tubelet masking, latent action model, vicreg]
aliases: [jepa-training, vjepa-world-model, dinov2-ssl, latent-world-models, non-contrastive-ssl]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[ijepa|vjepa-video|dinov2|action-world-model]"
---

# Self-Supervised `JEPA`, `DINOv2` & Action-Conditioned Latent World Models Playbook

Use this skill when pretraining visual, video, sensor, or physical world models from unlabeled images/video without text supervision — learning abstract semantic & physical dynamics in **latent space** rather than wasting capacity reconstructing pixel-level snow, leaves, or sensor noise.

## 1. `I-JEPA` & `V-JEPA 2` (Joint-Embedding Predictive Architecture)
Unlike `MAE` (which decodes raw pixels) or `SimCLR`/`CLIP` (which requires hand-crafted augmentations and huge negative batches), **`JEPA` predicts missing target *representations* directly in latent space**:
1. **Three-Network Asymmetric Topology**:
   - **Context ViT Encoder $E_\theta(x_{\text{ctx}})$**: Processes **only the visible unmasked patches/3D tubelets** ($\sim 10\text{–}25\%$ of video tokens — $4\text{–}10\times$ cheaper encoder forward pass because masked tokens are dropped completely!).
   - **Narrow Latent Predictor $P_\phi(z_{\text{ctx}}, m_{\text{pos}})$** ($6\text{–}12$ narrow ViT layers): Takes visible context embeddings concatenated with learnable `[MASK]` tokens carrying **target 2D/3D `RoPE` / positional embeddings** $m_{\text{pos}}$, outputting predicted target latents $\hat{z}_{\text{tgt}}$.
   - **EMA Target ViT Encoder $E_{\bar{\theta}}(x_{\text{full}})$ (`stop_gradient`!)**: Runs in `torch.no_grad()` on the **full unmasked image/video** *first*, then slices out the masked target positions $z_{\text{tgt}} = \operatorname{LayerNorm}(E_{\bar{\theta}}(x)[M])$ (running Target Encoder on the full view before slicing guarantees clean contextualized semantic targets!). Minimize **L1 (`smooth_l1`) loss** $\|\hat{z}_{\text{tgt}} - z_{\text{tgt}}\|_1$.
2. **Three Rules That Prevent Complete Constant-Vector Collapse**:
   - **Cosine EMA Momentum Schedule**: Ramp $\tau$ from `0.996 -> 1.0` over training ($\bar{\theta} \leftarrow \tau \bar{\theta} + (1 - \tau)\theta$). If $\tau$ starts too low (`0.9`), target chases student into `0` constant collapse within 500 steps!
   - **Large Multi-Block Spatiotemporal Masking (`V-JEPA` Tubelets)**: **NEVER use random independent token masking (`MAE`-style 75% scatter)!** With scattered visible neighbors around every masked patch, the Predictor cheats via trivial bilinear local interpolation without learning object semantics or physics! Mask **large contiguous spatial blocks ($15\text{–}60\%$ area) extended across the *entire* temporal clip duration** (short-range + long-range multi-block masks)!
   - **Target `LayerNorm` (No Affine Gain/Bias!)**: Apply parameter-free `F.layer_norm(z_tgt, (d,))` to EMA target representations so scale cannot shrink to `0.0`.

## 2. `DINOv2` Discriminative Self-Distillation (`Sinkhorn-Knopp` + `KoLeo`)
When training dense multipurpose vision backbones (segmentation, depth, retrieval):
- Combine image-level `[CLS]` cross-entropy self-distillation + patch-level `iBOT` masked token distillation between multi-crop Student and EMA Teacher, stabilized by **Sinkhorn-Knopp batch centering** (3 iterative doubly-stochastic normalizations on teacher prototypes — prevents single-prototype collapse far more cleanly than moving-average centering!) + **`KoLeo` differential-entropy regularizer** ($\sum_i -\log \min_{j \ne i} \|z_i - z_j\|_2$) spreading embeddings uniformly over the unit hypersphere!

## 3. Action-Conditioned Latent World Models & `LAM` (Robotics & Planning)
Turn a frozen or jointly trained `V-JEPA` video encoder into a **controllable physical simulator**:
1. **Action-Conditioned Predictor (`V-JEPA 2-AC`)**: Train a causal block-wise Transformer Predictor $P_\psi(z_{1..t}, a_{1..t}, s_{1..t}) \to \hat{z}_{t+1}$ conditioned on end-effector robot actions $a_t$ and proprioceptive state $s_t$, rolled out autoregressively over $H = 2\text{–}8$ multi-step teacher-forced latent horizons ($\sum_{h=1}^H \|P_\psi(\hat{z}_{t+h-1}, a_{t+h-1}) - z_{t+h}\|_1$) so compounding rollout drift stays bounded!
2. **Planning at Test Time (`CEM` Cross-Entropy Method / `MPC`)**: Given current camera latent $z_0$ and goal image latent $z_{\text{goal}} = E(x_{\text{goal}})$, optimize action sequence $a_{0..H-1}$ directly in latent space minimizing $\|\hat{z}_H(a_{0..H-1}) - z_{\text{goal}}\|_1$ in milliseconds!
3. **Unlabeled Video `LAM` (Latent Action Models — `Genie` Style)**: When action labels $a_t$ don't exist (internet video), train a causal inverse-dynamics `VQ`/`FSQ` bottleneck $I(x_t, x_{t+1}) \to \tilde{a}_t \in \{1..8\}$ constrained to ultra-tiny vocabulary ($8\text{–}16$ codes) so $\tilde{a}_t$ captures *only* controllable motion delta without leaking frame $t+1$ appearance!

## 4. Verification
- Monitor **Effective Rank (`RankMe` = $\exp(-\sum_k p_k \log p_k)$ of batch singular values $\sigma_k / \|\sigma\|_1$)** and feature std per channel on every 100th step — a sudden drop in `RankMe` catches representation collapse **thousands of steps before** linear-probe evals run!

## Related skills
- `diffusion-llm-and-flow-matching-training` — using frozen `DINOv2`/`JEPA` encoders inside `REPA` to accelerate generative diffusion $10\times$.
