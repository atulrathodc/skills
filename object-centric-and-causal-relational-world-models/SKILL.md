---
name: object-centric-and-causal-relational-world-models
description: Build compositional Object-Centric and Interventional Causal World Models using Feature-Reconstructing Slot Attention (DINOSAUR, SAVi), Relational Slot Dynamics (SlotFormer), Sparse Structural Causal Transition Graphs, and Pearl Level-2/3 Counterfactual Rollouts.
triggers: [object-centric world model, slot attention, dinosaur slots, savi, slotformer, compositional world model, causal world model, structural causal model dynamics, counterfactual rollout, independent causal mechanisms]
aliases: [object-centric-world-model, slot-attention-dinosaur, causal-world-model, slotformer, counterfactual-dynamics]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[dinosaur-slots|slotformer|causal-graph|counterfactual]"
---

# Object-Centric (`DINOSAUR`/`SlotFormer`) & Causal Relational World Models Playbook

Use this skill when a world model must **decompose complex scenes into discrete persistent entities, generalize compositionally to unseen object counts ($4 \to 12$ objects), isolate controllable causal state factors from spurious visual distractors, and answer interventional $do(a)$ or counterfactual queries**.

## 1. Real-World Object-Centric World Modeling (`DINOSAUR` $\to$ `SlotFormer`)
1. **Why Classical Pixel-Decoding `Slot-Attention` Fails Outside Synthetic Toys**:
   - Reconstructing raw RGB pixels from $K$ bottleneck slots forces slots to compete over high-frequency grass/wall textures, degenerating into fixed spatial grid stripes instead of semantic objects!
   - **`DINOSAUR` Fix (Reconstruct Frozen `DINOv2` Patch Features, NOT Pixels!)**:
     - Extract dense semantic patch tokens $F_t \in \mathbb{R}^{N_p \times d}$ from a frozen SSL ViT (`DINOv2`), run $T = 3$ competitive **`Slot-Attention`** iterations (softmax normalized **across the $K$ slots**, `GRU` + residual MLP update; initialize frame-$t$ slots from **projected frame-$(t-1)$ slots `SAVi`** for temporal object-ID persistence!), and decode back to $\hat{F}_t$ via a spatial broadcast MLP or Transformer decoder minimizing $\| \hat{F}_t - F_t \|_2^2$!
     - Cleanly discovers & tracks real-world movable objects unsupervised without a single segmentation label!
2. **Relational Entity Dynamics (`SlotFormer` / `OCVP`)**:
   - Roll object slots $\mathbf{S}_t = \{s_t^1, \dots, s_t^K\}$ forward via a causal **Block-Slot Transformer** (`[B, T * K, d_slot]`): permutation-equivariant across slot indices $1..K$ (add **zero** slot-index positional encoding across the $K$ slots — only temporal RoPE/pos across timestep $t$!) so adding extra slots $K: 7 \to 12$ at test time generalizes zero-shot to denser multi-object collisions and occlusions!

## 2. Sparse Interventional & Counterfactual Causal World Models
Dense latent models entangle every variable ($s_{t+1} = f(s_t, a_t)$), so changing background wallpaper or camera glare corrupts action dynamics predictions!
1. **Sparse Structural Causal Transition Factorization (`Causal World Model`)**:
   - Factorize latent state into $D$ variables $s_t = (s_t^1, \dots, s_t^D)$ governed by **Independent Causal Mechanisms (`ICMs`)** with a learned binary/Gumbel adjacency mask $M \in \{0, 1\}^{(D + d_a) \times D}$:
     $$s_{t+1}^j = f_j\!\Big( M_{:, j} \odot [s_t;\; a_t],\; u_t^j \Big), \qquad \mathcal{L}_{\text{sparse}} = \lambda \|M\|_1$$
   - Partition variables explicitly by causal graph topology into:
     - **Controllable Ancestors of Reward** (ancestors of $r_t$ reachable from $a_t$ — the **only** variables the policy/planner needs!),
     - **Uncontrollable Reward-Relevant Context** (e.g., wind / incoming obstacles), and
     - **Spurious Distractors** (no directed path to $r_t$ — completely masked out!).
   - *Identifiability Rule*: Observational passive video alone cannot uniquely orient instantaneous causal edges; interleave **random/exploratory action interventions $do(A_t)$** (or multi-domain environment shifts) to identify causal parents uniquely!
2. **Three-Step Pearl Counterfactual World Simulation (`Abduction – Action – Prediction`)**:
   - To answer *"Given that the robot dropped the glass on trajectory $\tau$, would it have succeeded if it had gripped 20% tighter at $t=4$?"*:
     1. **Abduction**: Invert observed transition residuals to infer the realization of exogenous environment shocks $\hat{u}_{1..T}$ (e.g., via invertible Flow / Rectified-Flow ODE inversion or deterministic noise residual $\hat{u}_t = s_{t+1}^{\text{obs}} - \hat{\mu}_\theta(s_t^{\text{obs}}, a_t^{\text{obs}})$) — **never re-sample fresh random noise $\tilde{u}_t$, or that's merely an interventional average, not a trajectory-specific counterfactual!**
     2. **Action**: Replace $a_4 \leftarrow do(a'_4)$ in the structural equations.
     3. **Prediction**: Roll forward $t = 4..T$ keeping inferred exogenous shocks $\hat{u}_{4..T}$ fixed!

## 3. Verification
- **Slot Segmentation & ID-Switch Metrics**: Check Foreground Adjusted Rand Index (`FG-ARI`) and Temporal `mBO` consistency across occlusions (an object passing behind a pillar must retain the **same slot index $k$**!).
- **Compositional & Distractor Stress Test**: Train on $3\text{–}5$ objects with Background A; test zero-shot on $8\text{–}10$ objects and Background B — dynamics MSE on controllable slots must remain invariant!

## Related skills
- `self-supervised-world-models-and-jepa-training` — `DINOv2` / `JEPA` semantic patch features powering `DINOSAUR` slot extraction.
- `hypothesis-generation-and-falsification` — designing interventional experiments to falsify spurious causal edges.
