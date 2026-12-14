---
name: webmcp-and-chrome-devtools-mcp
description: Build and debug web applications with Chrome's WebMCP (declarative HTML form tools and imperative navigator.modelContext / document.modelContext APIs) and Chrome DevTools MCP (chrome-devtools-mcp) for live Chrome inspection, network/console debugging, and performance traces.
aliases: [webmcp, chrome-devtools-mcp, chrome-mcp, web-mcp]
triggers: [webmcp, modelContext, toolname, tooldescription, chrome-devtools-mcp, chrome devtools mcp, devtools mcp, agentic web, expose web tools]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash, browser
---

# WebMCP & Chrome DevTools MCP for Web Development

Use this skill whenever building agent-ready web apps with **WebMCP** or debugging live web apps via **Chrome DevTools MCP**.

## 1. WebMCP — Exposing Structured Tools Inside Web Apps
- **Declarative API (HTML Forms)**: annotate `<form>` with `toolname` (unique snake_case), `tooldescription`, and optional `toolautosubmit` (omit for human-in-the-loop review). Every input must have a `name` attribute (not just `id`), plus `toolparamtitle` / `toolparamdescription` (or `<label>` / `aria-description`). Handle `event.agentInvoked` and `event.preventDefault(); event.respondWith(result)` in the `submit` handler.
- **Imperative API (JavaScript / SPA)**: feature-detect `const mc = navigator.modelContext ?? document.modelContext` and call `mc.registerTool({ name, description, inputSchema, execute })` for dynamic non-form workflows.
- **Local Testing**: enable `chrome://flags/#enable-webmcp-testing`, restart Chrome, and inspect with `navigator.modelContextTesting.listTools()` or Mini's `browser()` ops `{ op: "webmcp_list" }` and `{ op: "webmcp_call", name, args }`.

## 2. Chrome DevTools MCP (`chrome-devtools-mcp`)
- Official open-source MCP server connecting coding agents to live Chrome tabs for clicking, typing, navigation, screenshots, console logs, network inspection, and performance traces.
- **Setup in Mini**:
  - `mini mcp add-chrome-devtools -s user --webmcp`
  - or `mini mcp add -s user chrome-devtools npx -y chrome-devtools-mcp@latest`
  - or per-session env var `MINI_CHROME_DEVTOOLS_MCP=1`

## Related skills
- `mcp-servers` — building and wiring general MCP servers.
- `interactive-ui-browser-verification` — live browser UI verification.
- `agent-protocols-a2a-and-ag-ui` — A2A and AG-UI agent interoperability.
