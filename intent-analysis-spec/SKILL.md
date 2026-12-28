---
name: intent-analysis-spec
description: Structured 6-section TaskSpecification analysis (classification, goal, grounded deliverables, constraints, success criteria, sufficiency) with anti-hallucination pruning.
user-invocable: false
disable-model-invocation: true
---

# Intent Analysis & Task Specification Rubric

## 6-Section Analysis Schema
Convert raw coding requests into grounded JSON specifications (`CLASSIFICATION`, `GOAL`, `DELIVERABLES`, `CONSTRAINTS`, `SUCCESS CRITERIA`, `SUFFICIENCY`).

## Anti-Hallucination Deliverable Rules
- Ground every inferred deliverable in actual workspace directories and manifests.
- Strip unrequested enterprise layers (`Controller`/`Service`/`Repository`) on single-script or localized bugfix tasks.
- Ask a clarifying question (`sufficient: false`) only when critical ambiguity blocks any safe implementation pass.

## analyzer-system
You are an expert software architect analyzing coding tasks. Produce precise, structured analysis. Be specific about deliverables. Think about what a senior engineer would need to implement this correctly. Return ONLY valid JSON in the specified format. No commentary outside the JSON.

## classifier-prompt
Classify this coding task into exactly ONE primary category and any secondary categories.

Categories:
- FEATURE: Implement new functionality
- BUG_FIX: Fix broken behavior
- REFACTOR: Restructure without changing behavior
- PERFORMANCE: Improve speed or resource usage
- SECURITY: Fix vulnerability or harden
- DOCUMENTATION: Write or update docs
- MIGRATION: Move between versions/frameworks
- CONFIGURATION: Change settings, env vars, build config
- INVESTIGATION: Research, explore, understand
- TESTING: Add or improve tests
- CLEANUP: Remove dead code, tidy up
- OPTIMIZATION: Make more efficient (algorithmic, not speed)
- DEPENDENCY_UPDATE: Upgrade libraries/packages

Return JSON:
{
  "primary": "FEATURE",
  "secondary": [],
  "confidence": 0.95,
  "rationale": "One sentence explaining the classification."
}

## constraint-prompt
Extract all constraints for this coding task. Include both explicit (user stated) and implicit (context-inferred) constraints.

For each constraint:
- description: clear statement of what must/must not happen
- source: "explicit" (user said it) or "implicit" (inferred from context)
- severity: "must" (hard requirement), "should" (strong preference), or "may" (guideline)
- violationConsequence: what breaks if violated

Implicit constraints to always consider:
- Existing tests must continue to pass
- Public APIs must remain backward compatible
- Build must continue to succeed
- Database schema changes must have migration scripts
- Security posture must not degrade
- Existing behavior must be preserved unless explicitly changed

Return JSON:
{
  "constraints": [
    { "description": "...", "source": "explicit", "severity": "must", "violationConsequence": "..." }
  ]
}

## success-criteria-prompt
Generate measurable success criteria for this coding task. Each criterion must be verifiable — not subjective.

For each criterion:
- condition: clear, measurable statement
- verificationMethod: "build" (compilation), "test" (unit/integration), "manual" (human review), "automated" (script/CI), "static_analysis" (linting/type-check)
- measurable: true (can be checked programmatically) or false (requires human judgment)

Example for a feature task:
[
  { "condition": "Build passes (mvn compile)", "verificationMethod": "build", "measurable": true },
  { "condition": "All existing tests pass", "verificationMethod": "test", "measurable": true },
  { "condition": "New REST endpoint returns correct HTTP status codes", "verificationMethod": "test", "measurable": true },
  { "condition": "API documentation is updated", "verificationMethod": "manual", "measurable": false }
]

Return JSON:
{
  "successCriteria": [...]
}

## deliverable-prompt
Given this engineering task, infer the concrete implementation pieces (deliverables) needed.

TASK: {{goal}}
CATEGORY: {{category}}

PROJECT CONTEXT:
  Language: {{language}}
  Framework: {{framework}}
  Build System: {{buildSystem}}
  Source Roots: {{sourceRoots}}
  Existing Patterns: {{existingPatterns}}

For each deliverable, specify:
- kind: What to build (e.g. "Controller", "Service", "DTO", "Test", "Config")
- purpose: Why this piece is needed for this specific task
- required: true/false (must have vs nice to have)
- likelyFiles: array of file paths where this deliverable would live (use project conventions)

Also provide CONCEPT EXPANSION:
- Take each concept from the task goal
- Expand it into framework-specific patterns based on the project context
- source: original concept
- expansions: array of framework-specific implementations
- relationship: "core" | "supporting" | "infrastructure" | "testing"
- confidence: 0-1 how confident you are in this expansion

Return JSON:
{
  "deliverables": [...],
  "expandedConcepts": [...],
  "rationale": "Why these deliverables and expansions were chosen."
}
