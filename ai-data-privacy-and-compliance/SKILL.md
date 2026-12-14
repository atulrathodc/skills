---
name: ai-data-privacy-and-compliance
description: Enforce data privacy, tenant isolation, PII tokenization, zero-data-retention (ZDR) inference, audit logging, and right-to-be-forgotten deletion across RAG, vector stores, caches, and LLM APIs.
triggers: [ai privacy, zdr, zero data retention, tenant isolation, acl retrieval, pii tokenization, gdpr, hipaa, eu ai act, soc2, right to be forgotten, ai governance, ai compliance]
aliases: [ai-privacy, ai-compliance, ai-governance]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# AI Data Privacy, Tenant Isolation & Compliance

Enterprise AI deployments fail security reviews most often on **cross-tenant RAG leakage**, **unredacted PII sent to third-party APIs**, and **undeletable data in vector indexes/caches**.

## 1. Tenant & Document-Level ACL Isolation in RAG
- **Mandatory query-time ACL enforcement**: store `tenant_id` and `allowed_principals` / `acl_groups` as indexed metadata on every vector chunk and BM25 document, and inject the authenticated caller's security filter at the retrieval layer *before* ranking — never ask the LLM to "ignore unauthorized documents" in a prompt.
- **Permission sync**: propagate source-system ACL revocations (Google Drive, SharePoint, Jira, RBAC role changes) promptly to the search index.
- **No cross-tenant caches**: namespace exact caches, semantic caches, and provider context caches strictly by `tenant_id` (and `user_id` when documents are user-scoped).

## 2. PII/PHI Protection & Zero Data Retention (ZDR)
- Verify enterprise **Zero Data Retention (ZDR)** and "no training on customer data" contracts on every external LLM/embedding/reranker provider before sending regulated data.
- For high-sensitivity fields (SSNs, MRNs, account numbers), **vault & tokenize** (`<PERSON_1>`, `<ACCT_1>`) before inference and detokenize only on the way back to the authorized caller.
- Redact secrets and PII from application logs, OpenTelemetry traces, and evaluation datasets.

## 3. Right-to-Be-Forgotten (GDPR / CCPA) & Auditability
- Maintain deterministic provenance (`source_doc_id` → chunk IDs) so deleting a user or document removes it atomically from **primary DB, vector index, BM25 index, graph store, and caches**.
- Log immutable audit records (who invoked which model/tool, timestamp, document IDs accessed, approval decisions) without storing raw sensitive payloads.

## 4. Verification
- Write automated **cross-tenant isolation tests** (User A queries for a unique canary string owned by User B → 0 hits, 0 leakage in LLM output).
- Test end-to-end deletion: delete a canary document and assert 0 hits across vector, lexical, and cache layers.

## Related skills
- `guardrails-and-content-moderation` — runtime PII scrubbing and input/output filters.
- `vector-databases-and-hybrid-search` — indexed metadata pre-filtering for ACLs.
- `authorization-and-multitenancy` — backend RBAC/ABAC patterns.
