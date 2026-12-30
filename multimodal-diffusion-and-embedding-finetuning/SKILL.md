---
name: multimodal-diffusion-and-embedding-finetuning
description: Fine-tune Vision-Language Models (VLMs), Image/Video Diffusion & Rectified-Flow models (Flux/SD3/Wan LoRA, DreamBooth, Min-SNR), Contrastive Embeddings & Cross-Encoder Rerankers (InfoNCE, Hard Negatives, Matryoshka Loss), and Whisper/TTS Audio models.
triggers: [vlm finetuning, vision language finetuning, diffusion lora, dreambooth, flux lora, min-snr, rectified flow finetuning, embedding finetuning, infonce, hard negative mining, matryoshka loss, whisper finetuning]
aliases: [vlm-finetuning, diffusion-finetuning, dreambooth-lora, embedding-finetuning, matryoshka-finetuning, whisper-finetuning]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[vlm|diffusion|embeddings|reranker|whisper]"
---

# Multimodal (`VLM`), Diffusion (`Flux`/`SD3`), Embedding & Audio Fine-Tuning Playbook

Use this skill when adapting non-text-only or representation models — Vision-Language Models, Image/Video Diffusion & Flow-Matching generators, Dense Embeddings & Rerankers, and Speech (`Whisper` / TTS).

## 1. Vision-Language Model (`VLM`) Fine-Tuning (`Qwen2.5-VL`, `Gemma-3`, `PaliGemma`, `LLaVA`)
1. **Component Freeze Policy**:
   - **Small datasets ($< 20\text{K}$ image-text pairs)**: **Freeze the Vision Encoder (`ViT`)** completely! Fine-tune the multimodal MLP/Resampler projector + `LoRA` (`r = 16–64`) on the LLM backbone. Unfreezing `ViT` on tiny datasets destroys general visual features and OCR generalization.
   - **Domain shift (medical X-rays/pathology, satellite SAR, dense OCR diagrams with $> 50\text{K}$ samples)**: Unfreeze `ViT` (or apply ViT LoRA) at **`0.1x – 0.2x` of the LLM learning rate** (`2e-6` ViT vs `2e-5` projector/LLM).
2. **Coordinate & Dynamic Resolution Parity**:
   - Never silently resize/squash aspect ratios if the VLM uses **dynamic native-resolution tiling / `mRoPE`**! Verify bounding-box coordinate conventions (`[0, 1000]` integer normalized in Qwen2.5-VL vs `[ymin, xmin, ymax, xmax]` `<locXXXX>` tokens in PaliGemma) match pretraining exactly.
   - Include `10–20%` text-only SFT replay if preserving pure-text reasoning matters.

## 2. Image & Video Diffusion / Flow-Matching Fine-Tuning (`Flux`, `SD3.5`, `SDXL`, `Wan`)
- **Objective Matching (DDPM $\epsilon$-prediction vs Rectified Flow $v = x_1 - x_0$)**:
  - **Rectified Flow (`Flux`, `SD3`, `Wan`)**: Sample continuous $t \in (0, 1)$ from a **Logit-Normal distribution** ($u \sim \mathcal{N}(0, 1),\; t = \sigma(u)$ — concentrates training compute on middle structural noise levels $t \approx 0.5$ rather than trivial $t \to 0, 1$ endpoints!) with resolution-dependent time shift.
  - **DDPM/DDIM (`SDXL`)**: Apply **Min-SNR-$\gamma$ loss weighting** ($\min(\text{SNR}(t), \gamma)/\text{SNR}(t)$ with $\gamma = 5.0$) to balance gradient norms across timesteps and speed convergence $3\times$.
- **Subject / Style `LoRA`, `OFT` & `DreamBooth`**:
  - Use **`OFT`/`BOFT`** or `LoRA` ($r = 16\text{–}32$, `alpha = r`, Prodigy or AdamW `1e-4` on DiT attention/FFN; **keep `T5`/`CLIP` text encoders frozen** on `Flux`!).
  - **Captioning Rule**: Caption everything you *do not* want baked into the trigger token! (If training `"ohwx person"` and every photo has a red jacket, omit `"red jacket"` $\implies$ red jacket permanently fuses into `"ohwx"`; include `"wearing a red jacket"` $\implies$ clothing stays controllable at inference!). Add class **Prior-Preservation** samples when fine-tuning full weights so general `"a person"` doesn't collapse onto the subject.

## 3. Contrastive Embedding & Cross-Encoder Reranker Fine-Tuning
- **In-Batch + Mined Hard Negatives + False-Negative Filtering (`NV-Embed` / `BGE` Rule)**:
  - Random in-batch negatives are too easy; mine top-$20..100$ candidates from your current retriever as hard negatives, **BUT filter out candidates whose teacher/baseline score exceeds `0.95 * positive_score`** (many top unlabeled retrieval hits are actually *true positives* — penalizing them as negatives destroys embedding clusters!).
  - Scale global batch size via **GradCache** (two-pass activation-free contrastive caching allows effective batch sizes of $4096+$ on a single 24 GB GPU!), use symmetric/asymmetric query prefixes consistently, and L2-normalize vectors before `cosine / tau` ($\tau = 0.02$).
- **Matryoshka Multi-Dimension Loss (`MRL`)**:
  - Wrap `MultipleNegativesRankingLoss` in `MatryoshkaLoss(dims=[768, 512, 256, 128, 64])` so downstream indexes can truncate dimensions at deploy time without accuracy cliff.

## 4. Speech ASR (`Whisper`) Fine-Tuning
- Always **freeze the 2-layer 1D Conv feature-extractor front-end** (`model.freeze_feature_extractor()`), apply `SpecAugment` time/frequency masking on small (< 50h) audio sets, match exact text-normalizer casing/punctuation rules between training labels and `WER` evaluation, and guard against `Whisper` timestamp-token suppression mismatches.

## 5. Verification
- **VLM**: Eval visual QA + OCR + pure-text canary. **Diffusion**: Generate fixed-seed grids every 250 steps across seen + unseen prompts to stop *before* background/color burn-in (`overcooking`). **Embeddings**: Assert `nDCG@10` / `Recall@10` lifts on domain test queries without dropping general retrieval recall.

## Related skills
- `embeddings-and-reranking` — two-stage retrieval & zero-downtime re-indexing migrations.
- `prompt-representation-and-subspace-peft` — `OFT` / `BOFT` hyperspherical diffusion fine-tuning.
- `cross-multimodal-and-diffusion-attention` — `MMDiT` joint attention & `Perceiver` resamplers.
