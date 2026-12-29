---
name: cinema-filmmaking-and-color-grading
description: Verified Apple Silicon cinema color grading (33^3 .cube 3D LUTs for Sony S-Log3, ARRI LogC3, Apple Log, Kodak 2383, Teal/Orange, Bleach Bypass + halation + grain + anamorphic desqueeze + 2.39:1 blanking), rational multi-track timelines (J/L-cuts, B-roll, xfade), FCPXML v1.10 / CMX 3600 EDL / OpenTimelineIO exports, and broadcast Delivery QC.
user-invocable: true
disable-model-invocation: true
category: video-production
tags: [filmmaking, color-grading, 3d-lut, kodak-2383, slog3, arri-logc3, apple-log, fcpxml, edl, opentimelineio, prores, loudnorm, video-qc]
version: 1.0.0
---

# Cinema Filmmaking, 3D LUT Color Science & NLE Timeline Mastering

## Verified Capabilities (Zero Uncompiled FFmpeg Filter Assumptions)
1. **Procedural 33³ `.cube` 3D LUTs & Camera Log Technical Transforms (`/video grade`, `/video luts`)**:
   - Built-in presets (`~/.mini/video/luts/<preset>_33.cube`, strict Adobe/Iridas `.cube` Blue-outer → Green-middle → Red-fastest ordering, applied via `lut3d=interp=tetrahedral` in `gbrpf32le`):
     - `slog3_to_rec709` (Sony S-Log3 / S-Gamut3.Cine → Rec.709)
     - `arri_logc3_to_rec709` (ARRI LogC3 EI 800 / AWG3 → Rec.709)
     - `apple_log_to_rec709` (Apple ProRes Log / BT.2020 → Rec.709)
     - `kodak_2383`, `teal_orange_cinema` (with `28°` skin-hue protection), `bleach_bypass`, `cyberpunk_neon`, `vintage_16mm`
   - Film Finishing: Linear-highlight red-orange **Film Halation**, temporal 35mm/16mm grain (`noise=c0f=t+u`), Kelvin white balance, primary EQ wheels, **Anamorphic Desqueeze** (`1.33x` / `1.5x` / `1.8x` / `2.0x`), and **Cinema Aspect Blanking** (`2.39:1` / `2.00:1` / `1.85:1`).
2. **Rational Multi-Track Timeline & J/L-Cuts (`/video timeline`)**:
   - Exact rational frame rates (`23.976` `24000/1001` .. `60` `60/1`) and SMPTE 12M NDF (`:`) / DF (`;`) timecode (`107,892` frames === `01:00:00;00` @ 29.97 DF).
   - Sample-accurate J-cuts (`audioLeadInSec`) & L-cuts (`audioLagOutSec`) via `adelay=${samples}S:all=1` + `amix=normalize=0`, B-roll cutaway / PiP lane overlays, and hierarchical `<= 8`-clip `xfade` batching.
3. **Non-Destructive NLE Interchange Exporters (`/video export-nle`)**:
   - **Apple Final Cut Pro & DaVinci Resolve FCPXML v1.10** (`.fcpxml`, strict DTD resource ordering & reduced rational frame times).
   - **CMX 3600 `.edl`** (Premiere Pro, Avid Media Composer, DaVinci Resolve).
   - **OpenTimelineIO `.otio`** (`Timeline.1` JSON).
4. **Broadcast Mastering Profiles & Delivery QC (`/video transcode`, `/video qc`)**:
   - Profiles: `prores_422_hq`, `prores_4444_alpha`, `cinema_hevc_10bit` (`-tag:v hvc1`), `social_master_h264`, `web_av1`, `webm_vp9_alpha`, `edit_proxy_720p` (`-g 1`).
   - QC Scanner: Binary ISO-BMFF `moov < mdat` faststart verifier, mod-2 compliance, VFR detection, `blackdetect`, `freezedetect`, `silencedetect`, and EBU R128 integrated LUFS & True Peak dBTP.
