---
name: edge-and-on-device-ai
description: Deploy local and on-device AI models in browsers (WebGPU, WebNN, Transformers.js, WebLLM, Chrome Prompt API), mobile (CoreML, MLX Swift, LiteRT, ExecuTorch), and desktop apps with hybrid cloud fallback.
triggers: [edge ai, on-device ai, webgpu, webnn, transformers.js, webllm, onnx runtime web, coreml, litert, executorch, chrome prompt api, local-first ai, hybrid inference]
aliases: [edge-ai, on-device-ai, webgpu-ai]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Edge & On-Device AI Deployment

Run models directly on the user's device for zero-cost inference, offline capability, sub-50ms privacy-preserving features, and graceful cloud fallback.

## 1. Platform Runtime Selection
- **Browser (Web)**:
  - **WebGPU / ONNX Runtime Web / Transformers.js / WebLLM**: run quantized embeddings, Whisper ASR, vision models, and 1B–7B LLMs client-side inside a **Web Worker** (never block the main UI thread!).
  - **Chrome Built-in AI (Prompt API / Summarizer / Translator)**: feature-detect availability first; treat as progressive enhancement with fallback.
- **iOS / macOS**: **CoreML** (Neural Engine + GPU) or **MLX Swift** (unified memory on Apple Silicon).
- **Android**: **LiteRT (TFLite)**, **ExecuTorch**, or **MediaPipe LLM Inference** with NNAPI / GPU / NPU delegates.
- **Desktop (Electron / Tauri / Native)**: sidecar `llama.cpp` / `oMLX` / ONNX Runtime managed with clean process lifecycle and memory bounds.

## 2. Quantization, Memory & Download UX
- Choose quantization by RAM budget: `Q4_K_M` / `INT4` for 3B–8B LLMs on mobile/laptop; `FP16`/`INT8` for small encoders/Whisper/vision models.
- Never bundle multi-gigabyte weights inside the initial app binary: stream weights on demand with resumable downloads, **SHA-256 integrity verification**, IndexedDB / Cache API / app-cache persistence, and clear progress UI + disk-space checks.
- Monitor thermal throttling and OS memory pressure (unload idle models on background/low-memory warnings).

## 3. Hybrid Local-First + Cloud Fallback
- Route simple, private, or offline tasks locally; fall back cleanly to cloud APIs when WebGPU/NPU is unsupported, device RAM is insufficient, or task complexity exceeds the local model's capability.

## 4. Verification
- Test cold-start model download + warm-cache load, measure tokens/sec and peak RAM on a constrained target device (not only a high-RAM dev machine), and verify graceful fallback when WebGPU/NPU is disabled.

## Related skills
- `mlx` — Apple Silicon MLX inference and training.
- `llama-cpp` — GGUF quantization and local serving.
- `quantization` — INT4/INT8/FP8 quantization trade-offs.
- `local-model-execution` — local LLM runtime patterns.
