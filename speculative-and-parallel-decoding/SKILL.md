---
name: speculative-and-parallel-decoding
description: Accelerate autoregressive LLM generation 2-4x losslessly using Draft-Target Speculative Decoding, EAGLE-2/3 dynamic feature trees, Medusa, Multi-Token Prediction (MTP), Prompt Lookup Decoding (PLD), and batch-aware dynamic draft throttling.
triggers: [eagle, eagle-2, eagle-3, medusa, multi-token prediction, mtp, speculative decoding, draft model, rejection sampling, prompt lookup decoding, ngram speculation, lookahead decoding, jacobi decoding, tree attention verification]
aliases: [eagle-decoding, medusa-decoding, multi-token-prediction, prompt-lookup-decoding, tree-speculation]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[eagle3|mtp|draft-target|prompt-lookup|medusa]"
---

# Speculative, Tree-Verified & Multi-Token Parallel Decoding Playbook

Use this skill to achieve **$2\text{–}4\times$ lower inter-token latency (`TPOT`) with 100% mathematically identical output distributions** by converting sequential HBM-bandwidth-bound single-token decode steps into parallel $K$-token target verification passes.

## 1. Exact Lossless Speculative Verification Math (Zero Quality Degradation!)
Given $K$ drafted tokens $\tilde{x}_{1..K}$ with draft probabilities $q_t(\cdot)$ and one parallel target forward pass yielding $p_t(\cdot)$ for $t \in 1..K+1$:
1. **Greedy Decoding ($T = 0$)**: Accept prefix $t = 1..m$ while $\tilde{x}_t == \arg\max p_t(\cdot)$, and **always append bonus token** $x_{m+1} = \arg\max p_{m+1}(\cdot)$ from the target's already-computed logits ($1$ to $K+1$ tokens emitted per target step!).
2. **Stochastic Sampling ($T > 0$)**: For $t = 1..K$, accept $\tilde{x}_t$ with probability $\min\!\left(1, \frac{p_t(\tilde{x}_t)}{q_t(\tilde{x}_t)}\right)$. On the **first rejection** at position $t$, sample $x_t$ from the **residual adjusted distribution**:
   $$p'_t(x) = \frac{\max\big(0,\; p_t(x) - q_t(x)\big)}{\sum_{v} \max\big(0,\; p_t(v) - q_t(v)\big)}$$
   (and if all $K$ are accepted, sample $x_{K+1} \sim p_{K+1}$).
   - **Critical Bug Guard**: Never sample rejected position $t$ directly from raw $p_t(x)$ when $T > 0$ — that biases output probabilities toward the draft model! And ensure both draft and target apply the **exact same temperature, Top-P / Min-P, and repetition penalties** before computing $p_t, q_t$!

## 2. Choosing the Right Speculative Architecture
| Method | Extra VRAM | Mean Accepted $\tau$ | Best Use Case |
| :--- | :---: | :---: | :--- |
| **`Prompt Lookup` (`PLD` / Suffix N-Gram)** | **0 MB (Training-Free!)** | $3\text{–}8$ on copy-heavy tasks | **Code editing (`Edit`/diffs), RAG quotes, summarization, JSON extraction** ($3\text{–}4\times$ instant speedup!) |
| **`Multi-Token Prediction` (`MTP`, DeepSeek-V3 / Qwen)** | Built into model ($\sim 2\%$) | $1.8\text{–}2.6$ ($1\text{–}2$ heads) | Native production serving when model was pretrained with sequential `MTP` modules |
| **`EAGLE-2` / `EAGLE-3`** | Tiny 1-layer head ($\sim 3\text{–}6\%$) | **$4.0\text{–}6.5$ (Highest!)** | **General chat, reasoning CoT, math, and coding** (`EAGLE-3` fuses multi-layer target features + train-time rollouts) |
| **Standalone Small Draft (`0.5B` $\to$ `70B`)** | Separate model + KV cache | $2.5\text{–}4.5$ | Zero head training needed when same-tokenizer sibling model exists ($10\text{–}20\times$ smaller than target) |
| **`Medusa` (Parallel Independent Heads)** | $K$ LM heads | $2.0\text{–}3.2$ | Simple single-step draft generation (weaker token-to-token dependency than autoregressive `EAGLE`/`MTP`) |

## 3. Tree Attention Verification & KV-Cache Rollback Invariants
- **Dynamic Draft Tree Verification (`EAGLE-2/3`)**: Expand top-confidence branches into a flat tree buffer of $M \in [16, 60]$ candidate nodes, construct the exact **2D causal tree ancestry mask** + **tree depth `position_ids`** (siblings at depth $d$ share identical RoPE position $t_0 + d$!), and verify all $M$ nodes in **one single target forward pass**!
- **KV-Cache Rewind / Compaction**: After accepting one winning root-to-leaf path of length $m + 1$ out of $M$ verified tree nodes, **compact/copy the winning $m + 1$ KV slots into contiguous KV cache positions** and reset `cache_seqlens += (m + 1)` before the next draft step so discarded sibling branches never pollute future attention!

## 4. The High-Batch Break-Even Trap (Mandatory Serving Guardrail!)
- Speculative decoding trades **extra target FLOPs ($M$ tokens verified vs $\tau$ accepted)** for **fewer HBM weight reads**.
- Once concurrent serving batch size $B \times M$ crosses the GPU's compute ridge point (typically $B \ge 32\text{–}64$), extra verification tokens become **compute-bound and INCREASE latency**!
- Always configure **dynamic batch-aware draft throttling** in `vLLM` / `SGLang`: scale draft depth $K$ down as active batch grows, and auto-bypass drafting (`K = 0`) when active token batch $> B_{\text{cutoff}}$.

## 5. Verification
- Assert **bitwise identical greedy output token IDs** (`T = 0`, breaking ties consistently or within BF16 matmul batch-invariance tolerance) between speculative decoding and standard autoregressive decoding, and log **Acceptance Rate $\alpha$**, **Mean Accepted Tokens/Step $\tau$**, and **Wall-Clock `tok/s` Speedup** (a high $\tau$ with an oversized slow draft model can still be net-slower!).

## Related skills
- `model-performance-improvement-guide` — Roofline batch ridge-point calculation ($I^* = \text{TFLOPs}/\text{TB/s}$).
- `positional-attention-encodings` — assigning shared depth `position_ids` across sibling tree-speculation nodes.
