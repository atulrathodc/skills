---
name: serving-batching-and-kv-system-optimization
description: Maximize LLM/VLM serving throughput and minimize TTFT & P99 TPOT via Continuous Batching, Chunked Prefill, Prefill-Decode (P/D) Disaggregation, Prefix/Radix KV Caching, Prompt Cache Ordering, and Hierarchical KV Offloading.
triggers: [chunked prefill, prefill decode disaggregation, pd disaggregation, distserve, mooncake, prefix cache, prompt caching, kv offloading, lmcache, serving latency, p99 tpot, ttft optimization, sarathi]
aliases: [chunked-prefill, prefill-decode-disaggregation, kv-prefix-caching, inference-serving-tuning, ttft-tpot-optimization]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[vllm|sglang|pd-disagg|prefix-cache|chunked-prefill]"
---

# Serving Systems, Chunked Prefill, P/D Disaggregation & Prefix-Cache Playbook

Use this skill when tuning production inference servers (`vLLM`, `SGLang`, `TensorRT-LLM`, `Dynamo`, `llama.cpp`, `oMLX`) to meet strict **Time-To-First-Token (`TTFT`)** and **P99 Inter-Token Latency (`TPOT` / `ITL`)** SLOs at maximum `tokens/sec/$`.

## 1. Continuous Batching + `Chunked Prefill` (Eliminating P99 Latency Stalls)
- **Why Unchunked Continuous Batching Spikes P99 `ITL`**: Inserting a new 32K-token request into an active batch pauses all in-flight streaming users for 500–2,000 ms while the GPU computes the monolithic 32K prefill!
- **`Chunked Prefill` (`Sarathi-Serve` / `vLLM --enable-chunked-prefill`)**:
  - Cap total tokens per forward iteration (`max_num_batched_tokens = 2048` to `8192`). Fill the token budget with **all active decode tokens first** (1 token each), then pack a **fixed slice of pending prefill tokens** into the remaining budget!
  - **Dual Benefit**: Active decode tokens piggyback onto the prefill chunk's weight loads (raising GEMM arithmetic intensity without stalling `ITL` $> 30\text{–}50\text{ ms}$!). Tune chunk size to slightly exceed the GPU's Roofline ridge point ($\ge 512\text{–}2048$ tokens).

## 2. Prefill-Decode (`P/D`) Disaggregation (`Mooncake` / `SGLang` / `Dynamo` / `vLLM`)
When traffic mixes long contexts ($16\text{K}–128\text{K}$) with tight interactive `TPOT < 25 ms` SLOs, colocating prefill and decode on the same GPU creates fundamental hardware conflict:
- **Split into Dedicated `Prefill` Pool + Dedicated `Decode` Pool**:
  - **Prefill Nodes (Compute-Bound)**: High `TP`, small batch, optimized for fast `TTFT` without needing huge free KV HBM reserves.
  - **Decode Nodes (Bandwidth & Capacity-Bound)**: Large batch, `DP + EP` (especially critical for large **MoE** models like DeepSeek-V3 where decode needs hundreds of concurrent tokens to amortize loading 256 routed experts!), streaming pre-computed KV blocks asynchronously over RDMA / NVLink (`NIXL` / `Mooncake Transfer Engine`)!
  - Autoscale the Prefill:Decode node ratio dynamically based on live `input_tokens : output_tokens` traffic mix.

## 3. Prefix / `RadixAttention` KV Caching & Prompt-Ordering Discipline
A cached KV prefix turns $O(S^2)$ prefill FLOPs into a near-instant HBM/DRAM lookup ($5\text{–}20\times$ lower `TTFT` and $50\text{–}90\%$ lower cost on agentic tool loops!):
- **STRICT Static-to-Dynamic Prompt Ordering Rule (1 Byte Drift Invalidates Everything After It!)**:
  ```text
  [1. Frozen System Instructions] -> [2. Sorted Deterministic Tool JSON Schemas]
  -> [3. Shared Repo/RAG Context] -> [4. Append-Only Chat & Tool Turns] -> [5. Dynamic Timestamp / Latest User Query]
  ```
- **Top 3 Silent Prefix-Cache Killers**:
  1. Injecting `Current time: 2026-12-30T17:09:31` or random UUIDs inside the top system prompt! (Move volatile metadata to the final user turn or coarse-bucket to the date if needed.)
  2. Iterating over Python `set` / unsorted dict keys when serializing tool schemas (sort tool definitions deterministically!).
  3. Mutating/rewriting middle chat history on every turn instead of compacting periodically at quantized checkpoints (`every N turns`) so turns $1..k$ hit the KV cache 100%.

## 4. Hierarchical KV Offloading & Zero-Overhead Host Scheduling
- **Tiered KV Cache (`GPU HBM` $\leftrightarrow$ `Pinned Host DRAM` $\leftrightarrow$ `NVMe / Distributed KV Pool` via `LMCache`)**: Evict multi-turn idle session KV blocks to pinned CPU RAM (PCIe Gen5 $\approx 64\text{ GB/s}$ reloads a 16K GQA KV cache far faster than recomputing prefill on busy GPUs!).
- **Async Zero-Overhead Scheduling**: Run HTTP parsing, tokenization, `Radix` prefix matching, and detokenization asynchronously on separate CPU workers/processes (`SGLang` overlap scheduler / `vLLM V1`), keeping the GPU queue 1 step ahead so inter-step GPU idle gaps drop to `< 50 µs`.

## 5. Verification
- Benchmark under realistic Poisson arrival concurrency (`QPS` sweep) rather than isolated `batch=1` loops; plot the **Pareto curve of `Throughput (tok/s/GPU)` vs `P99 TTFT` and `P99 ITL`**, and assert prefix-cache hit rate $> 80\%$ across multi-turn agent trajectories.

## Related skills
- `flash-paged-and-distributed-attention` — `PagedAttention` block tables & `RadixAttention` internals.
- `llm-routing-caching-and-cost-optimization` — semantic caching and model tier routing.
