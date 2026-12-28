---
name: feature-coverage-sweep
description: Run non-destructive multi-route frontend UI sweeps (Next.js, SvelteKit, Nuxt) and safe read-only OpenAPI GET probes before release sign-off.
aliases: [route-sweep, feature-sweep]
triggers: [feature sweep, multi-route verification, discoverWorkspaceRoutes, safe backend probes]
allowed-tools: browser, verify_ui, Read, Glob, Bash
---

# Non-Destructive Feature Coverage Sweep

Before signing off on multi-page web or full-stack applications (`src/verification/featureSweep.ts`):
1. **Route Discovery**: Enumerate workspace routes across Next.js App/Pages Router (`app/**/page.*`, `pages/**/*`), SvelteKit (`src/routes/**/+page.svelte`), or Nuxt (`pages/**/*.vue`).
2. **Same-Origin & Non-Destructive Guardrails**: Restrict sweeps strictly to same-origin local/preview URLs (`filterSafeSameOriginRoutes`) and skip controls matching destructive labels (`delete`, `remove`, `destroy`, `logout`, `revoke`, `reset`, `cancel subscription`, `pay`).
3. **Read-Only API Probes**: Discover `/openapi.json` or `/v3/api-docs` and probe parameterless `GET` endpoints to verify HTTP 200/2xx health and zero unhandled 500s.
