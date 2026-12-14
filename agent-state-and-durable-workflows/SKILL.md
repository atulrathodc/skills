---
name: agent-state-and-durable-workflows
description: Build crash-resilient, long-running AI agent workflows with step checkpointing, idempotent tool execution, human-in-the-loop pause/resume interrupts, and deterministic replay (Temporal, LangGraph, Inngest, SQLite).
triggers: [durable workflow, durable execution, checkpointing, temporal, langgraph, inngest, idempotent tools, human in the loop, agent state, crash recovery, resume workflow]
aliases: [durable-agents, agent-workflows, checkpointing]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Agent State & Durable Workflows

Multi-step agents that run for minutes or hours — or wait on humans/webhooks — must survive process restarts, provider 5xx outages, and network drops without losing progress or duplicating side effects.

## 1. Explicit State Machines & Checkpointing
- Persist an explicit, serializable `RunState` (`run_id`, `step_index`, `status`, `messages`, `artifacts`, `pending_approval`, `retry_budget`, `updated_at`) after every completed LLM turn or tool call (Temporal workflows, LangGraph checkpointers, Inngest steps, or transactional SQLite/Postgres).
- Treat the state store as the single source of truth; keep worker processes stateless so any worker can resume a checkpointed run.

## 2. Idempotent Tool Execution (Prevent Duplicate Side Effects)
- Attach a deterministic `idempotency_key = hash(run_id, step_index, tool_name, canonical_args)` to every external write tool (creating tickets, sending emails, charging payments, deploying resources).
- Separate **read/compute activities** (safe to retry freely with exponential backoff + jitter) from **mutating side-effect activities** (must check idempotency key or prior receipt before executing).
- Never retry blindly on non-retryable errors (`400`, `401`, `403`, schema validation failures) — fail fast or route to a repair step.

## 3. Human-in-the-Loop Interrupts & Timeouts
- Implement approval gates as durable **suspend/resume interrupts** (persist state, release worker resources, emit UI/webhook notification, and resume when the approval token arrives — even hours later).
- Enforce explicit wall-clock TTLs, max-step ceilings, and dead-letter escalation for stalled runs.

## 4. Verification
- Run a **kill-and-resume chaos test**: terminate the worker mid-workflow after step 2, restart, verify step 1 and step 2 are NOT re-executed (zero duplicate external writes), and confirm the workflow finishes cleanly from step 3.

## Related skills
- `agent-engineering` — bounded agent loop architecture.
- `agent-protocols-a2a-and-ag-ui` — async task lifecycles and frontend state sync.
- `resilience` — retries, circuit breakers, and timeouts.
