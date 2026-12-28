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

WebMCP lets web apps expose structured tools directly to AI agents inside the user's existing authenticated browser session instead of fragile DOM scraping.

### A. Declarative API (HTML Forms)
Annotate standard HTML `<form>` elements so the browser automatically synthesizes a JSON Schema tool:
- `toolname` (required, unique per page, snake_case, e.g. `search_products`)
- `tooldescription` (required, clear natural-language summary of what the tool does and its inputs)
- `toolautosubmit` (optional boolean — omit for human-in-the-loop review before submission; add only for safe/read-only actions)
- On inputs/selects/textareas: always include `name` (never `id` alone), `toolparamtitle` (optional schema key override), and `toolparamdescription` (or associated `<label>` / `aria-description`).
- In the form `submit` handler, branch on `event.agentInvoked` and return structured JSON via `event.preventDefault(); event.respondWith(result)`.

```html
<form
  toolname="search_products"
  tooldescription="Search the product catalog by keyword, category, and max price"
  toolautosubmit
>
  <label for="q">Keyword</label>
  <input id="q" name="query" type="text" required toolparamdescription="Search keyword or SKU" />
  <select name="category" toolparamdescription="Product category filter">
    <option value="all">All</option>
    <option value="electronics">Electronics</option>
  </select>
  <button type="submit">Search</button>
</form>
```

### B. Imperative API (JavaScript / React / Next.js / Vue)
For dynamic SPA workflows that do not map to a single `<form>`, feature-detect `navigator.modelContext ?? document.modelContext` and call `registerTool(...)` (cleaning up on unmount if applicable):

```ts
const mc = (navigator as any).modelContext ?? (document as any).modelContext;
if (mc && typeof mc.registerTool === "function") {
  mc.registerTool({
    name: "add_to_cart",
    description: "Add a product SKU and quantity to the active shopping cart.",
    inputSchema: {
      type: "object",
      properties: {
        sku: { type: "string", description: "Product SKU identifier" },
        quantity: { type: "number", minimum: 1, description: "Item count to add" },
      },
      required: ["sku", "quantity"],
    },
    async execute({ sku, quantity }: { sku: string; quantity: number }) {
      return await addToCartState(sku, quantity);
    },
  });
}
```

### C. Local Testing & Live Verification in Mini
1. In Chrome, enable `chrome://flags/#enable-webmcp-testing` and restart Chrome (or launch via `mini mcp add-chrome-devtools --webmcp`).
2. Verify tools live using Mini's built-in `browser()` tool:
   - Discover & validate schemas: `{ op: "webmcp_list" }`
   - Invoke a declarative or imperative tool: `{ op: "webmcp_call", name: "search_products", args: { query: "laptop" } }`
   - Confirm zero schema errors (unique `toolname`, non-empty `tooldescription`, every input has a `name` attribute, all `required` keys exist in `properties`).

## 2. Chrome DevTools MCP (`chrome-devtools-mcp`)

Connect coding agents directly to a live Google Chrome instance for console inspection, network traffic analysis, screenshots, DOM snapshots, and performance traces.

### Quick Setup in Mini
- **One-command user-scope setup (with WebMCP flag enabled)**:
  ```bash
  mini mcp add-chrome-devtools -s user --webmcp
  ```
- **Standard MCP add (mirrors Gemini CLI)**:
  ```bash
  mini mcp add -s user chrome-devtools npx -y chrome-devtools-mcp@latest
  ```
- **Or enable per-session via env var**: `MINI_CHROME_DEVTOOLS_MCP=1`
- Once configured, Chrome DevTools MCP tools are automatically loaded in Mini under `chrome-devtools_<tool>` (e.g., `chrome-devtools_navigate_page`, `chrome-devtools_take_screenshot`, `chrome-devtools_list_console_messages`, `chrome-devtools_list_network_requests`, `chrome-devtools_performance_start_trace`).

## 3. Configuring via mini mcp CLI
Manage MCP and Chrome DevTools WebMCP servers via Mini's built-in CLI (`src/mcp/cli.ts`):
- `mini mcp list` — inspect effective user and project MCP servers.
- `mini mcp add-chrome-devtools --webmcp [--headless] [--channel canary|stable] [--browser-url <url>] [--scope user|project]` — register `chrome-devtools-mcp` with WebMCP discovery enabled and privacy defaults (`--no-usage-statistics`).
- `mini mcp add <name> <command> [args...] [--scope user|project]` / `mini mcp remove <name>`.

## 4. Automated WebMCP Schema Validation Rules
Before shipping declarative (`<form toolname="...">`) or imperative (`navigator.modelContext.registerTool`) WebMCP tools, ensure they pass `validateWebMcpTools`:
- **Unique valid names**: Every tool name must match `^[a-zA-Z0-9_-]+$` with zero duplicates across declarative and imperative registrations.
- **Required descriptions**: Every tool requires a non-empty `tooldescription` / `description`, and every form input requires a `name` attribute plus parameter description.
- **Strict JSON Schema**: `inputSchema.type` MUST be `"object"`, and every key listed in `inputSchema.required` MUST exist in `inputSchema.properties`.
