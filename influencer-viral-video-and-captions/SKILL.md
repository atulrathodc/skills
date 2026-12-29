---
name: influencer-viral-video-and-captions
description: Verified Apple Silicon Influencer, Reels, YouTube Shorts & TikTok creator suite featuring Apple Vision face/saliency 9:16 auto-reframe, zero-drift breath-padded silence jump-cutting, native Swift CoreText Retina Hormozi word-pop karaoke captions, 2-pass -14 LUFS loudness mastering, sidechain music ducking, beat-synced montages, and Vision best-thumbnail extraction.
user-invocable: true
disable-model-invocation: true
category: creator-video
tags: [influencer, reels, shorts, tiktok, auto-reframe, jump-cut, hormozi-captions, coretext, loudnorm, beat-sync, thumbnails]
version: 1.0.0
---

# Influencer, Reels / Shorts / TikTok Viral Video & Retina Caption Engine

## Verified Capabilities on Apple Silicon
1. **Smart Apple `Vision` Subject-Tracked Auto-Reframe (`/video reframe`)**:
   - Uses `VNDetectFaceRectanglesRequest` + `VNGenerateAttentionBasedSaliencyImageRequest` with a `4.5%` dead-zone + EMA trajectory smoother + 15Hz smoothstep `sendcmd` crop pan (`16:9 -> 9:16` / `4:5` / `1:1`), plus optional `blurred_backdrop` mode.
2. **Zero-Drift Breath-Padded Silence Jump-Cutter (`/video jumpcut`)**:
   - Detects dead air via `silencedetect`, preserves natural `0.08s` pre-breath / `0.12s` post-breath padding, and stitches speech segments with click-free `0.02s` `qsin` micro-`acrossfade` and exact `-0.02s` video seam trim compensation (`0ms` cumulative lip-sync drift).
3. **Retina Swift `CoreText` Kinetic Karaoke / Hormozi Word-Pop Captions (`/video captions`)**:
   - Because Homebrew FFmpeg 8.1 omits `drawtext`/`subtitles`/`ass`, Mini renders true Retina vector typography (multi-script Unicode, emoji, active word highlight pill, outer stroke, drop shadow, top Hook Banner, Lower Thirds, and Retention Progress Bar) via native Swift `CoreText` (`~/.mini/bin/mini-video-native`).
   - Uses chained `overlay=format=rgb:alpha=straight` for `<= 40` events and automatically switches to an `O(1)`-file-descriptor `ffconcat` sparse RGBA stream for `> 40` events.
4. **Creator Audio Mastering, Sidechain Ducking, Beat-Sync Montages & Best Thumbnails (`/video loudnorm`, `/video duck`, `/video beatsync`, `/video thumbnail`)**:
   - 2-pass EBU R128 `-14 LUFS` / `-1.0 dBTP` loudness mastering + optional `anlmdn` dialogue voice cleanup.
   - `sidechaincompress` + `amix=normalize=0` automatic music ducking under voiceover.
   - `s16le` 48kHz PCM RMS onset energy-flux beat detector & beat-synced montage cutter.
   - Apple `Vision` face + Laplacian sharpness + exposure best-thumbnail extractor with optional `CoreText` viral title card overlay.
