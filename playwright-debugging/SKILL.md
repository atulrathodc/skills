---
name: playwright-debugging
description: Diagnose and eliminate flaky Playwright E2E tests using auto-waiting locators, network determinism, and trace analysis.
triggers: [playwright, flaky test, e2e flake, locator timeout, playwright trace]
aliases: [playwright, flake-fix]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
---

# Playwright Debugging & Flake Elimination

Fix the root cause of flaky E2E tests instead of papering over timing races with `waitForTimeout`.

## Root-Cause Rules

- **Ban arbitrary sleeps**: Replace `page.waitForTimeout(...)` with web-first auto-retrying assertions (`await expect(locator).toBeVisible()`, `toHaveText()`, `toHaveURL()`) or explicit `waitForResponse(...)`.
- **Resilient locators**: Prefer user-facing locators in order: `getByRole` → `getByLabel` → `getByPlaceholder` → `getByTestId`. Avoid brittle CSS chains or nth-child selectors tied to layout.
- **Wait for readiness before interacting**: When a button triggers an async API call, await the network response (`Promise.all([page.waitForResponse(...), btn.click()])`) or the resulting UI state transition before asserting downstream state.
- **Isolate test state**: Each test gets a fresh `BrowserContext` (clean cookies/localStorage/IndexedDB) and deterministic seed data so tests pass in any order and under parallel workers.
- **Debug with real artifacts**: Inspect failure traces (`npx playwright show-trace`), console errors, and failed network requests rather than guessing.
