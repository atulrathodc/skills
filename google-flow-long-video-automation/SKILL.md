---
name: google-flow-long-video-automation
description: Automate Google Flow (labs.google/fx/tools/flow) to generate multi-shot Veo 3.1 videos by alternating back and forth between Project Gallery Veo 3.1 - Lite generation and Scenebuilder (hover clip -> More ⋮ -> Add to Scene without Omni 1.2 Flash re-rendering), plus smooth local Apple Silicon ffmpeg stitching.
user-invocable: true
category: video-automation
tags: [google-flow, veo-3.1, scenebuilder, long-video, video-stitching, ffmpeg, human-automation, manual-mode]
version: 1.0.0
---

# Google Flow Long-Video Automation (`Veo 3.1 - Lite` ↔ `Scenebuilder`)

## Overview
Generates cohesive, smooth long-form `.mp4` videos from Google Flow (`labs.google/fx/tools/flow`) by planning forward-only (`standalone_forward`) shots under a locked **Visual Bible**, alternating back and forth between **Project Gallery Veo Generation** and **Scenebuilder Native Non-Re-Rendering Assembly**, and producing a smooth velocity-matched master `.mp4` on Apple Silicon.

## Core Two-Mode Alternation Workflow (Mandatory)
1. **How to Switch Back to Veo (Project Gallery / Clip Generation Mode)**:
   - Before submitting every new shot (Shot 1, Shot 2, ..., Shot N), ensure Google Flow is in the **Project Gallery** view (exit Scenebuilder if active) and verify the generator model selector is set to **`Veo 3.1 - Lite`** (or requested `Veo 3.1 - Fast` / `Veo 3.1 - Quality`) **instead of `Omni 1.2 Flash`**.
   - If Flow auto-switched to `Omni 1.2 Flash`, click the model selector as a real human and select **`Veo 3.1 - Lite`** (or `Continue with Veo`).
2. **Native Scenebuilder Stitch Without Omni Re-Render (`More (⋮) → Add to Scene`)**:
   - Once the second Veo clip finishes generating (and as each subsequent Veo clip completes), **hover over each generated Veo clip in the Project Gallery**, click **More (`⋮`)** → **`Add to Scene`** to stitch the clips together directly in **Scenebuilder** *without* re-rendering them through `Omni 1.2 Flash`.
   - When additional shots remain, switch back from **Scenebuilder** to **Project Gallery + `Veo 3.1 - Lite`** and repeat back and forth across all `N` shots.
3. **Deduplication & Local Smooth Master Stitch**:
   - Open a clean Flow project on Shot 1 (zero previous-story contamination).
   - Deduplicate every harvested clip by cryptographic `SHA-256` and auto-trim accidental cumulative extensions (`duration >= expected * 1.72`) to only the forward tail.
   - Normalize all clips to uniform resolution, CFR, `yuv420p`, and stereo `48kHz` AAC (synthesizing `anullsrc` on silent clips) and stitch with `0.24s` `xfade` + `acrossfade` (`+faststart`) via Apple Silicon `ffmpeg`.

## Commands & Advisory
- Advise **Manual Mode** (`✋ manual` — `/mode manual` or `--manual`) before running.
- Run via `/flow <topic> [--duration 48] [--aspect 16:9|9:16] [--veo "Veo 3.1 - Lite"] [--manual]` or `/automate flow <topic>`.
