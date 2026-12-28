---
name: animation-playground
description: Interactive HTML5, CSS keyframe, Web Animations API, and requestAnimationFrame motion playground with zero-dependency local preview server.
aliases: [css-animation-lab, motion-playground]
triggers: [animation playground, keyframes, web animations api, spring easing, motion preview]
allowed-tools: Read, Write, Edit, Bash, browser
---

# Interactive Animation Playground

Reference playbook and bundled working assets (`index.html`, `server.js`, `package.json`) for building, previewing, and tuning 60fps CSS/WAAPI/Canvas micro-interactions and physics easings.

## 1. Performance & Compositor Discipline
- Animate GPU-composited properties (`transform`, `opacity`, `clip-path`, `filter`) and respect `@media (prefers-reduced-motion: reduce)`.
- Drive continuous spring or particle motion via `requestAnimationFrame((ts) => ...)` using frame-delta `(ts - prevTs) / 1000` clamping (`Math.min(dt, 0.05)`) so tab-switch spikes never teleport elements.

## 2. Live Browser Verification
- Serve the playground on an ephemeral local port (see bundled `server.js`) and verify live motion with `browser(url, actions)` capturing two frames `300-500ms` apart plus `bbox` / `assert_js` state checks.
