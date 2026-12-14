---
name: agent-protocols-a2a-and-ag-ui
description: Implement open agent interoperability protocols — Agent2Agent (A2A) for multi-agent discovery/delegation and AG-UI for real-time agent-to-frontend state and tool streaming alongside MCP.
triggers: [a2a, agent2agent, agent card, ag-ui, agent protocol, well-known/agent.json, multi-agent protocol, agent streaming protocol]
aliases: [a2a, ag-ui, agent-protocols]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Agent Protocols: A2A & AG-UI (Alongside MCP)

Modern production agent systems cleanly separate three protocol layers:
- **MCP (Model Context Protocol)**: Agent ↔ Tools, Data, and Resources (and **WebMCP** for in-page browser tools).
- **A2A (Agent2Agent Protocol)**: Agent ↔ Agent discovery, delegation, and async task coordination.
- **AG-UI (Agent-User Interaction Protocol)**: Agent ↔ Frontend UI streaming (messages, tool calls, state deltas, approvals).

## 1. Agent2Agent (A2A) Implementation
- **Agent Card (`/.well-known/agent.json`)**: publish capabilities (`streaming`, `pushNotifications`), authentication schemes (OAuth2/API key/mTLS), supported input/output MIME types, and explicit `skills[]` with clear IDs, descriptions, and examples.
- **Task Lifecycle**: model every delegated job as a durable `Task` with explicit states (`submitted` → `working` → `input-required` | `completed` | `failed` | `canceled`). Never block an HTTP request for multi-minute agent work — support SSE (`tasks/sendSubscribe`) or webhook push notifications.
- **Artifacts & Parts**: return typed `Part` payloads (`text`, `file`, `data` JSON) inside named `Artifact`s rather than dumping raw prose.
- **Security**: authenticate every A2A peer, enforce per-caller authorization scopes, validate task payloads, and treat remote agent responses as untrusted input.

## 2. AG-UI (Agent-to-Frontend Streaming)
- Stream typed events over SSE/WebSockets: `RUN_STARTED`, `TEXT_MESSAGE_START/CONTENT/END`, `TOOL_CALL_START/ARGS/END`, `STATE_SNAPSHOT`, `STATE_DELTA` (JSON Patch RFC 6902), and `RUN_FINISHED`/`RUN_ERROR`.
- **Shared State Sync**: send `STATE_SNAPSHOT` on reconnect and incremental `STATE_DELTA` patches during execution so the frontend stays synchronized without polling.
- **Human-in-the-Loop**: pause execution on sensitive tool calls, emit an approval event to the UI, and resume cleanly with the user's decision.

## 3. Verification
- Validate `/.well-known/agent.json` against the A2A JSON Schema and test full `submitted → working → completed` and `input-required → resumed` transitions.
- Test AG-UI client reconnection mid-stream (SSE `Last-Event-ID` or state snapshot resync) and verify zero duplicate messages or dropped tool results.

## Related skills
- `mcp-servers` — agent-to-tool MCP server implementation.
- `webmcp-and-chrome-devtools-mcp` — in-page WebMCP and live Chrome DevTools MCP.
- `ai-ux-and-streaming-interfaces` — rendering streamed agent state in web apps.
- `multi-agent` — multi-agent orchestration patterns.
