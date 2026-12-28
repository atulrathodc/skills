---
name: issue-to-pr-workflow
description: Parse issue tickets into structured business/technical requirements and acceptance criteria, flag underspecified tickets, and generate verified PR summaries (/issue).
aliases: [implement-issue, ticket-to-pr]
triggers: [/issue, implement github issue, extract acceptance criteria]
allowed-tools: Read, Grep, Glob, Edit, Write, Bash
argument-hint: "<issue-id-or-url>"
---

# Issue-to-Verified-PR Workflow (`/issue`)

1. **Requirement Extraction (`RequirementExtractor`)**: Decompose issue descriptions into `businessRequirements`, `technicalRequirements`, `acceptanceCriteria`, `affectedModules`, and `potentialBreakingChanges`.
2. **Sufficiency Check**: If the issue body is `< 30` chars or lacks reproduction steps / acceptance criteria, surface explicit `missingInformation` questions or state concrete task assumptions upfront.
3. **Traceable Verification Summary**: Map every acceptance criterion 1-to-1 to a passing test or runtime check and include Correctness & Security verification evidence in the PR body.
