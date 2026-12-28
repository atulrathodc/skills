---
name: code-graph-impact-and-cycles
description: Compute multi-hop blast radius, detect circular dependency cycles, find co-change hotspots, and check architectural layer violations using Mini's LocalCodeGraph and KnowledgeGraphEngine (/graph).
aliases: [blast-radius, dependency-cycles, code-graph]
triggers: [/graph, blast radius, circular dependencies, coupled files, dead code analysis]
allowed-tools: Read, Grep, Glob, Bash
argument-hint: "<file|symbol|cycles|hotspots>"
---

# Code Knowledge Graph, Blast Radius & Cycle Analysis (`/graph`)

## 1. Pre-Refactor Blast Radius (`KnowledgeGraphEngine.computeBlastRadius`)
Before changing shared interfaces or core exports, inspect multi-hop `IMPORTS` and `CALLS` dependents:
- **`CRITICAL` (`>= 10` dependents)** / **`HIGH` (`>= 5`)**: Keep backward-compatible overloads/adapters and run full covering test suites.
- **`MEDIUM` (`2-4`)** / **`LOW` (`< 2`)**: Update all direct callers atomically and run targeted tests.

## 2. Circular Dependencies, Hotspots & Dead Code Traps
- Break import cycles (`detectCycles`) by extracting shared pure types/interfaces into a leaf `types.ts` module or inverting dependencies via ports.
- Check git co-change coupling (`queryCoupledFiles`, `queryHotspots`) to spot files that historically require lockstep updates.
- **Practitioner Trap**: `detectDeadCode` only auto-exempts `main`, `test*`, and `setup*` — always verify public package exports, framework decorators/routes, and dynamic `import()` callers before deleting flagged symbols.
