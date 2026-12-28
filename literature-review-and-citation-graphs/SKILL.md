---
name: literature-review-and-citation-graphs
description: PRISMA-grade systematic scientific literature search, forward/backward citation-graph snowballing, study quality grading, and BibTeX dossier curation.
aliases: [systematic-review, citation-snowballing, prisma-literature-review]
triggers: [systematic review, literature survey, citation graph, bibtex, meta-analysis, prior literature, seminal papers]
allowed-tools: scientific_search, scientific_paper, innovation_matrix, pdf_fetch, web_search, Read, Write
---

# Systematic Literature Review & Citation-Graph Playbook

## 1. Orthogonal Query Expansion
- Formulate at least 3 complementary queries per topic: (a) canonical domain nomenclature, (b) underlying physical/biological/mathematical mechanism terms, and (c) failure-mode, benchmark, or negative-result phrasing.
- Combine `sortBy: "citations"` (to anchor seminal breakthroughs) with `sortBy: "velocity"` / `yearFrom: currentYear - 2` (to capture rapidly accelerating frontier results).

## 2. Bidirectional Citation Snowballing
- Pass top anchor identifiers (`DOI:...`, `arXiv:...`, `PMID:...`) into `scientific_paper(identifier, includeCitations: true, includeReferences: true)`:
  - **Backward references** expose shared theoretical assumptions and foundational datasets.
  - **Forward citations** expose replications, refutations, scaling extensions, and competing paradigms.

## 3. Contradiction & Evidence Grading Matrix
- Compare sample sizes, experimental resolutions, control baselines, and boundary assumptions across conflicting papers rather than averaging incompatible conclusions.
- Persist curated bibliographies via `innovation_matrix(..., saveDossier: true)` into `.mini/science/<slug>/references.bib`.
