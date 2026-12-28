---
name: browser-qa-flow-authoring
description: Author declarative .mini/qa-flows/*.json browser E2E flows and export @playwright/test specifications using Mini's BrowserQaEngine (/qa).
aliases: [qa-flows, playwright-spec-export]
triggers: [/qa, .mini/qa-flows, BrowserQaEngine, SpecGenerator]
allowed-tools: Read, Write, Edit, Bash, browser
argument-hint: "[flow-name]"
paths: [".mini/qa-flows/**/*.json"]
---

# Declarative Browser QA Flows & Playwright Export (`/qa`)

## 1. `.mini/qa-flows/<flow>.json` Schema (`src/qa/types.ts`)
Define repeatable user journeys with `name`, `baseUrl`, and ordered `steps` using `BrowserActionType`:
- `GOTO` (`url`), `CLICK` (`selector`), `FILL` (`selector`, `value`), `PRESS` (`key`), `ASSERT_VISIBLE` (`selector`), `ASSERT_TEXT` (`selector`, `text`), `SCREENSHOT` (`name`).

## 2. Execution & `@playwright/test` Codegen
- Run `/qa` (`BrowserQaEngine`, throttled via `MINI_QA_CONCURRENCY`, default `2`) to capture pass/fail results, console/`pageerror` logs, and `.mini/qa-results/` screenshots.
- Use `SpecGenerator` to compile stabilized JSON flows into permanent `@playwright/test` `.spec.ts` files using resilient `data-testid`, role, or accessible label selectors.
