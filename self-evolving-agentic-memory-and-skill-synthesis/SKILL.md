---
name: self-evolving-agentic-memory-and-skill-synthesis
description: Build self-evolving autonomous agents that synthesize, verify, and index reusable executable skill libraries (Voyager/SkillWeaver), consolidate Episodic-to-Procedural memory via counterfactual failure diffs (Reflexion), and evolve algorithms via sandboxed archive search (AlphaEvolve/FunSearch/ADAS).
triggers: [self-evolving agent, skill synthesis, voyager skill library, procedural memory, episodic to semantic memory, reflexion, alphaevolve, funsearch, adas, evolutionary code search, automated agent design]
aliases: [self-evolving-agents, voyager-skill-library, alphaevolve-funsearch, procedural-memory-evolution, reflexion-self-learning]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[skill-library|tri-tier-memory|alphaevolve-archive]"
---

# Self-Evolving Agentic Memory, Skill Synthesis (`Voyager`) & Evolutionary Code Discovery (`AlphaEvolve`)

Use this skill when building **autonomous coding, scientific, or workflow agents that get permanently smarter with experience** by synthesizing verified executable tools/skills, distilling failure lessons into procedural playbooks, or evolving algorithms via LLM-driven evolutionary archives.

## 1. Compositional Executable Skill-Library Self-Learning (`Voyager` / `SkillWeaver`)
Fine-tuning neural weights on single agent trajectories risks forgetting; **growing a verified library of composable code skills** yields monotonic, 100%-interpretable lifelong capability expansion:
1. **Closed-Loop Skill Synthesis Gate (Never Index Unverified Code!)**:
   - **Automatic Curriculum Proposer**: Inspects current skill inventory + unsolved failure logs to propose the next achievable stepping-stone capability.
   - **Synthesis + Execution Verification**: Agent writes a parameterized, self-contained function/script + **executable unit & edge-case assertions** in an isolated sandbox.
   - **Strict Admission Gate**: A skill enters the persistent library **ONLY** after: (a) passing deterministic execution + assertion checks with exit code `0`, (b) containing zero hardcoded task-ID magic constants, and (c) passing a static security/policy lint!
   - **Semantic Retrieval & Hierarchical Composition**: Index each skill by `(docstring + input/output types + trigger preconditions)` so higher-level skills import and compose earlier verified primitives.

## 2. Tri-Tier Self-Evolving Memory Consolidation (`Episodic` $\to$ `Semantic` $\to$ `Procedural`)
Raw append-only trajectory logs (`Episodic` memory) quickly bloat context windows and inject contradictory stale attempts ("context rot")! Structure agent self-learning across three distinct memory lifecycles:
1. **Episodic Trace Buffer**: Timestamped `(goal, action, tool_output, error, final_verdict)` trajectories.
2. **Semantic Fact & Environment Graph**: Extracted invariant facts about the repo/APIs/environment with **explicit provenance (`source_file`, `verified_at_commit`) + invalidation TTL** when underlying files change!
3. **Procedural Rule & `SKILL.md` Distillation via Counterfactual Diffs**:
   - **NEVER extract rules from unverified failed runs!** Wait for a **Counterfactual `FAIL -> Fix -> PASS` Pair** on the same task: diff the failing trajectory against the passing recovery to extract a concise, falsifiable `[Trigger Symptom] -> [Root Cause] -> [Exact Guardrail / Command]` rule, deduplicate against existing skills, and track **downstream helpfulness score** (`passes_when_injected / times_injected`) — automatically **deprecating/pruning** noisy rules that fail to improve pass rates!

## 3. Evolutionary Algorithm & Agent Discovery (`AlphaEvolve` / `FunSearch` / `ADAS`)
Discovers novel mathematical constructions, kernel schedules, heuristics, and multi-agent architectures beyond human baselines:
1. **Island-Model / `MAP-Elites` Program Archive**:
   - Maintain $M = 4\text{–}16$ semi-isolated evolutionary **Islands** (or behavioral-descriptor grid cells) storing working `(code_diff, fitness_vector, benchmark_metrics)` programs; periodically reset the lowest-performing island to escape local optima while migrating rare elites across islands!
2. **Multi-Parent Prompted Mutation & Crossover**:
   - Sample $2\text{–}3$ diverse high-scoring parent programs ($p_i \propto \exp(\text{rank\_score} / \tau)$, favoring **shorter/simpler programs** on ties to fight code bloat!) + structured profiler bottleneck feedback, prompting the LLM to emit targeted `SEARCH/REPLACE` diffs.
3. **Cascaded Sandboxed Evaluation + Anti-Goodhart Holdout Split**:
   - **Fast Cascade**: Reject syntax/compile failures (`< 0.5 s`) $\to$ tiny smoke test (`2 s`) $\to$ full benchmark suite (`60 s`) inside a **network-disabled, read-only-test-harness container**!
   - **CRITICAL Anti-Cheat Invariant**: The evolutionary fitness evaluator **must be immutable and invisible/unwritable** to the evolving candidate code (preventing monkey-patching timers, caching test answers, or modifying the grader!), and **promote winners only after checking a strictly held-out test distribution** unseen by the evolutionary selection loop!

## 4. Verification
- Benchmark the evolved skill library or algorithm on **held-out out-of-distribution tasks with frozen archive writes**, measuring task success rate, median steps/tokens-to-solve (must *decrease* as procedural skills mature!), and zero regressions on baseline tasks.

## Related skills
- `intrinsic-curiosity-and-open-ended-self-learning` — `MAP-Elites` Quality-Diversity archive mechanics.
- `scientific-research-and-discovery` — applying evolutionary hypothesis & simulation loops to open scientific problems.
