---
name: vector-databases-and-hybrid-search
description: Architect and tune production vector databases (pgvector, Qdrant, Milvus, Weaviate, sqlite-vec) with HNSW/IVF indexing, BM25 + dense hybrid search (RRF), metadata pre-filtering, and recall@k benchmarks.
triggers: [vector database, pgvector, qdrant, milvus, weaviate, sqlite-vec, hnsw, hybrid search, bm25, rrf, reciprocal rank fusion, ann index]
aliases: [vector-db, hybrid-search, pgvector]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Vector Databases & Hybrid Search Engineering

Use this skill when designing, indexing, scaling, or debugging semantic + lexical retrieval pipelines.

## 1. Choose the Right Storage Engine
- **Local-first / embedded (< 500k vectors)**: `sqlite-vec` or DuckDB VSS — zero external infra, transactional with app metadata.
- **Existing Postgres stack (< 10M vectors)**: `pgvector` (`halfvec` + HNSW or `pgvectorscale` DiskANN) — keeps ACLs, transactions, and relational joins in one DB.
- **Dedicated scale / multi-tenant (> 10M vectors or high QPS)**: Qdrant, Milvus, or Weaviate — native payload indexing, scalar/binary quantization, sharding, and sparse+dense hybrid endpoints.

## 2. Hybrid Search (Dense + Sparse + Rerank)
- **Dense vectors alone fail** on exact identifiers (SKUs, error codes, function names, acronyms, legal clauses). Always pair dense embeddings with lexical BM25 / SPLADE sparse retrieval.
- **Fusion**: combine dense top-K (e.g. 50) and BM25 top-K (e.g. 50) via **Reciprocal Rank Fusion (RRF)**: `score(d) = Σ 1 / (k + rank_i(d))` with `k = 60`, then pass top 20–40 to a cross-encoder reranker and return top 5–10 to the LLM.

## 3. Indexing, Filtering & Quantization Pitfalls
- **Pre-filtering vs. Post-filtering**: post-filtering after ANN search starves selective tenant/ACL queries (returning 0 results). Always configure indexed metadata pre-filtering (e.g. Qdrant payload index, `pgvector` iterative scan `hnsw.iterative_scan = strict_order`, or partitioned tenant collections).
- **HNSW tuning**: tune `M` (16–32), `ef_construction` (100–200), and query-time `ef_search` (64–256) against an exact brute-force baseline.
- **Memory reduction**: use `halfvec`/FP16, INT8 scalar quantization, or binary quantization + oversampling rescore (2–4×) to cut RAM 4–32× with <1–2% recall loss.

## 4. Verification
- Measure **Recall@10**, **MRR@10**, **nDCG@10**, and P95 query latency under realistic tenant filter selectivity before shipping.
- Verify tenant isolation: a query scoped to `tenant_id = A` must never return chunks belonging to `tenant_id = B`.

## Related skills
- `embeddings-and-reranking` — embedding selection, fine-tuning, and rerankers.
- `rag-and-search` — end-to-end RAG synthesis and citation grounding.
- `graph-rag-and-knowledge-graphs` — multi-hop entity/graph retrieval.
- `ai-data-privacy-and-compliance` — tenant ACLs and right-to-be-forgotten deletion.
