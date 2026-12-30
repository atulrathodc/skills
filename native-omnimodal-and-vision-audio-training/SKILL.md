---
name: native-omnimodal-and-vision-audio-training
description: Architect and train Early-Fusion Native Omni-Modal models combining text, continuous/discrete vision, and full-duplex streaming speech (Transfusion hybrid CE + Flow, Chameleon QK-Norm + z-loss, FSQ/LFQ lookup-free codebooks, and Moshi Temporal+Depth RVQ inner-monologue speech).
triggers: [omnimodal, any-to-any multimodal, early fusion multimodal, transfusion, fsq, finite scalar quantization, lfq, lookup free quantization, vqgan codebook collapse, rvq audio, moshi architecture, depth transformer, full-duplex speech]
aliases: [omnimodal-training, transfusion-architecture, fsq-lfq-quantizer, rvq-speech-llm, early-fusion-multimodal]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[transfusion|fsq-vq|moshi-rvq|chameleon]"
---

# Native Early-Fusion Omni-Modal & Full-Duplex Speech Architecture Training

Use this skill when building **single-backbone native multimodal models** that perceive *and* generate interleaved text, images, video, and low-latency streaming audio (`Transfusion`, `Show-o`, `Chameleon`, `Moshi` / `Qwen-Omni` architectures).

## 1. Discrete vs Hybrid Continuous-Discrete Early-Fusion Architectures
1. **Why Hybrid `Transfusion` Beats Pure Discrete Image-Token (`Chameleon`) LLMs**:
   - Quantizing images into discrete `VQGAN` tokens loses fine OCR/texture fidelity and forces slow sequential 1,024-token autoregressive image decoding.
   - **`Transfusion` Architecture**: One single shared Transformer processes interleaved discrete text tokens and continuous `VAE` image/video latent patches (`<boi> [N continuous patch vectors] <eoi>`):
     - **Mask**: Causal on text + **bidirectional intra-image** across patches inside `<boi>...<eoi>` (and causal *across* preceding images/text!).
     - **Joint Loss**: $\mathcal{L} = \mathcal{L}_{\text{CE}}(\text{text + `<boi>`}) + \lambda_{\text{diff}} \, \mathcal{L}_{\text{Flow}}(\text{image patches})$ ($\lambda_{\text{diff}} \approx 5.0$). During training, noise each image span independently to $x_{t_m}$ ($t_m \sim \text{LogitNormal}$, **also feeding clean or low-noise $t \approx 0$ conditioning images on multi-image editing turns** so the model learns *both* image understanding and generation in one weights matrix!).
     - Uses lightweight U-Net / Conv patchify + unpatchify downsamplers around the shared Transformer.
2. **When Discrete Visual/Audio Tokens ARE Used: Replace Fragile `VQ-VAE` with `FSQ` / `LFQ`!**
   - Classical learned-codebook `VQ-VAE` suffers notorious **codebook collapse** ($90\%$ of codes go dead as vocab exceeds $16\text{K}$!).
   - **`FSQ` (Finite Scalar Quantization)** / **`LFQ` (Lookup-Free Quantization, $\{-1, +1\}^K$)**: Project encoder channels down to $d = 5..8$ bounded scalars $z = \lfloor L/2 \rfloor \tanh(h)$ and round `z + (round(z) - z).detach()`! Zero codebook matrix parameters, **100% codebook utilization up to $64\text{K}–262\text{K}$ codes**, and optional entropy-diversity loss encouraging uniform code usage + sharp per-patch confidence.
3. **Stabilizing Mixed-Modality Softmax Competition (`Chameleon` Guardrails)**:
   - When text, audio, and visual tokens share one giant softmax vocabulary, modality norm competition causes sudden mid-training divergence past 7B params — **mandatory**: Peri-`RMSNorm` / Swin-style output norm, per-head `QK-Norm`, and final logit **`Z-Loss` ($10^{-5}$)**!

## 2. Native Streaming Full-Duplex Speech Architecture (`Moshi` / `Mimi` Temporal + Depth `RVQ`)
Cascaded `VAD -> Whisper -> LLM -> TTS` adds $1.5\text{–}3.0\text{ s}$ latency and strips paralinguistic emotion, laughter, and barge-in overlap. Native speech-text models operate directly on `12.5 Hz` neural audio codec frames ($K = 8$ Residual Vector Quantization `RVQ` levels per `80 ms` frame, where **`RVQ_1` is distilled against `WavLM`/semantic teacher** and `RVQ_2..8` capture acoustics):
- **Hierarchical `Temporal Transformer` + Tiny `Depth Transformer` (`RQ-Transformer`)**:
  - Flattening $8$ RVQ tokens per frame multiplies sequence length $8\times$! Instead, at frame $s$, the large **Temporal Transformer ($7\text{B}$)** steps **once at `12.5 Hz`** over the summed frame embedding, emitting context vector $C_s$; a tiny **6-layer `Depth Transformer` ($100\text{M}$)** then autoregressively predicts `[text_token_s, rvq_1_s, ..., rvq_8_s]` across the $K$ codec levels in `< 4 ms`!
- **`Inner Monologue` + Acoustic Delay Pattern**:
  - Predict the **aligned time-synchronous text token 1–2 frames *before* `RVQ_1`**, and shift `RVQ_2..8` by a 1-frame **Delay Pattern** relative to `RVQ_1` — grounding spoken audio in explicit linguistic reasoning so factual QA accuracy matches text LLMs at **`160 ms` full-duplex latency** (modeling user + assistant audio streams in parallel channels for natural interruption/backchanneling!).

## 3. Verification
- **FSQ/LFQ**: Assert active codebook perplexity / utilization $> 90\%$ on validation reconstructions.
- **Transfusion**: Verify text benchmark parity against text-only baseline alongside FID / GenEval image generation and VQA visual understanding on the single checkpoint.
- **Speech**: Measure end-to-end frame latency (`< 80 ms` per `12.5 Hz` step) + ASR-transcribed spoken MMLU/QA accuracy vs text-monologue accuracy.

## Related skills
- `realtime-voice-and-multimodal-agents` — WebRTC audio transport, AEC echo cancellation, and client playback buffers.
- `periodic-implicit-and-spiking-activations` — `Snake` harmonic activations inside `Mimi`/`DAC` neural audio codecs.
