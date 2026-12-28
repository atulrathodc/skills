---
name: mission-forensic-evidence-export
description: Export and inspect reproducible forensic evidence bundles (/export mission <id>) containing SQLite timelines, competing hypotheses, rankings, and verification artifacts.
aliases: [export-mission, forensic-bundle]
triggers: [/export mission, forensic evidence, hypothesis rankings export, mission timeline]
allowed-tools: Read, Bash, Glob
argument-hint: "<mission-id>"
---

# Forensic Mission Evidence Export (`/export mission`)

Use `/export mission <id>` (`src/evidence/exporter.ts`) when auditing complex repair/verification runs or conducting postmortems:
- **Bundle Manifest**: `metadata.json`, `statistics.json`, `timeline.json` / `timeline.md`, `evidence.json` / `evidence.md`, `evidence-table.md`, `hypotheses.json` / `hypotheses.md`, `rankings.json`, and `reasoning.md`.
- **Audit Reading Order**: Start with `timeline.md` + `statistics.json` to locate stagnation or gate rejections, then cross-check `rankings.json` and `evidence-table.md` to verify why the winning root-cause hypothesis superseded refuted alternatives.
