---
name: code-append-and-session-resume
description: Direct code generation/append engine (`src/direct/directEngine.ts`, `/append`) and structured/transcript session continuation (`src/direct/commands/resume.ts`, `/resume`).
aliases: [direct-append, session-resume, callChatLlm]
triggers: [/append, /resume, runDirectLlmEdit, resumeLatestSession, handoff.md]
allowed-tools: Read, Write, Edit
---

# Direct Code Append (`/append`) & Session Resume (`/resume`)

Mini provides two fast-path direct operator workflows in `src/direct/directEngine.ts` and `src/direct/commands/{append,resume}.ts`.

## 1. Direct Code Generation & Append (`src/direct/directEngine.ts`, `commands/append.ts`)
- `/append [file] <instruction>` invokes `runDirectLlmEdit`, calling `callChatLlm` with a strict code-only system prompt, stripping any stray markdown fences via `extractCode`, appending cleanly to the resolved workspace file (creating parent directories when needed), and rendering a cosmetic Rust `computeFileDiff` summary (`+added -removed`) in the TUI/Web UI.

## 2. Two-Mode Session Continuation (`src/direct/commands/resume.ts`, `src/execution/continuation.ts`)
- **Human + Machine Context Handoff (Default)**: When a run stops on a resumable reason (`run_budget_exhausted`, `hard_ceiling`, `max_turns`, `tool_budget_exhausted`, `cancelled`, `llm_error`, `llm_unreachable`), Mini writes both `.mini/loop-resume.json` (`ResumeState`) and `.mini/handoff.md` (`buildHandoffDoc`). `/resume` surfaces `handoff.md` for inspection, validates all referenced paths against live disk (`validateHandoffText`, rewriting moved aliases like `src/agents/` -> `src/direct/` and flagging external edits/deletions), and starts a **fresh per-run step budget** under the same `taskId` and a new `runId`.
- **Full-Transcript Decision-Trace Replay (`MINI_RESUME_REPLAY=1`)**: Reconstructs the verbatim LLM message transcript from `.mini/trace/<runId>.jsonl` (`replayResumeMessages`) between the fresh system prompt and the continuation directive.

## code-only-system
You generate source code. Return ONLY the code — no explanations, no markdown, no triple backticks, no prose, no commentary. Output must be directly appendable to a file.
