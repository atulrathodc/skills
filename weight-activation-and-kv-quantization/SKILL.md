---
name: weight-activation-and-kv-quantization
description: Compress and accelerate models using Weight-Only (AWQ, GPTQ, GGUF imatrix, HQQ), Weight+Activation Tensor-Core (FP8 blockwise, MXFP4/NVFP4, W8A8 SmoothQuant), Hadamard Outlier Rotation (SpinQuant, QuaRot), Lattice Sub-3-Bit (QuIP#, AQLM), QAT, and Asymmetric KV-Cache Quantization (KIVI).
triggers: [weight quantization, activation quantization, kv cache quantization, smoothquant, spinquant, quarot, hadamard rotation, kivi, imatrix, mxfp4, nvfp4, quip, aqlm, qat, quantization aware training, w4a16, w8a8]
aliases: [advanced-quantization, spinquant-quarot, kv-cache-quantization, w4a16-w8a8, qat-ptq]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[w4a16|fp8|mxfp4|spinquant|kivi-kv|qat]"
---

# Weight, Activation, Rotation & KV-Cache Quantization Playbook

Use this skill to cut model VRAM $2\text{–}8\times$ and accelerate bandwidth-bound (`W4A16`) or compute-bound (`FP8` / `W8A8` / `MXFP4`) inference and training with minimal perplexity or reasoning loss.

## 1. Matching Quantization Format to Hardware & Batch Regime
1. **Low-Batch Decode / Local Unified Memory (`W4A16` Weight-Only)**:
   - **`AWQ` (Activation-Aware Weight Quantization, `group_size=128`)**: Protects the $1\%$ salient weight channels matching high-magnitude activations via per-channel scaling $s$ folded into the preceding norm/linear layer — generalizes better across domains than overfitting Hessian updates on tiny calibration sets.
   - **`GGUF` (`Q4_K_M` / `Q5_K_M` / `IQ3_XXS`) + `imatrix`**: Always generate an **Importance Matrix (`imatrix`)** on 200–500 representative domain chunks whenever quantizing $\le 4$ bits (`IQ4_XS`, `Q3_K_M`, `IQ2_M`) — recovers huge reasoning perplexity on small/MoE models!
   - **Apple Silicon `MLX`**: Use `mlx_lm.convert -q --q-bits 4 --q-group-size 64` (or `6-bit` for near-lossless coding/math models; keep `embed_tokens` / `lm_head` or router gates in `6/8-bit` or `bf16` via mixed-precision predicate!).
2. **High-Throughput Serving & Training (`W8A8` / `FP8` / `NVFP4`)**:
   - **`FP8` (`E4M3` weights & forward activations, range $\pm 448$; `E5M2` backward gradients, range $\pm 57344$)**: Naive per-tensor static FP8 scaling collapses on LLM activation spikes! Use **fine-grained tile/block scaling** (`1x128` per-token-group activation scale + `128x128` weight block scale, DeepSeek-V3 style) or dynamic per-token scaling on Hopper/Ada/Blackwell GPUs.
   - **Microscaling `MXFP4` / `NVFP4` (Blackwell)**: Shared power-of-2 / FP8 scale per 16 or 32 elements enables 4-bit Tensor Core prefill + decode; retain `FP8`/`BF16` on sensitive first/last blocks and MoE router gates.

## 2. Eliminating Activation Outliers via Orthogonal Rotation (`SmoothQuant`, `QuaRot`, `SpinQuant`)
- Transformer hidden states develop persistent **massive channel outliers** ($> 100\times$ median in fixed feature columns), ruining uniform `INT8`/`INT4` activation and KV quantizers.
- **`SmoothQuant`**: Migrates quantization difficulty from activations to weights via $Y = (X \operatorname{diag}(s)^{-1}) \cdot (\operatorname{diag}(s) W)$ where $s_j = \max(|X_j|)^\alpha / \max(|W_j|)^{1-\alpha}$ ($\alpha \approx 0.5$).
- **`QuaRot` & `SpinQuant` (Hadamard Orthogonal Incoherence Rotation — State of the Art for `W4A4` / `W4A8`)**:
  - Multiply residual weights by an orthogonal Walsh-Hadamard (or Cayley-learned `SpinQuant`) rotation matrix $H$ ($H^T H = I$): $(X H) (H^T W^T) = X W^T$!
  - Smears single-channel spikes evenly across all $d$ channels into a smooth Gaussian without changing exact math, and **most rotations fold offline directly into `RMSNorm`-absorbed weights (`0` runtime cost)**, with only one fast $O(d \log d)$ online Hadamard transform before `down_proj` / KV cache!

## 3. Asymmetric KV-Cache Quantization (`FP8` KV & `KIVI` 2-Bit/4-Bit KV)
- **`FP8` (`E4M3`) KV Cache**: Safe drop-in $2\times$ KV capacity gain with per-head or per-token scaling in `vLLM` / `SGLang` / `TensorRT-LLM`.
- **`KIVI` Asymmetric Rule for `INT4` / `INT2` KV Cache (Never Quantize Keys & Values along the Same Axis!)**:
  - **Key cache (`K`)** has extreme outliers in fixed *feature channels* across all tokens $\implies$ **MUST quantize `K` Per-Channel** (grouping across tokens, flushing a small FP16 residual window of the latest $32\text{–}128$ tokens as each block fills!).
  - **Value cache (`V`)** has no extreme channel outliers and mixes across tokens via attention weights $\implies$ **MUST quantize `V` Per-Token**!

## 4. Sensitive-Layer Exemption & `QAT` Recovery
- **Never 4-bit quantize**: `MoE router gate` linear (`[d_model, num_experts]`), `RMSNorm`/`LayerNorm` weights, SSM `A_log`/`dt_bias` state parameters, or tiny vision patchify convs!
- When `W4A4` or sub-4-bit (`2-bit` / `BitNet`) PTQ drops $> 2\%$ accuracy, run lightweight **Quantization-Aware Training (`QAT`)** / `LLM-QAT` with learned step-size (`LSQ`) + teacher logit KD for $0.5\%\text{–}2\%$ of pretraining tokens.

## 5. Verification
- Evaluate **not just WikiText perplexity** — quantized reasoning/coding models can show $< 0.1$ PPL delta while dropping $5\text{–}10\%$ on multi-step GSM8K / LiveCodeBench / Long-Context Needle retrieval! Always test coding/math + long-context retrieval + actual `tok/s` on target hardware.

## Related skills
- `quantization`, `awq`, `gptq`, `fp8`, `mlx-quantization` — tool-specific CLI references.
- `distillation-and-teacher-student-finetuning` — pairing QAT with Reverse-KL / JSD teacher logit distillation.
