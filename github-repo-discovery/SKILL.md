---
name: github-repo-discovery
description: Extract stack requirements, score candidate GitHub repositories by authority and maintenance health, and prioritize high-signal documentation and implementation files.
aliases: [repo-discovery, github-scoring]
triggers: [find reference repo, score github repos, official example repository]
allowed-tools: web_search, web_fetch, Read, Bash
argument-hint: "<library-or-stack>"
---

# GitHub Repository Discovery & Scoring Playbook

## 1. Requirement Extraction
Extract grounded query signals (`language`, `framework`, `libraries`, `apiNames`, `errorMessage`, `version`) without inventing unstated constraints.

## 2. Candidate Scoring Rubric (`src/repository/webSearch.ts`)
- **Positive Signals**: Official vendor/framework org (`+30`), active recent commits (`+20`), clear README/docs/examples (`+15`), exact language match (`+15`), framework match (`+10`), runnable test suite (`+10`).
- **Disqualifiers / Penalties**: Archived repo (`-50`), auto-generated mirror/dump (`-40`), wrong primary language (`-30`), missing README (`-20`), unmodified fork (`-15`).

## 3. File Reading Priority
Inspect files in strict signal order: `documentation / README` -> `examples / quickstarts` -> `core implementation` -> `test suites`.

## extract-context
Extract technical requirements from the task. Return JSON:
{
  "language": "primary programming language",
  "framework": "framework name or null",
  "libraries": ["lib1", "lib2"],
  "keywords": ["k1", "k2"],
  "errorMessage": "error text or null",
  "apiNames": ["api1"],
  "platform": "platform or null",
  "version": "version constraint or null"
}
Project context: {{projectContext}}
Do NOT invent values. Use null when uncertain.

## score-repos
Score these repositories for the task. Return JSON array:
[{"index": 0, "score": 85, "reasons": ["reason1", "reason2"]}]

Scoring rules:
- Official org / verified owner: +30
- Active maintenance (recent commits): +20
- Has documentation/examples: +15
- Matches requested language: +15
- Framework match: +10
- Has tests: +10
- Archived: -50
- No README: -20
- Fork without changes: -15
- Wrong language: -30
- Generated mirror: -40

Task: {{task}}

## discover-files
Select the most relevant files for this task. Return JSON array:
[{"index": 0, "reason": "why this file is needed", "priority": "high|medium|low"}]

Prioritize: documentation > examples > implementation > tests.
Only select files actually needed. Skip if documentation alone suffices.

Task: {{task}}
