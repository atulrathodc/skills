# Mini Skills Repository

A modular library of reusable `SKILL.md` playbooks automatically synced and loaded by **Mini** (`~/.mini/skill-repos/`).

## Skill Format

Each skill lives in `<skill-name>/SKILL.md` with YAML frontmatter:

```markdown
---
name: my-skill
description: Concise summary of when and how to use this skill.
triggers: [keyword1, keyword2]
aliases: [short-name]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
argument-hint: "[optional-arg]"
---

# Skill Title

Actionable instructions, checklists, and guardrails...
```

### Supported Frontmatter Fields

| Field | Purpose |
| :--- | :--- |
| `name` | Canonical slug (matches directory name). |
| `description` | One-line summary used for metadata ranking and `/skills` discovery. |
| `triggers` | Explicit keywords that boost automatic skill selection when present in a task. |
| `aliases` | Alternative short names accepted by `/<alias>` and `skill("<alias>")`. |
| `allowed-tools` | Optional tool whitelist when the skill runs. |
| `argument-hint` | Optional usage hint shown in slash-command palettes. |
| `user-invocable` | Defaults to `true`. Set `false` for internal/model-only policy skills. |
| `disable-model-invocation` | Set `true` if a skill should only be invoked explicitly via `/<name>`. |

## Using Skills in Mini

- **CLI / TUI**: Type `/skills` (or `/skills <filter>`) to browse, `/skills sync` to pull updates, or `/<skill-name> [args]` to invoke directly.
- **Web & Desktop App**: Open **Customizations** in the left sidebar to search, preview, sync, and launch any skill directly into chat.
- **Automatic**: Mini ranks skills by metadata + workspace stack and injects top matches automatically.

## Skill Categories

- **Developer Workflow & Git**: `code-review`, `pr-description`, `commit-message`, `changelog-generation`, `git-workflow`, `git-recovery`, `merge-conflict-resolution`, `release-and-versioning`
- **Backend, APIs & Data**: `api-design`, `openapi-specification`, `stripe-integration`, `redis-patterns`, `kafka-event-streaming`, `postgres-performance`, `sqlite-local-first`, `sql-query-optimization`, `database-migrations`, `api-rate-limiting-client`, `graphql-and-rpc`, `websocket-realtime`
- **Frontend, UI & Quality**: `frontend-design`, `react-frontend`, `nextjs-app-router`, `tailwind-css`, `accessibility-audit`, `seo-and-metadata`, `playwright-debugging`, `browser-e2e-verification`, `visual-regression`
- **Debugging, Reliability & Security**: `root-cause-debugging`, `memory-leak-debugging`, `regex-engineering`, `security-review`, `auth-security-hardening`, `concurrency-safety`, `incident-response`, `observability`
- **Frameworks & Platforms**: Node.js, FastAPI, Django, Spring Boot, Go, Rust (Axum/Actix), Electron, Tauri, iOS/SwiftUI, Android, Flutter, React Native, Expo
- **AI, LLM & MLX Engineering**: `mlx`, `mlx-lm`, `mlx-lora`, `mlx-qlora`, `mlx-grpo`, `mlx-pretraining`, `apple-silicon-optimization`, `llm-evaluation`, `rag-and-search`, `mcp-servers`, `webmcp-and-chrome-devtools-mcp`, `agent-protocols-a2a-and-ag-ui`, `agent-engineering`, `local-model-execution`, `structured-outputs-and-constrained-decoding`, `context-engineering`, `prompt-engineering-and-versioning`, `vector-databases-and-hybrid-search`, `embeddings-and-reranking`, `graph-rag-and-knowledge-graphs`, `llm-observability-and-tracing`, `llm-routing-caching-and-cost-optimization`, `guardrails-and-content-moderation`, `llm-as-judge-and-eval-harnesses`, `agent-state-and-durable-workflows`, `ai-sandbox-and-code-execution`, `realtime-voice-and-multimodal-agents`, `edge-and-on-device-ai`, `ai-data-privacy-and-compliance`, `ai-ux-and-streaming-interfaces`
- **Internal Agent Policies**: `completion-gate-nudges`, `verification-nudges`, `shell-edit-policy`, `debugging-directives`
- **Mini Runtime, Verification, Multi-Agent & Lifecycle Playbooks**: `browser-and-canvas-automation`, `done-summary-and-verify-contract`, `mobile-app-development-playbook`, `mobile-android-freshness-and-qa`, `three-coder-webgl-pipeline`, `deploy-self-healing`, `wiad-issue-investigation-and-verify`, `atomic-transactions-and-rollback`, `mutation-testing-and-survivors`, `api-contract-intelligence`, `code-graph-impact-and-cycles`, `database-query-and-migration-safety`, `policy-authoring-and-remedy`, `external-change-reconciliation`, `project-effort-estimation`, `app-type-verification-strategies`, `llm-capability-and-routing-tuning`, `ui-verification-specialist`, `root-cause-hypothesis-falsification`, `independent-adversarial-test-analyst`, `independent-code-review-rubric`, `browser-qa-flow-authoring`, `feature-coverage-sweep`, `incident-remediation-and-rollback`, `mission-forensic-evidence-export`, `engineering-platform-cli-playbook`, `declarative-markdown-workflows`, `lifecycle-hooks-configuration`, `engineering-memory-adr-and-fixes`

## Mini Full-Repository Subsystem & Engine Playbooks

- **Multi-Language & Reviewer Gates**: `multi-language-engineering-profiles`, `enterprise-reviewer-agent`, `independent-code-review-rubric`
- **Runtime Profiling, Resilience & Evidence**: `event-loop-and-ink-render-profiler`, `resource-budgets-and-resilience`, `unified-evidence-engine-and-confidence`, `failure-taxonomy-and-escalation`
- **Visual Drift, Guards & Continuation**: `visual-css-drift-and-dom-metrics`, `dependency-and-port-conflict-recovery`, `clarify-ledger-and-context-anchors`, `goal-controller-and-stateful-workflows`, `remote-ssh-and-runtime-resource-leases`, `code-append-and-session-resume`
- **Native, Mobile, Rust & Desktop Surfaces**: `mini-companion-mobile-client`, `native-swift-direct-daemon`, `mini-rs-rust-crates-architecture`, `mini-antigravity-web-and-electron-ui`
- `animation-playground` — Interactive HTML5/CSS/WAAPI/rAF motion playground with local preview server.
- `backend` — Minimal zero-dependency Node.js HTTP REST, health-probe, and graceful-shutdown backend playbook.
- `scientific-research-and-discovery` — Autonomous multi-domain scientific research, literature synthesis, contradiction mining, falsifiable hypothesis generation, and innovation discovery across Physics, Math, CS/AI, Biology, Medicine, Chemistry, Materials, Climate, Engineering, and Patents.
- `literature-review-and-citation-graphs` — PRISMA-grade systematic scientific literature search, forward/backward citation-graph snowballing, study quality grading, and BibTeX dossier curation.
- `hypothesis-generation-and-falsification` — Formulate mechanistic, Popperian falsifiable scientific hypotheses ($H_0$ vs $H_1$) from literature anomalies and test them via discriminating predictions and experiments.
- `cross-domain-innovation-and-prior-art` — Cross-disciplinary mechanism transfer, white-space discovery, TRIZ contradiction resolution, and academic/patent prior-art novelty auditing.
- `computational-science-and-simulation` — Verify scientific hypotheses, physical scaling laws, chemical/biological models, and mathematical conjectures through reproducible numerical simulations and symbolic/statistical checks.
