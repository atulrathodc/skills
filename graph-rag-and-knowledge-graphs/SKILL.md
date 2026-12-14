---
name: graph-rag-and-knowledge-graphs
description: Build GraphRAG and hybrid knowledge-graph retrieval pipelines — entity/relation extraction, entity resolution, community summarization (GraphRAG/LightRAG), multi-hop traversal, and incremental graph updates.
triggers: [graphrag, graph rag, knowledge graph, neo4j, lightrag, entity extraction, community detection, multi-hop retrieval, entity resolution, cypher]
aliases: [graphrag, knowledge-graphs]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# GraphRAG & Knowledge Graphs

Standard chunk-based vector RAG excels at local fact lookup ("What is X?") but fails at **global corpus synthesis** ("What are the main themes across all 500 incident reports?") and **multi-hop relational queries** ("Which services depend on libraries affected by CVE-Y?").

## 1. When to Use GraphRAG vs. Standard Hybrid RAG
- **Use Standard Hybrid RAG** when queries map cleanly to 1–5 self-contained document chunks.
- **Add GraphRAG** when answers require traversing explicit relationships (code call/import graphs, org/dependency trees, legal/financial entity networks) or summarizing themes across an entire corpus.

## 2. Extraction, Resolution & Storage
- **Typed Ontology First**: define a compact, domain-specific entity & relation schema (`Service`, `Owner`, `Incident`, `DEPENDS_ON`, `CAUSED_BY`) with structured outputs rather than unconstrained open extraction (which produces noisy, fragmented graphs).
- **Entity Resolution / Deduplication**: canonicalize aliases (`"Postgres"`, `"PostgreSQL"`, `"PG 16"`) using normalized keys + embedding similarity + LLM merge verification; unmerged duplicates destroy multi-hop recall.
- **Storage**: use SQLite/Postgres adjacency tables + recursive CTEs for <1M edges (simple, transactional), or Neo4j / Kuzu / Memgraph for deep multi-hop Cypher traversals.

## 3. Hybrid Local + Global Retrieval
- **Local / Multi-Hop Search**: extract query entities → match seed nodes via vector/lexical lookup → traverse 1–2 hops (bounded fan-out to avoid hub explosion) → return connected facts + original source chunk provenance.
- **Global Search (Community Summaries)**: cluster dense subgraphs (Leiden/Louvain) offline and pre-compute hierarchical community summaries so corpus-wide thematic queries run in seconds instead of scanning every document.
- **Incremental Updates**: track `source_doc_id` on every extracted node/edge so document edits/deletions update only affected subgraphs instead of triggering full rebuilds.

## 4. Verification
- Benchmark multi-hop and global-sensemaking queries against a strong BM25+dense+rerank baseline to prove GraphRAG actually justifies its indexing cost and latency.
- Assert every graph-derived answer still cites underlying source documents.

## Related skills
- `vector-databases-and-hybrid-search` — combining dense/sparse retrieval with graph seeds.
- `structured-outputs-and-constrained-decoding` — strict schema extraction for entities and edges.
- `rag-and-search` — chunking and grounded generation.
