---
name: realtime-voice-and-multimodal-agents
description: Architect low-latency (<500ms) realtime voice and multimodal AI agents using WebRTC, VAD/endpointing, barge-in handling, streaming ASR-LLM-TTS cascades, or native speech-to-speech APIs (Gemini Live, OpenAI Realtime, LiveKit, Pipecat).
triggers: [voice agent, realtime voice, speech-to-speech, gemini live, openai realtime, livekit, pipecat, vad, silero, barge-in, tts streaming, asr streaming, multimodal live]
aliases: [voice-agents, realtime-voice, speech-agents]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
---

# Realtime Voice & Multimodal Agents

Voice and live-video agents live or die by **perceived latency (< 500–800ms mouth-to-ear)** and **natural turn-taking**.

## 1. Architecture Selection
- **Native Speech-to-Speech (Gemini Live API / OpenAI Realtime API)**: lowest latency, preserves prosody/emotion/tone, handles audio + video frames + tool calls in one persistent WebSocket/WebRTC session.
- **Cascaded Streaming Pipeline (WebRTC → Silero VAD → Streaming ASR → Streaming LLM → Sentence-Chunked Streaming TTS)**: full control over transcript logging, custom voices, guardrails, and lower cost per minute. Use LiveKit Agents or Pipecat to avoid reinventing audio jitter buffers.

## 2. Latency & Turn-Taking Engineering
- **Transport**: prefer **WebRTC** (UDP, built-in AEC acoustic echo cancellation, noise suppression, adaptive bitrate) over raw WebSockets for browser/mobile clients.
- **VAD + Semantic Endpointing**: pure silence-duration VAD (e.g., 500ms) cuts off speakers mid-thought or feels sluggish; pair Silero VAD with a fast turn-completion classifier to distinguish pauses ("uh...") from finished turns.
- **Barge-In (Interruption)**: immediately cancel in-flight LLM generation and flush the TTS audio playback buffer when the user starts speaking, truncating the conversation history to only the words actually heard by the user.
- **Sentence-Level TTS Streaming**: split streamed LLM tokens on natural clause/sentence boundaries (`.`, `?`, `!`, `:`) so TTS begins synthesizing audio on the first clause rather than waiting for the full response.

## 3. Tool Calling Mid-Conversation
- Emit a brief natural filler/acknowledgment ("Let me check that for you") when a tool takes > 600ms so the user does not hear dead air.
- Keep spoken responses concise, avoid reading raw URLs/Markdown/JSON aloud, and format numbers/dates for speech.

## 4. Verification
- Measure **end-of-speech → first-audio-byte latency** (P50 & P95), barge-in cancellation time (< 150ms), echo leakage, and tool-call recovery under packet loss and mid-sentence interruptions.

## Related skills
- `webrtc-realtime` — WebRTC transport, ICE/TURN, and media tracks.
- `audio-language-models` — audio model fundamentals and ASR/TTS.
- `ai-ux-and-streaming-interfaces` — multimodal UI synchronization.
