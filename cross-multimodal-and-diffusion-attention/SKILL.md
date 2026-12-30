---
name: cross-multimodal-and-diffusion-attention
description: Design and optimize Encoder-Decoder Cross-Attention (static KV caching), Perceiver / Q-Former latent resamplers, Joint Multimodal Diffusion Attention (MMDiT / Flux / SD3), and prefix-bidirectional + causal omni-modal masking.
triggers: [cross attention, cross-attention, encoder decoder attention, perceiver, perceiver resampler, q-former, mmdit, joint attention, flux attention, diffusion attention, prefix lm mask]
aliases: [cross-attention, perceiver-attention, mmdit-attention, multimodal-attention, joint-attention]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[cross|perceiver|mmdit|omni-mask]"
---

# Cross-Attention, Perceiver Latent & Multimodal Diffusion (MMDiT) Attention Playbook

Use this skill whenever queries and keys/values originate from distinct streams or modalities — ASR/Translation Encoder-Decoder (`Whisper`, `T5`), VLM Resamplers (`Perceiver`, `Q-Former`, `Flamingo`), Diffusion conditioning (`UNet` Cross-Attention, `SD3` / `Flux` `MMDiT`), and unified Multimodal Omni-Models (`Transfusion`, `PaliGemma`, `Show-o`).

## 1. Encoder-Decoder Cross-Attention ($Q \in \mathbb{R}^{S_{\text{dec}} \times d},\; K, V \in \mathbb{R}^{S_{\text{enc}} \times d}$)
- **MANDATORY Static Cross-KV Cache Optimization**:
  - In autoregressive decoding (`Whisper`, `T5`, `Flamingo`) and iterative diffusion denoising (`UNet` / `DiT` with fixed text embeddings across $20\text{–}50$ Euler/DDIM steps), encoder outputs $H_{\text{enc}}$ **never change across steps**!
  - Compute $K_{\text{enc}} = H_{\text{enc}} W_K$ and $V_{\text{enc}} = H_{\text{enc}} W_V$ **exactly ONCE** at step 0 and reuse the cached tensors across all subsequent steps — cuts cross-attention projection FLOPs by $30\text{–}98\%$.
- **Mask Shape & Causal Flag Trap**:
  - Cross-attention is **NEVER causal** (`is_causal=False` always! Setting `is_causal=True` when $S_{\text{dec}} \ne S_{\text{enc}}$ either crashes or silently masks valid encoder keys!).
  - Apply **only** encoder source-padding mask `[B, 1, 1, S_enc]` (`-inf` on padded encoder positions); target decoder padding is handled in the decoder self-attention + loss mask.

## 2. `Perceiver` / `Q-Former` Latent Bottleneck Cross-Attention
When raw sensory inputs have $N = 4096\text{–}100\text{K}$ tokens (high-res video frames, 3D point clouds, raw audio patches, multi-page PDFs), feeding all $N$ tokens into an LLM's $O(N^2)$ self-attention explodes TTFT:
- Introduce $M$ learnable latent query vectors $Z_0 \in \mathbb{R}^{M \times d}$ ($M \in \{64, 128, 256\} \ll N$).
- Alternate `CrossAttn(Q = Z, K = X_media, V = X_media)` ($O(M \cdot N)$ linear in input size!) with cheap `SelfAttn(Q = Z, K = Z, V = Z)` ($O(M^2)$ tiny!), outputting a fixed $M$-token representation into the LLM backbone.
- **Gated Cross-Attention Injection (`Flamingo` / Adapter Fine-Tuning)**: When inserting new cross-attention layers into a frozen pretrained LLM, gate residual outputs with $\tanh(\alpha) \cdot \operatorname{CrossAttn}(x, \text{media})$ where learnable scalar **$\alpha$ is initialized to `0.0`** — guarantees exact identity preservation of pretrained LLM logits at step 0!

## 3. Joint Multimodal Diffusion Attention (`MMDiT` — SD3, Flux, MovieGen)
Replaces asymmetric UNet cross-attention with symmetric **bidirectional joint self-attention** over concatenated `[text; image/video]` tokens:
1. **Separate Modality Projections + Separate `QK-RMSNorm`**:
   - Text embeddings and noisy latent image patches have wildly different statistics and scales. Project `(Q_txt, K_txt, V_txt)` and `(Q_img, K_img, V_img)` with **separate** modality-specific weights (or double-stream blocks before single-stream blocks in Flux), and apply **separate per-modality per-head `RMSNorm`** to `Q_txt, K_txt` and `Q_img, K_img` **before** concatenating along sequence:
     $$Q = [Q_{\text{txt}}; \; \operatorname{RoPE}_{2\text{D}}(Q_{\text{img}})], \quad K = [K_{\text{txt}}; \; \operatorname{RoPE}_{2\text{D}}(K_{\text{img}})], \quad V = [V_{\text{txt}}; \; V_{\text{img}}]$$
2. **Positional Encoding Split**: Apply 2D/3D spatial `RoPE` to image/video tokens while leaving text tokens at `(0, 0)` (Flux) or 1D positions (`mRoPE`), then split `[O_txt; O_img]` back into separate modality `adaLN-Zero` FFN streams.

## 4. Hybrid Bidirectional-Image + Causal-Text Masking (`Transfusion` / `PaliGemma`)
- In unified single-stream VLM / image-generation transformers, text tokens use causal masking (`q_idx >= kv_idx`), while contiguous image spans `[img_start, img_end)` attend **bidirectionally within the same image** (`(q_idx >= kv_idx) | (same_image_id(q_idx, kv_idx))`).
- Express this 1-line predicate via PyTorch `FlexAttention` `create_block_mask` so full Flash-speed block sparsity runs without allocating $[B, 1, S, S]$ mask matrices.

## 5. Verification
- Verify `is_causal=False` on all cross-attention calls and test non-square lengths (`S_q = 7, S_kv = 133`) with padded encoder keys.
- For `Flamingo`-style $\tanh(\alpha=0)$ gated cross-attention, assert step-0 forward output matches the base LLM **identically** (`max_diff == 0.0`).

## Related skills
- `attention-mechanisms-guide` — `QK-Norm` and PyTorch SDPA mask polarity rules.
- `positional-attention-encodings` — 2D/3D `mRoPE` for multimodal image/video patch grids.
- `flash-paged-and-distributed-attention` — `FlexAttention` `BlockMask` for mixed causal + bidirectional spans.
