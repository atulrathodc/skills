---
name: prompt-representation-and-subspace-peft
description: Implement ultra-lightweight non-LoRA PEFT methods including Prefix-Tuning, Soft Prompt Tuning, IA3 activation rescaling, BitFit, Bottleneck Adapters, Representation Fine-Tuning (ReFT / LoReFT), and Orthogonal / Butterfly Fine-Tuning (OFT / BOFT).
triggers: [prefix tuning, prompt tuning, p-tuning, soft prompts, ia3, bitfit, bottleneck adapters, houlsby, pfeiffer, reft, loreft, representation finetuning, orthogonal finetuning, oft, boft]
aliases: [prefix-tuning, prompt-tuning, ia3, reft, loreft, oft-boft, representation-finetuning]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[ia3|prefix|loreft|oft|boft]"
---

# Prompt, Activation, Representation (`ReFT`) & Orthogonal (`OFT`) PEFT Playbook

Use this skill when weight-additive `LoRA` is either too large (need kilobyte-sized per-user state), alters angular semantic similarity in generative diffusion (`OFT`/`BOFT`), or can be outperformed at $10\text{–}50\times$ fewer parameters via direct residual-stream interventions (`LoReFT`, `IA³`).

## 1. Activation & Bias Scaling (`IA³` & `BitFit`) — Zero Inference Latency Overhead
- **`IA³` (Infused Adapter by Inhibiting and Amplifying Inner Activations)**:
  - Learns three 1D multiplicative rescaling vectors per block: $l_k \odot K$, $l_v \odot V$, and $l_{ff} \odot \phi(x W_{\text{gate/up}})$ (`~0.01%` of base parameters — ~200 KB for a 7B model!).
  - **CRITICAL Init & LR Rule**: Initialize all `IA³` vectors to **`1.0`** (identity at step 0, **never** `0.0`!) and use a high learning rate (`3e-3 – 5e-3`) with `weight_decay = 0.0` (standard L2 weight decay pulls $l \to 0$ instead of $1$, zeroing out activations! If regularizing, penalize $\|l - \mathbf{1}\|_2^2$).
  - **Zero-Cost Merge**: At deployment, fold $l_k, l_v, l_{ff}$ directly into the rows of $W_K, W_V, W_{\text{down}}$ (`W_V_merged = diag(l_v) @ W_V`) with **zero** runtime overhead and exact numeric equivalence!
- **`BitFit` / Norm-Tuning**: Unfreezes only `bias` terms and `RMSNorm`/`LayerNorm` gain vectors (`< 0.05%` params); note modern bias-free LLMs (`LLaMA`, `Qwen` MLP, `Gemma`) lack linear biases, so prefer `IA³` or `LoReFT` on bias-free architectures.

## 2. Representation Fine-Tuning (`ReFT` / `LoReFT`)
Instead of editing weight matrices $W \in \mathbb{R}^{d \times d}$, **`LoReFT`** edits hidden representations $h \in \mathbb{R}^d$ directly at selected layers $l$ and token positions (e.g., first $p$ prefix + last $s$ suffix prompt positions):
$$\Phi_{\text{LoReFT}}(h) = h + R^T \left(W h + b - R h\right), \qquad R \in \mathbb{R}^{r \times d},\;\; R R^T = I_r$$
- **Orthonormality Constraint ($R R^T = I_r$)**: Enforce rows of $R$ to stay orthonormal via PyTorch `torch.nn.utils.parametrize` (`orthogonal(layer, "R")` using Householder reflections or Cayley map) so $R^T R$ acts as an exact rank-$r$ orthogonal projection operator!
- Achieves strong commonsense, instruction, and steering control with **$10\text{–}50\times$ fewer parameters than LoRA** ($r = 4$ takes `< 300 KB`) and composes cleanly with activation steering vectors.

## 3. Orthogonal & Butterfly Fine-Tuning (`OFT` & `BOFT`) — Hyperspherical Concept Preservation
Additive updates ($W_0 + \Delta W$) distort pairwise angles between neuron filters, causing catastrophic mode/identity collapse when fine-tuning image/video/3D diffusion models on 3–10 reference images.
- **`OFT`** transforms neuron columns via a **shared block-diagonal orthogonal matrix** $R = \operatorname{diag}(R_1, \dots, R_B)$ ($R_i^T R_i = I$):
  $$R_i = (I + Q_i)(I - Q_i)^{-1}, \qquad Q_i = -Q_i^T \text{ (skew-symmetric, initialized } Q_i = 0 \implies R_i = I\text{)}$$
  - Preserves exact cosine angles between all neurons within each block (`det(R_i) = 1`, norm-preserving) and merges cleanly into $W' = R W_0$ at inference!
- **`BOFT` (Butterfly Factorization)**: Replaces dense block-diagonal $R$ with a product of $m = \log_2 d$ sparse orthogonal **Butterfly factors**, unlocking full-matrix dense orthogonal expressivity at $O(d \log d)$ parameter count. Pair optionally with a learnable post-orthogonal magnitude scalar (`COFT` / `oft_r`) when controlled norm adaptation is needed.

## 4. Soft Prompt & `Prefix-Tuning` (`P-Tuning v2`)
- **Single-Layer Input Soft Prompts** underperform below 10B parameters and consume sequence window length; **`Prefix-Tuning` / `P-Tuning v2`** prepends $L_{\text{pref}} \in [10, 30]$ learnable virtual `(K_pref, V_pref)` pairs at **every attention layer**.
- **Mandatory Reparameterization Trick**: Parameterize virtual prefixes during training through a 2-layer bottleneck MLP (`E_virtual -> Linear(d, d') -> Tanh -> Linear(d', 2 * L * d)`) — optimizing raw virtual KV tensors directly is severely unstable! Discard the MLP after training and store only the evaluated static `(K_pref, V_pref)` tensors.

## 5. Verification
- For `OFT`/`BOFT` & `LoReFT`, assert `torch.allclose(R @ R.T, torch.eye(r), atol=1e-5)` after optimizer updates, and confirm step-0 output identically equals the frozen base model (`max_diff == 0.0`).

## Related skills
- `low-rank-and-quantized-peft` — `LoRA`, `rsLoRA`, `DoRA`, `QLoRA` when larger weight capacity is needed.
- `multimodal-diffusion-and-embedding-finetuning` — pairing `OFT`/`LoRA` with DreamBooth & Min-SNR on `Flux`/`SD3`.
