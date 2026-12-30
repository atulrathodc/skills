---
name: full-and-freeze-supervised-finetuning
description: Execute Full-Parameter SFT, Layerwise Importance Sampled Adam (LISA), selective freezing, leak-freevarlen sequence packing, multi-turn tool-calling loss masking, and NEFTune regularization.
triggers: [full fine-tuning, full finetuning, full sft, lisa finetuning, layer freezing, completion only loss, sequence packing, multipack, neftune, tool calling finetuning, function calling sft]
aliases: [full-sft, full-finetuning, lisa-finetuning, tool-calling-sft, multi-turn-sft]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[sft-config, chat-template, or dataset-path]"
---

# Full-Parameter, Layer-Freezing (`LISA`) & Multi-Turn Tool SFT Playbook

Use this skill when running full-weight Supervised Fine-Tuning (FSDP2 / ZeRO-2/3), memory-efficient layerwise sampling (`LISA`), or multi-turn chat, reasoning, and agentic tool-calling SFT.

## 1. Full-Parameter SFT vs Selective Freezing & `LISA`
- **Full-Parameter SFT Precision Rule**:
  - Store master weights and AdamW first/second moments (`exp_avg`, `exp_avg_sq`) in **FP32** (or BF16 weights with **stochastic rounding** / Kahan summation!) while running forward/backward GEMMs in **BF16**. Pure naive BF16 weight updates stall at `lr = 1e-5` because `w + (-1e-5 * g) == w` under 7-bit BF16 mantissa truncation!
- **`LISA` (Layerwise Importance Sampled Adam)**:
  - Always keep `embed_tokens`, `lm_head`, and final `RMSNorm` unfrozen, and every $K$ steps randomly unfreeze only $\gamma \in \{2, 4\}$ transformer layers (freezing the other $L - \gamma$ layers and freeing their optimizer states/gradients!). Matches or beats Full-FT and LoRA on instruction tuning within LoRA-level VRAM.
- **Targeted Freeze Rules (When Not Using LISA)**: Never freeze the **top** layers while training only bottom layers on small datasets (causes output distribution mismatch); unfreeze top $N$ blocks + norm layers first.

## 2. Multi-Turn Chat & Agentic Tool-Calling Loss Masking
1. **Strict Assistant-Span Masking (`labels = -100`)**:
   - In multi-turn conversations (`system` $\to$ `user` $\to$ `assistant (thought + tool_call)` $\to$ `tool (observation)` $\to$ `assistant (final answer)`), set `labels = -100` on **all** `system`, `user`, **and** `tool` observation tokens!
   - **Never compute loss on `tool` execution outputs** (JSON API responses, compiler logs, search snippets) — training the model to predict external tool outputs teaches it to hallucinate fake tool observations inside its own assistant turns!
2. **EOS / Turn-End Token Supervision Trap**:
   - Every assistant turn **must** include its exact closing turn token (`<|im_end|>`, `<|eot_id|>`) inside the **unmasked** `labels != -100` span.
   - If `pad_token_id == eos_token_id` and your collator naively sets `labels[input_ids == pad_token_id] = -100`, it **masks out the real EOS token too**, producing a model that never stops generating until `max_tokens`! Mask padding by attention-mask index, never by `input_ids == pad_token_id`.

## 3. Leak-Free Packing, Token-Averaged Loss & `NEFTune`
- **Leak-Free Sequence Packing (`flash_attn_varlen` / `FlexAttention`)**:
  - Naive concatenation of examples into `max_seq_len` chunks without resetting `position_ids` and passing `cu_seqlens` allows Example B to attend to Example A's prompt/answer! Always use document-isolated varlen packing (`packing=True` with `DataCollatorWithFlattening` / `cu_seqlens`).
- **Token-Sum vs Sequence-Mean Loss Bias**:
  - Averaging per-sample losses equally across micro-batches weights a 10-token `"Yes."` reply $100\times$ more per token than a 1,000-token reasoning trace, biasing models toward terse replies. Normalize loss by the **global count of active target tokens (`labels != -100`) across all DP ranks** (`num_items_in_batch`).
- **`NEFTune` (Noisy Embeddings for Instruction Diversity)**:
  - Add uniform noise $\mathcal{U}(-1, 1) \cdot \frac{\alpha}{\sqrt{S \cdot d}}$ ($\alpha \in [5, 10]$) to input token embeddings during training *only* (`if self.training:`) to curb overfitting on small ($< 20\text{K}$) SFT sets (disable on exact-syntax JSON/code-only SFT if strict schema fidelity drops).

## 4. Verification
- Print decoded spans where `labels != -100` on 3 real multi-turn/tool samples **before** step 1 to visually confirm prompt/tool-result masking and presence of `<|eot_id|>` / `<|im_end|>`.
- Assert `num_unmasked_tokens > 0` on every micro-batch (`0` unmasked tokens yields `0/0 = NaN` loss, poisoning AdamW moments permanently!).

## Related skills
- `sft` — baseline SFT heuristics.
- `structured-outputs-and-constrained-decoding` — schema design for tool-calling SFT datasets.
- `fine-tuning-methods-guide` — Full SFT vs LoRA VRAM formulas.
