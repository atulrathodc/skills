---
name: ai-ux-and-streaming-interfaces
description: Design and engineer responsive AI-native web/mobile/desktop UIs — SSE/NDJSON token streaming, progressive Markdown/code rendering, tool-call timelines, inline citations, cancellation, and human-in-the-loop confirmation cards.
triggers: [ai ux, streaming ui, sse streaming, token streaming, chat ui, tool call ui, citation cards, human in the loop ui, vercel ai sdk, optimistic ui, markdown streaming]
aliases: [ai-ux, streaming-ui, agent-ui]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, browser
---

# AI UX & Streaming Interfaces

Great AI products feel **instant, transparent, and steerable** — even when the underlying agent takes 15 seconds across multiple tools.

## 1. Resilient Streaming Transport
- Use **SSE (`text/event-stream`)** or **NDJSON** over `fetch` + `ReadableStream` with `AbortController` so users can **Stop / Cancel** generation immediately (propagating abort to cancel upstream LLM/tool execution and stop billing).
- Buffer and render tokens on `requestAnimationFrame` (or 16–32ms batches) instead of re-rendering React state on every single chunk to prevent layout thrash and high CPU.
- Handle partial/incomplete Markdown cleanly during streaming (unclosed code fences, partial tables, split LaTeX `$...$`) without flickering or broken DOM trees.

## 2. Transparent Agent Progress & Steerability
- **Tool & Step Timelines**: show concise, human-readable status pills for active steps (e.g., *"Searching docs…"*, *"Running tests…"*) with collapsible detail drawers — never dump raw JSON tool payloads into the main conversation stream.
- **Human-in-the-Loop Approval Cards**: for mutating/external actions (send email, run destructive command, book/purchase), render a clear, editable confirmation card showing exact target, action, and side effects with Approve / Edit / Reject controls.
- **Smart Auto-Scroll**: follow the bottom of the stream *only* while the user is pinned to the bottom; immediately stop hijacking scroll if the user scrolls up to read earlier output, showing a "Jump to latest" pill instead.

## 3. Trust, Citations & Error Recovery
- Render clickable inline citation chips linked directly to source excerpts/documents so users can verify claims in one click.
- Provide crisp, actionable recovery states on timeouts, rate limits, or partial tool failures (Retry, Continue from last step, Switch model) without wiping the user's prompt or partial output.

## 4. Verification
- Verify in a live browser (`browser()`): stream a long response with code blocks + tables + tool calls, test mid-stream **Stop/Cancel**, verify scroll-up does not snap back, and confirm zero console errors or mobile horizontal overflow.

## Related skills
- `agent-protocols-a2a-and-ag-ui` — AG-UI streaming event protocol.
- `interactive-ui-browser-verification` — live browser UI verification.
- `webmcp-and-chrome-devtools-mcp` — exposing page tools to agents and debugging live Chrome tabs.
