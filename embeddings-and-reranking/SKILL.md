---
name: embeddings-and-reranking
description: Select, benchmark, fine-tune, quantize, and migrate embedding models and cross-encoder rerankers (Matryoshka dimensions, binary quantization, hard-negative mining, ColBERT, Cohere/BGE/Jina reranking).
triggers: [embeddings, reranking, reranker, cross-encoder, matryoshka, mteb, colbert, bge, jina, cohere rerank, hard negative mining, contrastive learning, re-indexing]
aliases: [embeddings, reranking, retrieval-models]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Embeddings & Reranking Engineering

MTEB leaderboard rank rarely predicts performance on your proprietary domain (code, legal, medical, support tickets, multilingual). Always benchmark on your own queries.

## 1. Model Selection & Dimensionality
- **Always use matching query/document prefixes** when required by asymmetric models (e.g., `search_query:` vs `search_document:`, `Instruct: ...\nQuery:`), or cosine similarity silently collapses.
- **Matryoshka Representation Learning (MRL)**: truncate supported embeddings (e.g., 3072 → 512 or 256 dims) and re-normalize (`L2`) to cut storage and ANN latency 4–6× with minimal recall drop.
- **Late Interaction (ColBERT / ColPali)**: use token-level MaxSim when fine-grained multi-term matching or PDF/visual-document retrieval matters more than single-vector compression.

## 2. Two-Stage Retrieval + Cross-Encoder Reranking
- Retrieve top 30–100 candidates cheaply (hybrid BM25 + dense embeddings), then score `(query, chunk)` pairs jointly with a cross-encoder reranker (BGE-Reranker-v2, Jina Reranker, Cohere Rerank) to select the final top 5–10 chunks.
- Reranking typically lifts **nDCG@5 / Recall@5 by 10–25%** while costing a fraction of feeding extra irrelevant chunks to the LLM.

## 3. Domain Fine-Tuning & Hard Negatives
- When domain jargon or internal acronyms underperform, fine-tune an open embedding model using `MultipleNegativesRankingLoss` / InfoNCE with **mined hard negatives** (top-ranked wrong chunks from your current retriever — far more effective than random negatives).
- Generate synthetic `(query, positive_chunk)` pairs only if filtered for faithfulness and deduplicated against your test set.

## 4. Zero-Downtime Re-Indexing Migrations
- Store `embedding_model_id` and `embedding_version` alongside every vector.
- Never mix vectors from two different models in the same index: dual-write to a shadow index/column, backfill offline, validate Recall@10 parity, then atomically flip the read alias.

## Related skills
- `vector-databases-and-hybrid-search` — HNSW/IVF indexing, RRF fusion, and metadata pre-filtering.
- `rag-and-search` — chunking and end-to-end RAG pipelines.
- `llm-as-judge-and-eval-harnesses` — measuring retrieval & answer quality gains.
