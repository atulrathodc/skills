---
name: architecture-reporting
description: Produce a complete, structured project architecture report with tech stack breakdown, ASCII schematic, Mermaid flowchart grouped by tiers, structural tier analysis, and quality metrics.
aliases: [arch-report, architecture-report, topology-report]
triggers: [architecture, topology, system design, module flow, component diagram, analyze project, project analysis]
allowed-tools: Read, Grep, Glob, Bash
---

# Architecture & Project Analysis Reporting

When asked to analyze a codebase, visualize topology, or print the complete architecture, inspect the repository first (or invoke repository discovery when available) and present a structured report containing:

1. **Technical Stack & Languages Breakdown**
   - Languages, build systems, primary frameworks, runtimes, and package/module metrics.
2. **ASCII Architecture Schematic**
   - A clean box-and-line diagram suitable for terminals and plain-text viewers.
3. **Mermaid Flowchart (`flowchart TD`)**
   - Group components into `subgraph` tiers where applicable: Presentation, Gateway/API, Application Core, Persistence, Runtime/Workers, Testing, and Infrastructure.
4. **Structural Tier Analysis**
   - Explain each tier's responsibilities, key directories, entry points, and dependency direction between modules.
5. **Architectural Patterns & Quality Metrics**
   - Summarize observed design patterns, test coverage/density, high-complexity hotspots, and concrete architectural recommendations.

If the request is purely analytical (no code changes requested), deliver the report directly without modifying files.
