---
name: google-flow-long-video-automation
description: Automate Google Flow inside Mini's Built-in Browser + UI Specialist (with /flow login persistent session, zero --no-sandbox warnings, 5-tier CORS-immune MP4 harvesting, and Veo 3.1 - Lite <-> Scenebuilder More ⋮ -> Add to Scene stitching).
user-invocable: true
disable-model-invocation: true
category: video-automation
tags: [google-flow, veo-3.1, scenebuilder, builtin-browser, ui-specialist, long-video, ffmpeg, manual-mode]
version: 2.0.0
---

# Google Flow Long-Video Automation (`Veo 3.1 - Lite` ↔ `Scenebuilder` in Mini's Built-in Browser)

## Overview
Generates cohesive, smooth long-form `.mp4` videos on Google Flow (`labs.google/fx/tools/flow`) inside **Mini's Built-in Browser + Antigravity UI Specialist** (`persist:mini-browser` in `~/.mini/browser-session`, zero `--no-sandbox` banner). If Google Flow redirects to `/about` or requires Google sign-in, Mini immediately prompts the user to sign in once inside the Built-in Browser and saves the login persistently for all future runs.

## Core Workflow & Safeguards
1. **Persistent Login (`/flow login`) & Interactive User Prompts**:
   - Run `/flow login` anytime (or answer Mini's automatic sign-in prompt during `/flow <topic>`) to sign into Google inside Mini's Built-in Browser.
   - Mini rejects `/about` landing-page promo `<video>` elements (`isValidGalleryVeoClipCard`) so marketing videos are never mistaken for generated Veo clips.
2. **Two-Mode Alternation (`Veo 3.1 - Lite` ↔ `Scenebuilder`)**:
   - Before each shot, switch back to **Project Gallery + `Veo 3.1 - Lite`** (never leaving the composer on `Omni 1.2 Flash`).
   - Once Clip 2+ finishes rendering, hover each clip card and click **More (`⋮`) → `Add to Scene`** so clips assemble in **Scenebuilder** with zero `Omni 1.2 Flash` re-rendering.
3. **5-Tier Resilient Raw MP4 Harvester**:
   - Harvests completed Veo `.mp4` bytes via: (1) `data:` URI decode, (2) CORS-safe in-page `fetch` (`credentials: "omit"` first for `blob:` & signed GCS URLs, then `"include"`), (3) Node direct HTTP stream fetch (immune to browser CORS, signed-URL & cookie-authenticated modes + `PerformanceResourceTiming` re-probe), (4) Google Flow UI Download (`Hover card → Download` or `More ⋮ → Download → Original size (720p)` into `~/.mini/automation/downloads`), and (5) interactive `ui.askQuestion` user-assist prompt if a clip is still rendering or needs a manual click.
4. **SHA-256 Deduplication & Local Smooth Master Stitch**:
   - Deduplicates clips by `SHA-256`, trims accidental cumulative extensions (`>= 1.72x`), and stitches a uniform CFR stereo `48kHz` AAC `+faststart` master `.mp4` via Apple Silicon `ffmpeg`.
