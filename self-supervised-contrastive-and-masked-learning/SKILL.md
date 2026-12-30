---
name: self-supervised-contrastive-and-masked-learning
description: Pretrain representation models on raw unlabeled vision, audio, text, and multimodal streams via Masked Autoencoding (MAE, VideoMAE, BEiT), Iterative Acoustic Self-Labeling (wav2vec 2.0, HuBERT), Contrastive Learning (SimCLR, MoCo-v3, CLIP, SigLIP), and Variance-Covariance SSL (BYOL, VICReg).
triggers: [masked autoencoder, mae, videomae, wav2vec, hubert, simclr, moco, clip training, siglip, contrastive learning, byol, simsiam, barlow twins, vicreg, pretext task]
aliases: [masked-autoencoder-ssl, contrastive-self-learning, siglip-clip-training, hubert-self-labeling, vicreg-byol]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[mae|siglip|simclr|hubert|vicreg]"
---

# Self-Supervised Masked, Contrastive & Acoustic Self-Labeling Playbook

Use this skill when learning rich generalizable representations from raw unlabeled images, audio waveforms, video, sensors, or unaligned/paired multimodal web corpora.

## 1. Masked Autoencoding & Iterative Self-Cluster Labeling (`MAE`, `VideoMAE`, `HuBERT`)
1. **Asymmetric Encoder–Decoder `MAE` / `VideoMAE`**:
   - Mask **$75\%$ (images) or $90\%$ (temporally redundant video tubelets!)** of input patches.
   - **Speed Invariant**: Drop masked tokens *before* the heavy ViT Encoder (processes only the $10\text{–}25\%$ visible patches — **$4\text{–}8\times$ less VRAM & FLOPs**!); re-insert shared learnable `[MASK]` tokens + positional embeddings only before a shallow, narrow Decoder (`4–8` layers), and compute MSE **on per-patch normalized pixel values** (`(patch - mean) / (std + 1e-6)` boosts linear-probe semantics dramatically over raw unnormalized pixel MSE!).
2. **Iterative Acoustic K-Means Self-Labeling (`HuBERT` / `WavLM` Speech SSL)**:
   - Continuous raw 16 kHz audio lacks discrete word boundaries: Iteration 1 clusters MFCC frames via `k-means (K=100)` to create pseudo-phoneme targets for BERT-style masked span Cross-Entropy (`mask_prob = 0.08`, span length `10`); **Iteration 2+ re-clusters intermediate Transformer layer `6–9` features (`K=500`)** to bootstrap crisp self-discovered phonetic units!

## 2. Instance & Multimodal Contrastive Self-Learning (`SimCLR`, `MoCo-v3`, `CLIP`, `SigLIP`)
- **`SigLIP` (Pairwise Sigmoid Loss — Replaces `CLIP` Global-Softmax `AllGather`!)**:
  - Standard `CLIP` InfoNCE requires gathering an $[N_{\text{global}}, N_{\text{global}}]$ similarity matrix across all GPUs ($32\text{K} \times 32\text{K}$ explodes memory and communication!).
  - **`SigLIP`** treats every `(image_i, text_j)` pair as an independent binary logistic problem ($z_{ij} = +1$ if $i=j$ else $-1$):
    $$\mathcal{L}_{\text{SigLIP}} = -\frac{1}{|B|} \sum_{i=1}^{|B|} \sum_{j=1}^{|B|} \log \frac{1}{1 + \exp\!\big(-z_{ij} (t \cdot u_i^T v_j + b)\big)}$$
  - **CRITICAL `SigLIP` Init Trap**: At step 0 there are $B - 1$ negatives for every $1$ positive! If bias $b = 0$, step-0 loss is dominated by massive false-positive gradients that wreck pretrained towers. **Initialize learnable `b = -10.0` and `log_t = log(10.0)`** so step-0 prior matches the $1:B$ imbalance!
- **Eliminating Intra-Batch Shortcut Cheating (`SimCLR` / `MoCo-v3`)**:
  1. **Cross-GPU `SyncBatchNorm` / `LayerNorm` Trap**: Standard single-GPU `BatchNorm` inside a CNN projection MLP leaks which positive pair shares batch statistics on the same GPU — model reaches `99%` contrastive accuracy with **zero semantic representation**! Use `SyncBatchNorm`, `ShuffleBN`, or `LayerNorm`.
  2. **Color Augmentation Mandatory for Vision Contrastive SSL**: Without random `ColorJitter` + `RandomGrayscale`, two crops from the same photo share an identical RGB color histogram — the encoder cheats purely by indexing color histograms!
  3. **Projector Head (`MLP`) Rule**: Apply contrastive loss on a 2–3 layer nonlinear **Projection MLP** $g(h)$, then **discard $g$** after pretraining and use pre-projector backbone features $h$ for downstream tasks!

## 3. Non-Contrastive Variance-Invariance-Covariance (`VICReg` / `BYOL`)
- **`VICReg`** avoids negative pairs, momentum encoders, and batch-size sensitivity via three explicit closed-form terms on batch embeddings $Z \in \mathbb{R}^{B \times d}$ ($\lambda = 25, \mu = 25, \nu = 1$):
  1. **Invariance**: $\|Z - Z'\|_2^2$ between two augmented views;
  2. **Variance Hinge**: $\frac{1}{d}\sum_{j=1}^d \max\!\big(0,\; 1 - \sqrt{\operatorname{Var}(Z_{:, j}) + \epsilon}\big)$ (forces per-dimension std $\ge 1$, making constant collapse impossible!);
  3. **Covariance Decorrelation**: $\frac{1}{d}\sum_{j \ne k} \operatorname{Cov}(Z)_{jk}^2$ (prevents dimensional collapse where all channels copy 1 single feature!).

## 4. Verification
- Track online **k-NN ($k=20$) / Linear-Probe validation accuracy** and feature singular-value spectrum (`RankMe`) alongside SSL loss — dropping contrastive loss with falling k-NN accuracy immediately diagnoses augmentation shortcut cheating!

## Related skills
- `self-supervised-world-models-and-jepa-training` — latent multi-block `I-JEPA`/`V-JEPA 2` & `DINOv2` self-distillation.
- `multimodal-diffusion-and-embedding-finetuning` — downstream contrastive retrieval fine-tuning.
