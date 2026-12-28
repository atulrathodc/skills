---
name: project-bootstrap-templates
description: Scaffold greenfield projects cleanly across Mini's 23+ built-in framework templates (Next.js, React, Vue, Svelte, Astro, NestJS, Express, FastAPI, Django, Flask, Spring, Quarkus, Gin, Tauri, Electron).
aliases: [greenfield-bootstrap, scaffold-templates]
triggers: [scaffold greenfield app, bootstrap project template, new fullstack project]
allowed-tools: Read, Write, Edit, Bash, Glob
argument-hint: "<framework>"
---

# Greenfield Project Bootstrap Playbook

When scaffolding a net-new project in an empty workspace (`src/workflow/bootstrapWorkflow.ts`):
1. **Use Official Non-Interactive Generators or Built-In Templates**: Pass `--yes` / non-interactive flags (`npm create vite@latest ...`, `npx create-next-app@latest --yes ...`, `cargo init`) so CLI prompts never hang.
2. **Supported Built-In Stacks (23+)**: `nextjs`, `react`, `vue`, `svelte`, `astro`, `remix`, `angular`, `nestjs`, `express`, `hono`, `fastapi`, `django`, `flask`, `spring`, `quarkus`, `micronaut`, `vertx`, `dropwizard`, `helidon`, `gin`, `fiber`, `tauri`, `electron`.
3. **Immediate Smoke Verification**: Install dependencies, run the real build/typecheck, and verify startup readiness before layering custom domain features on top.
