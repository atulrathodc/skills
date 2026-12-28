---
name: macos-desktop-direct-control
description: Operate macOS desktop apps safely via Mini's Direct accessibility/OCR tools (direct_observe, direct_act, direct_run_task, direct_notes) across Dry-run, Background, Drive, and Guide modes.
aliases: [direct-desktop, macos-direct-agent]
triggers: [/direct, direct_observe, direct_act, desktop automation, macOS UI control]
allowed-tools: direct_observe, direct_act, direct_run_task, direct_stop, direct_status, direct_notes, direct_telemetry, Read, Bash
argument-hint: "<status|observe|act|run|notes|telemetry>"
---

# macOS Desktop Direct Automation (`/direct`)

## 1. Four Execution Modes
- **`Dry-run`**: Plan and preview AX/OCR target resolution (`minScore = 0.68`) without clicking or typing.
- **`Guide`**: Highlight/narrate recommended actions while keeping the user in manual control.
- **`Background`**: Query non-intrusive app state/observations without stealing focus when supported.
- **`Drive`**: Execute live UI actions with mandatory confirmation gates on risky actions.

## 2. Non-Negotiable Safety Gates (`src/direct-agent/safetyGate.ts`)
- **Password & Secret Fields**: `AXSecureTextField` interaction is strictly blocked and sensitive screen text is scrubbed (`[REDACTED]`).
- **Destructive Actions**: Actions matching `RISKY_ACTION_KEYWORDS` (`delete`, `send`, `submit`, `purchase`, `format`, `quit`, `Cmd+Delete`) require explicit `--confirmed` user approval.
- **Emergency Halt**: `direct_stop` / voice `"stop"` immediately aborts active automation without waiting for an LLM turn.
