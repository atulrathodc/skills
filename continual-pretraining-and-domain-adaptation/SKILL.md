---
name: continual-pretraining-and-domain-adaptation
description: Run domain Continual Pre-Training (CPT / DAPT), replay-buffer anti-forgetting mixes, WSD learning-rate re-warming, subtoken-mean vocabulary extension, and ABF/YaRN long-context extension fine-tuning.
triggers: [continual pretraining, continual pre-training, cpt, dapt, domain adaptation, vocabulary extension, resize_token_embeddings, long context finetuning, context extension, replay buffer]
aliases: [continual-pretraining, cpt, domain-adaptation, vocab-extension-finetuning, context-extension-finetuning]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[domain-corpus, new-vocab, or target-context-len]"
---

# Continual Pre-Training (CPT), Vocab Extension & Long-Context Adaptation

Use this skill when injecting massive new domain knowledge (biomedical, legal, financial, proprietary codebases), adapting to an underrepresented human language, extending the tokenizer vocabulary, or expanding a model's context window (e.g., `8K -> 128K/1M`).

## 1. Domain Continual Pre-Training (`CPT` / `DAPT`) & Anti-Forgetting Replay
- **When CPT Beats SFT**: SFT teaches *how to answer* using knowledge already inside the base weights; `CPT` (causal next-token loss over all unmasked document tokens) teaches *new domain representations, terminology, and world/code structure* from billions of raw unlabeled tokens.
- **Mandatory Replay Buffer (`5% – 15%`)**:
  - Training 100% on narrow domain text induces **catastrophic forgetting** of reasoning, math, and general English/code syntax within a few billion tokens.
  - Always interleave **10–15% high-quality general pretraining mix** (plus **2–5% general instruction/SFT formatting data** if continuing from an Instruct checkpoint or running a WSD annealing phase!).
- **Learning-Rate Re-Warming Rule**:
  - Never start CPT at pretraining peak LR (`3e-4`) — huge initial updates shatter converged weights ("stability gap").
  - Use $5\text{–}10\%$ linear warmup to **`1e-5 – 5e-5`** ($\approx 1/5$ to $1/10$ of pretraining peak LR) with cosine or **WSD (Warmup-Stable-Decay)** decay, matching weight decay (`0.1`) and gradient clipping (`1.0`).

## 2. Tokenizer & Vocabulary Extension Fine-Tuning
Only extend the tokenizer if domain fertility exceeds $> 2.5\times$ tokens/word (e.g., CJK/Indic scripts, SMILES chemistry, custom AST tokens) **and** you have $\ge 1\text{B}+$ CPT tokens to train the new embeddings:
1. **Pad Vocab Size for Tensor Cores**: Call `model.resize_token_embeddings(len(tokenizer), pad_to_multiple_of=64)` (or `128`).
2. **Subtoken-Mean Embedding Initialization (NEVER Random Gaussian!)**:
   - Default random initialization of added rows in `embed_tokens` and `lm_head` causes massive step-0 logit spikes and KL divergence!
   - Initialize each new token $t_{\text{new}}$ as the **mean of the existing base embeddings of its constituent old subword tokens** $E[t_{\text{new}}] = \frac{1}{|S|}\sum_{s \in \text{old\_tokenize}(t_{\text{new}})} E[s]$ (for both `embed_tokens` and untied `lm_head`).
3. **Two-Stage Unfreeze**: Warm up `embed_tokens` + `lm_head` alone for 500–2,000 steps (or use differential LR: `5e-5` on embeddings/head, `1e-5` on transformer blocks) so noisy new token gradients don't corrupt attention layers.

## 3. Long-Context Extension Fine-Tuning (`ABF` / `YaRN` + Document Masking)
- **RoPE Base Shift (`ABF` Adjusted Base Frequency)**: Increase `rope_theta` (e.g., `10_000 -> 500_000` or `10_000_000`) or apply `YaRN` frequency scaling *before* running 1B–5B tokens of long-context CPT (`60%` long documents $\ge 32\text{K}\text{–}128\text{K}$ mixed with `40%` short multi-length sequences so short-context benchmarks don't regress!).
- **Intra-Document Causal Masking (`cu_seqlens` Document Boundary Reset)**:
  - When packing multiple shorter documents into a `64K`/`128K` training window, **reset `position_ids` to `0` at every `<eos>` boundary AND pass `cu_seqlens` to `flash_attn_varlen_func` (or `FlexAttention` `doc_id[q] == doc_id[kv]`)**! Allowing cross-document attention across `<eos>` trains the model on fake cross-document dependencies and corrupts real long-range retrieval.

## 4. Verification
- Track domain validation perplexity **alongside** general perplexity (WikiText / code canary) every $N$ steps.
- For long-context extension, run a multi-depth **Needle-in-a-Haystack (`NIAH`)** / RULER probe across $0\%..100\%$ document depths and context lengths up to $L_{\text{target}}$.

## Related skills
- `positional-attention-encodings` — `YaRN`, `NTK`, and `Llama-3` RoPE scaling equations.
- `flash-paged-and-distributed-attention` — `Zigzag Ring Attention` and `Ulysses` for `128K+` sequence training.
- `full-and-freeze-supervised-finetuning` — SFT stage immediately following CPT.
