---
name: image-and-ocr-analysis
description: Ingest local screenshots, data URIs, and attachments, handle macOS U+202F narrow no-break space filenames, and route between native Swift Vision OCR and VLM inspection.
aliases: [screenshot-ocr, image-ingestion]
triggers: [macos screenshot path, narrow no-break space, swift vision ocr, image attachment]
allowed-tools: Read, Glob, Bash
argument-hint: "<image-path>"
---

# Multimodal Image Ingestion & Vision OCR Routing

- **macOS Screenshot Filename Trap (`U+202F`)**: macOS filenames like `Screenshot 2026-12-27 at 8.22.06 pm.png` contain Unicode Narrow No-Break Space (`U+202F`) before `am`/`pm`. Use `Glob` or `resolveImageReference` (`src/image/source.ts`) rather than hand-typing ASCII spaces.
- **Routing (`routeImageAnalysis`)**: Combine native macOS Swift Vision OCR (`runOcr` for exact error strings, labels, and numbers) with VLM visual inspection (`Read` on PNG/JPEG/WebP for layout, alignment, color contrast, and blank-canvas detection).
