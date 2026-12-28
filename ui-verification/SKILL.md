---
name: ui-verification
description: Verify a RUNNING user interface actually works — page loads, key elements render, no console/network errors, and the feature round-trips.
allowed-tools: Bash, Read, Grep, Glob
---

# UI Verification

A frontend that "built" is not a working UI. Prove the running UI renders and its features work.

1. **Serve it and load it** — the frontend must be running (see `react-frontend` / `make-it-run`). `curl -s -o /dev/null -w "%{http_code}" http://localhost:<port>/` must be 200 and the HTML must reference the real bundle (`/assets/*.js`).
2. **Check the bundle loads** — curl the script/link URLs from the HTML (`<script src="...">`, `<link href="...">`). A 404 bundle = a blank page even though the server responds.
3. **Check the console/network errors** — if the framework prints them to the served log or you can run a headless browser (`browser` tool / playwright / puppeteer), capture: JS errors (blank page, "X is not defined"), failed API calls (404/500), and CORS errors.
4. **Exercise the feature end-to-end** — the UI calls the backend; confirm the round-trip works through the real UI path. Drive the ACTUAL user interaction in the browser: fill the form, click the button, see the result render (see `frontend-backend-integration`, `http-api-testing`, `runtime-verification`).
5. **Common "blank page" causes** — wrong asset base path, missing CORS, the page calling an API that 404s, or a JS error before render.
6. Only `done()` when the page loads without errors AND the requested feature is usable through the UI — proven in a real browser, not just "the frontend serves".

## ui-contract-directive
For every frontend/UI deliverable, enforce visual hierarchy, consistent spacing tokens, responsive layout across desktop (`1440x900`) and mobile (`375x812`), explicit loading/empty/error states, and zero unstyled browser-default controls.

## visual-defect-rubric
`assessVisualSanity` (`src/execution/uiVisual.ts`) flags:
- Classless raw HTML controls (`<button>`, `<input>`, `<select>`) missing styling when a CSS framework/stylesheet is active.
- Transparent background despite solid dark/light surface intent.
- Horizontal viewport overflow (`scrollWidth > innerWidth`).
- HTTP `>= 400`, blank body (`< 20` chars without active `<canvas>` `>= 120x120`), Hugging Face Space sleeping/building interstitials, and uncaught console/page errors.

## semantic-landmarks
Verify presence and non-zero bounding boxes across semantic landmarks (`header`, `nav`, `main`, `footer`, `form`, `h1`, `button`, `img`).

## ui-contract-live
UI CONTRACT (verify against the REAL rendered page, not source): categories {{categories}}. Required: clear hierarchy, responsive layout, styled navigation, visually distinct controls and inputs, coherent spacing/typography, loading/error states, consistency with the project's existing design system. Must NOT contain: browser-default buttons/inputs, raw-HTML appearance, overlapping/clipped/concatenated text, or large unused layout regions. Task: {{task}}

## browser-requirement-guidance
BROWSER verification is REQUIRED and no browser evidence ran. Open the real page(s) with the browser tool and confirm the flow, OR declare an authenticated route sweep with done(verify: { browser: { register|login: {...}, routes: ["/dashboard", ...] } }) — mini runs the sweep and records its BROWSER evidence. A build, tests, or curl do NOT satisfy a BROWSER requirement.
