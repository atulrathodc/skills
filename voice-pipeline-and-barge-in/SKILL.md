---
name: voice-pipeline-and-barge-in
description: Configure and troubleshoot Mini's local-first audio recorder, STT (local Whisper, OpenAI, Hugging Face, Gemini), TTS speech sanitizer, wake-word, and barge-in voice pipeline (/voice).
aliases: [voice-mode, stt-tts-pipeline]
triggers: [/voice, MINI_VOICE, local whisper stt, tts barge-in, wake word]
allowed-tools: Bash, Read, Grep
argument-hint: "[on|off|status|stt|tts]"
---

# Local-First Voice I/O & Barge-In Pipeline (`/voice`)

- **Recorder & TTS Fallbacks (`src/voice/*`)**: Auto-detects native macOS Swift AVAudioRecorder -> SoX `rec` -> `arecord` -> `ffmpeg`; strips Markdown fences/links/ANSI via `cleanTextForSpeech` before TTS playback.
- **STT Precedence**: Local Whisper / OpenAI-compatible loopback (`MINI_STT_ENDPOINT`) -> OpenAI Whisper -> Hugging Face ASR -> Gemini audio transcription.
- **Zero-Latency Barge-In Invariant**: Starting recording or speaking `"stop"` invokes `stopSpeaking()` deterministically in hardware I/O (`voiceManager.ts:96`) — never route barge-in or emergency stop through an LLM round-trip.
