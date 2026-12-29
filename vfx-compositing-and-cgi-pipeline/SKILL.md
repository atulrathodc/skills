---
name: vfx-compositing-and-cgi-pipeline
description: Verified Apple Silicon VFX compositing (chroma key + despill + Light-Wrap, luma key & stock VFX blending, animated showreel breakdown wipes, lens VFX, optical-flow slow-motion, 2-pass native Apple Vision camera stabilization) and CGI 3D pipelines (frame-sequence auditing, ProRes 4444 16-bit alpha assembly, CoreText Studio Dailies HUD, multi-pass AOV compositing, and Blender Metal GPU rendering).
user-invocable: true
disable-model-invocation: true
category: vfx-cgi
tags: [vfx, compositing, chroma-key, light-wrap, optical-flow, vision-stabilization, cgi, prores-4444, aov, blender-metal]
version: 1.0.0
---

# VFX Compositing, Native Vision Stabilization & CGI 3D Pipeline

## Verified Capabilities on Apple Silicon
1. **Chroma Key, Despill & Light-Wrap (`/video key`)**:
   - `chromakey` in `yuva444p` + `despill` (green/blue) + `alphaextract` Gaussian feather/choke + blurred background **Light-Wrap** edge spill + straight-RGB `overlay=format=rgb`.
2. **Stock VFX Blending, Breakdown Wipes & Lens VFX (`/video stock-vfx`, `/video wipe`, `/video vfx`)**:
   - Black-BG stock VFX compositing (`screen`, `addition`, `lighten`, `lumakey`).
   - Animated VFX Showreel Breakdown Wipe (`blend=all_expr` cosine sweep with illuminated 3px divider bar + Retina `CoreText` pass labels).
   - Lens & Camera VFX: `anamorphic_bloom`, `chromatic_aberration`, `camera_shake`, `motion_trail`, `rgb_glitch`.
3. **Optical-Flow Time Remapping & 2-Pass Apple `Vision` Camera Stabilizer (`/video speed`, `/video stabilize`)**:
   - Motion-compensated `minterpolate` (`mi_mode=mci:mc_mode=aobmc:vsbmc=1`) + `buildAtempoChain` (`0.05x..32x`), freeze-frame (`tpad=stop_mode=clone`), reverse, and boomerang.
   - **Native Apple `Vision` Stabilizer**: Replaces absent FFmpeg `libvidstab` with a self-contained Swift 6.4 2-pass `VNTranslationalImageRegistrationRequest` + Gaussian trajectory smoother + `CoreImage` bicubic sub-pixel `AVAssetWriter` warp.
4. **CGI 3D Image-Sequence Assembly & Multi-Pass AOV Compositing (`/video sequence`, `/video aov`, `/video apps`)**:
   - Auto-detects `%04d` printf patterns and arbitrary start frames (e.g. `1001..1240`), audits missing or `0`-byte frames, encodes **Apple ProRes 4444 with 16-bit Alpha (`prores_ks -profile:v 4 -pix_fmt yuva444p10le -alpha_bits 16`)**, and burns in Retina `CoreText` **Studio Dailies HUD + 90%/80% Action/Title-Safe reticles**.
   - Multi-pass CGI AOV compositor: Beauty + AO (`multiply`) + Specular (`addition`) + Emission (`screen` bloom) + Z-Depth atmospheric mist (preserving 16-bit alpha).
   - Discovers installed NLE/VFX/3D apps and builds headless Blender Cycles Metal GPU CLI render invocations (`--cycles-device METAL`).
