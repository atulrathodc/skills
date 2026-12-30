---
name: symbolic-code-and-cognitive-llm-world-models
description: Build executable Program-Synthesized World Models (WorldCoder Python transition synthesis via prediction-surprise falsification), Digital Web/GUI/OS State-Transition Lookahead World Models (WebDreamer, WMA), and Multi-Agent Theory-of-Mind (ToM) Belief-State World Models.
triggers: [worldcoder, programmatic world model, code world model, symbolic world model, pddl world model, webdreamer, gui world model, web agent world model, theory of mind, belief state world model, mental model]
aliases: [worldcoder, programmatic-world-model, webdreamer-gui-model, theory-of-mind-world-model, symbolic-world-model]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[worldcoder-python|webdreamer-gui|theory-of-mind]"
---

# Programmatic Code (`WorldCoder`), Web/GUI (`WebDreamer`) & Theory-of-Mind World Models

Use this skill when modeling environments governed by **structured discrete logic, software/API/DOM transitions, combinatorial mechanics, or multi-agent human/AI mental beliefs** — where executable symbolic code or structured state lookahead achieves $100\times$ higher sample efficiency and zero rollout drift compared to continuous pixel/vector diffusion.

## 1. Program-Synthesized Executable World Models (`WorldCoder` / Theory-Based RL)
Neural world models require $10^5\text{–}10^6$ transitions to memorize simple compositional rules (locked doors + keys, crafting trees, API state machines, compiler/SQL invariants) and still hallucinate over 50-step rollouts. **`WorldCoder`** represents the world model explicitly as **executable, inspectable Python code**:
```python
class WorldModel:
    def step(self, state: State, action: Action) -> tuple[State, float, bool]: ...
```
1. **Surprise-Triggered Falsification & Synthesis Loop**:
   - Store all observed real environment transitions $\mathcal{D} = \{(s_t, a_t, s_{t+1}, r_t, d_t)\}$ as an **executable regression unit-test suite**.
   - Maintain a small population ($M = 3\text{–}8$) of candidate Python `WorldModel` programs (scored by `pass_rate(𝒟)` + simplicity/MDL length prior).
   - **Zero LLM Calls When Model Predicts Accurately!**: Plan via fast Python MCTS / BFS / A* inside `best_model.step(...)` at $50,000$ steps/sec!
   - **Refinement on Prediction Surprise**: The instant a real transition $(s_t, a_t) \to s_{t+1}$ violates `best_model.step(s_t, a_t) != s_{t+1}`, pass the **exact minimal counterexample diff** + top passing historical regression tests to the LLM to patch the missing rule (testing the patch against **all** $|\mathcal{D}|$ past transitions so fixing rule B never regresses rule A!).
2. **Optimism Under Epistemic Disagreement (Active Rule Discovery)**:
   - When multiple candidate Python programs in the pool achieve $100\%$ pass rate on $\mathcal{D}$ so far *but predict different outcomes* on a reachable state-action $(s', a')$, assign an **optimism / disagreement bonus** to $(s', a')$ so the planner actively walks over and tests the ambiguous mechanic to falsify wrong hypotheses!

## 2. Digital Web, OS & Software Lookahead World Models (`WebDreamer` / `WMA`)
Real web browsers, databases, and cloud CLIs contain **irreversible side-effect actions** (`POST /checkout`, `DELETE`, `git push --force`, sending an email) where trial-and-error RL exploration is unacceptable!
- **Pre-Execution Counterfactual State Simulation (`Model-Predictive Web Agent`)**:
  1. At current DOM / Accessibility-Tree state $s_t$, propose $K = 3\text{–}5$ candidate actions $\{a_1, \dots, a_K\}$.
  2. For any mutating or uncertain action, query the **Structured Transition World Model** $W(s_t, a_k) \to (\Delta \hat{s}_{t+1},\; \text{reversibility\_flag},\; \text{side\_effect\_risk})$ (**predicting only the state delta $\Delta \hat{s}_{t+1}$** — e.g., *"Modal closes; item #42 removed from cart; total updates to \$0"* — rather than regenerating a 15,000-token raw HTML tree!).
  3. Score simulated $1\text{–}2$-step lookahead trajectories with a task-progress Value Judge $V(\hat{s}_{t+H}, \text{goal})$, **hard-blocking or escalating for human confirmation** whenever `reversibility_flag == False` and confidence $< 0.99$!

## 3. Social & Multi-Agent `Theory-of-Mind` (`ToM`) Belief World Models
In collaborative assistants, negotiations, education/tutoring, and partially observable multi-agent games, modeling only physical world state $s_t$ fails because **other agents act on their private beliefs $b_j(s_t)$, NOT omniscient ground truth $s_t$!**
- **Explicit Factored Perspective State `(World_Truth, Agent_i_Observed_History -> Belief_i, Goal_i)`**:
  - **Perspective-Filtered Prompting / Masking (`Zero Omniscient Leakage`!)**: Compute what User/Agent $j$ believes by running the belief updater **strictly on the subset of events $o_{\le t}^{(j)}$ visible to Agent $j$** (physically masking hidden cards/private system logs before inferring $b_j$, rather than asking one prompt with full state *"pretend Agent $j$ doesn't know X"*, which leaks $30\text{–}50\%$ of the time!).
  - Update posterior over Agent $j$'s latent goal/preference via Bayesian inverse planning: $P(g_j \mid a_t^{(j)}, b_j) \propto P(a_t^{(j)} \mid b_j, g_j) P(g_j)$!

## 4. Verification
- **WorldCoder**: Measure `100%` holdout transition accuracy on novel initial board/API states (`generalization across state instances`, confirming the synthesized Python captures general laws rather than `if state == ...:` lookup tables — ban giant `dict` memorization via AST complexity check!).
- **Theory-of-Mind**: Test **Sally-Anne False-Belief / Information-Asymmetry Probes** asserting `0%` secret/omniscient state leakage into simulated partner actions.

## Related skills
- `self-evolving-agentic-memory-and-skill-synthesis` — persisting verified domain transition libraries across tasks.
- `active-learning-and-epistemic-query-models` — `BALD` disagreement scoring across candidate symbolic world hypotheses.
