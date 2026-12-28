---
name: visual-css-drift-and-dom-metrics
description: Prevent unintended CSS/layout regressions and verify live DOM geometry across desktop, tablet, and mobile viewports using Mini's visual verification pipeline (`src/execution/visual/*`).
aliases: [css-drift, dom-metrics, viewport-matrix, visual-gate]
triggers: [cssDrift, domMetrics, viewportMatrix, visualGate, visualVerifier, stripCorrectionVocabulary]
allowed-tools: Read, Grep, Glob, browser, verify_ui
---

# Visual CSS Drift & Multi-Viewport DOM Metrics (`src/execution/visual/*`)

Source-code compilation cannot detect collapsed flex containers, broken Tailwind pipelines, z-index occlusion, or unrequested CSS redesigns. Mini's 7-module visual subsystem (`src/execution/visual/{visualTask,cssDrift,domMetrics,viewportMatrix,visualGate,visualVerifier,runtimeUrl}.ts`) enforces rendered visual integrity.

## 1. Visual Task & Copy-Only Scope Classification (`visualTask.ts`)
- Classifies tasks into `visualScope` (`copy-only`, `targeted-component`, `layout-redesign`, `greenfield-ui`) using `stripCorrectionVocabulary` so bug-fix phrasing ("fix broken button text") is never misread as permission to overhaul global theme tokens.
- On `isCopyOnlyTask`, CSS mutations are flagged as scope drift.

## 2. CSS Drift & Computed DOM Geometry (`cssDrift.ts`, `domMetrics.ts`)
- **`cssDrift.ts`**: Parses stylesheet diffs to detect unrequested mutations to root CSS variables, global typography, color palettes, or container max-widths outside the task's target selector scope.
- **`domMetrics.ts`**: Measures live Playwright bounding-box `Rect` geometry (`x`, `y`, `width`, `height`), `VisualTolerance` alignment deltas, zero-area collapsed interactive elements, text-node overlap/clipping (`scrollWidth > clientWidth`), and computed background/foreground contrast ratios.

## 3. Owned Runtime Target & Viewport Matrix (`runtimeUrl.ts`, `viewportMatrix.ts`, `visualGate.ts`, `visualVerifier.ts`)
- **`resolveVerificationTarget` (`runtimeUrl.ts`)**: Verifies process ownership (`isServedByForeignProcess`) so Mini never screenshots an unrelated app occupying `:3000`; automatically boots a self-served static/dev verification server on a free ephemeral port when needed and reaps it on run exit.
- **`viewportMatrix.ts` & `visualVerifier.ts`**: Sweeps desktop (`1440x900`), tablet (`768x1024`), and mobile (`390x844` / `375x812`) viewports, feeding deterministic layout/image/overflow verdicts into `visualGate.ts` before `done()` is accepted.
