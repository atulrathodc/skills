---
name: tokenizer-free-byte-and-hierarchical-architectures
description: Design and train Tokenizer-Free Dynamic Byte-Patched and Multi-Scale Hierarchical architectures (Byte Latent Transformer BLT with entropy patching & byte n-gram hashes, MegaByte, SpaceByte) over raw UTF-8 bytes, code, DNA, and binary streams.
triggers: [byte latent transformer, blt, tokenizer-free, byte-level llm, dynamic patching, entropy patching, megabyte, spacebyte, byte n-gram hash, hierarchical autoregressive]
aliases: [byte-latent-transformer, blt-architecture, tokenizer-free-training, megabyte-architecture, dynamic-patching]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[blt-entropy|megabyte-fixed|binary-domain]"
---

# Tokenizer-Free Byte-Latent (`BLT`) & Hierarchical Autoregressive Training Playbook

Use this skill when eliminating fixed BPE/Unigram subword vocabularies to train directly on **raw bytes (`0..255`)** for orthographic robustness, noise/typo immunity, fair multilingual compression, DNA/genomics, MIDI, or binary protocols without paying $16\times$ flat byte-attention FLOPs.

## 1. `BLT` (Byte Latent Transformer) — Dynamic Compute Allocation by Information Entropy
Static BPE spends identical Heavy-Transformer FLOPs on a deterministic suffix token (`"tion"`) as on an unpredictable reasoning branch token. **`BLT`** groups raw bytes dynamically into variable-length **Entropy Patches** (`avg patch size ≈ 4.5–8 bytes`):
1. **Four-Component `BLT` Architecture**:
   - **Small Causal Entropy Router ($\sim 50\text{M}–100\text{M}$ params, pre-trained & frozen!)**: Predicts next-byte Shannon entropy $H(b_t \mid b_{<t}) = -\sum_{v=0}^{255} p(v) \log p(v)$. Start a **new patch boundary** whenever $H(b_t) > \theta_H$ (global threshold) **or** $H(b_t) - H(b_{t-1}) > \theta_{\Delta}$ (monotonic relative spike) — placing heavy compute *precisely* at word/concept decision boundaries!
   - **Lightweight Local Byte Encoder ($1\text{–}2$ small sliding-window layers + Rolling Byte $n$-Gram Hash Embeddings)**:
     - Enhance raw 256-entry byte embeddings by summing **rolling polynomial hash lookups** of byte $3..8$-grams ($E_{\text{byte}}(b_t) + \sum_{n=3}^8 E_{\text{hash}, n}(\text{hash}(b_{t-n+1..t}) \bmod V_{\text{hash}})$) — gives tiny local layers instant high-capacity lexical lookup without a fixed tokenizer!
     - Pool byte hidden states within patch $p$ into patch vector $P_p \in \mathbb{R}^{d_{\text{global}}}$ via **multi-head Cross-Attention** (`Q = mean_pooled_patch`, `K, V = patch_bytes`, masked strictly to patch $p$).
   - **Heavy Global Latent Transformer ($80\%+$ of total FLOPs, $d_{\text{global}}$)**: Runs standard causal `GQA` + `SwiGLU` over the compressed patch sequence $P_{1..M}$ ($M \approx S_{\text{bytes}} / 6$).
   - **Lightweight Local Byte Decoder ($2\text{–}4$ small causal byte layers)**: Predicts raw next bytes $b_{t+1}$ (`vocab = 256`) using sliding-window byte self-attention + **Cross-Attention to the **previous** completed global patch representation $P_{p(t)-1}$**!
2. **CRITICAL Causal Leak Trap in Patch Cross-Attention**:
   - Byte $b_t$ inside **current patch $p$** must **NEVER** cross-attend to Global Patch $P_p$! Because $P_p$ pooled **all** bytes in patch $p$ (including future bytes $b_{t+1}, b_{t+2}$ inside the same patch!), letting $b_t$ read $P_p$ leaks the target byte with trivial `0.001` loss during training and **collapses completely at autoregressive generation**!
   - **Exact Rule**: Encoder pooling for patch $p$ summarizes bytes in patch $p$; Global Latent output at index $p$ predicts for **patch $p + 1$** (Decoder bytes in patch $p+1$ cross-attend strictly to Global outputs $\le p$!).

## 2. Fixed-Stride Multi-Scale Hierarchical Models (`MegaByte` / `SpaceByte`)
- **`MegaByte`** (for fixed-frame binaries, raw audio packets, genomics, or pixel bytes where entropy routers aren't needed): Reshape sequence of length $S = G \cdot P$ into $G$ patches of fixed size $P \in \{4, 8, 16\}$. Global model processes previous patch vectors $X_{<g} \in \mathbb{R}^{G \times (P \cdot d_G)}$ and emits $P$ per-position conditioning vectors $g_{g, 1..P}$ added into a tiny **intra-patch causal Local Transformer** (parallelized across all $B \cdot G$ patches simultaneously during training!).
- **`SpaceByte`**: Simplest drop-in rule for text/code — trigger patch boundaries deterministically on ASCII whitespace/punctuation boundary transitions (`!isalnum(b_t) && isalnum(b_{t-1})`), requiring zero auxiliary entropy model!

## 3. Scaling Law Advantage: Adjustable Inference Patch Size!
- Unlike BPE (whose token granularity is frozen forever at step 0), `BLT` can **raise entropy threshold $\theta_H$ at inference time** to double average patch size ($4.5 \to 9$ bytes) for **$2\times$ faster prefill/decode** on easy boilerplate text or lower $\theta_H$ for byte-exact character puzzles!

## 4. Verification
- **Mandatory Zero-Leakage Autograd Test**: Compute `loss` at byte index $t$ inside a multi-byte patch, perturb input byte $b_{t+1}$, and assert `grad` / forward logit change at position $\le t$ is **identically `0.0`**!
- Compare **Bits-Per-Byte (`BPB`)** $= \frac{\mathcal{L}_{\text{token\_nats}} \cdot N_{\text{tokens}}}{\ln(2) \cdot N_{\text{UTF8\_bytes}}}$ (never compare raw per-token Cross-Entropy across models with different tokenizers or patch sizes!).

## Related skills
- `cross-multimodal-and-diffusion-attention` — masked patch-to-byte Cross-Attention implementation with `FlexAttention`.
