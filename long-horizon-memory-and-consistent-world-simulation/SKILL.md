---
name: long-horizon-memory-and-consistent-world-simulation
description: Eliminate multi-minute rollout drift and scene forgetting in World Models via 3D Frustum/Pose-Indexed Episodic KV Retrieval (WorldMem), Multi-Timescale Hierarchical World Models, and Rigorous Physical/3D Consistency Benchmarks (IDM Cycle-Controllability, Epipolar MEt3R, Loop-Closure PSNR, Conservation Metrics) replacing broken FVD.
triggers: [worldmem, loop closure world model, long horizon world model, rollout drift, spatial memory retrieval, hierarchical world model, world model evaluation, worldscore, physbench, met3r consistency, fvd limitation]
aliases: [worldmem-loop-closure, long-horizon-world-model, hierarchical-world-model, world-model-evaluation, physics-consistency-metrics]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[worldmem-frustum|hierarchical-timescale|physics-eval-suite]"
---

# Long-Horizon Spatial Memory (`WorldMem`), Hierarchical & Physically Verified World Simulation

Use this skill to solve **long-horizon spatiotemporal forgetting** (maintaining consistent rooms, objects, and world changes over 5–60 minutes of exploration) and to **rigorously evaluate world models** on 3D geometry, action causality, and physical laws rather than misleading video texture metrics (`FVD`).

## 1. Curing Long-Horizon Forgetting via 3D Pose & Frustum-Indexed Memory (`WorldMem`)
Temporal sliding-window KV caches ($W = 16\text{–}64$ recent frames) forget a room completely 3 seconds after the player walks out — walking back in hallucinates a brand-new room! Keeping *all* 20,000 past frames in attention explodes VRAM and latency.
- **`WorldMem` Spatiotemporal Pose + Frustum Retrieval Architecture**:
  1. **Episodic Memory Bank with Redundancy Filtering**: Append generated/observed keyframe latents $(z_k,\; \text{pose } T_k \in SE(3),\; \text{timestamp } \tau_k)$ to an external memory bank **only when** camera translation $\|\mathbf{p}_k - \mathbf{p}_{\text{last}}\|_2 > \delta_p$, rotation $\angle(R_k, R_{\text{last}}) > \delta_\theta$, **or** high latent scene change occurs (avoids filling memory with 500 identical stationary frames!).
  2. **3D View-Frustum Overlap Retrieval (`O(1)` Active Attention Window!)**:
     - At step $t$ with target camera pose $T_t$, score all archived memory keyframes geometrically by **3D View-Frustum Intersection / Surface Ray Overlap** (Monte-Carlo 3D frustum points projected into $T_k$ within depth range $+ \text{recency tie-breaker}$ so if the agent *modified* a door/chest in that room at $t = 400$, the **most recent** view of that coordinate supersedes $t = 10$!).
     - Retrieve only the **Top-$K_m = 4\text{–}8$ spatially overlapping memory frames** + the **latest $K_r = 8$ temporal frames**, injecting **relative 6-DoF pose (`ΔT = T_t^{-1} T_k` / relative Plücker rays)** AND **elapsed time delta $\Delta \tau = \tau_t - \tau_k$** (lets the model distinguish a static wall from dynamic day-night / moving entities!).

## 2. Multi-Timescale Hierarchical World Models (`Director` / `SlowFast` Planning)
Simulating 60 seconds at $30\text{ Hz}$ ($1,800$ flat steps) compounds step error and defeats long-horizon credit assignment:
- **Two-Level Temporal Abstraction**:
  - **Slow Semantic Manager World Model ($\Delta T = 2\text{–}4\text{ s}$)**: Operates on compressed semantic `JEPA`/keyframe latents $s_{k \cdot \Delta T}$, predicting high-level subgoal states $g_1, g_2, \dots, g_M$ over minutes.
  - **Fast Physical Worker World Model ($30\text{–}50\text{ Hz}$)**: Simulates short $60$-step contact/visual rollouts conditioned on $(s_t, a_t, g_k)$, re-anchoring to real sensor observations or spatial memory at every subgoal boundary!

## 3. Why `FVD` Is Broken for World Models — And the Mandatory 5-Axis Evaluation Suite
**Never judge a World Model by `FVD` (Fréchet Video Distance) alone!** An unconditioned video generator that **completely ignores user actions**, teleports solid objects through walls, and mutates rooms on $180^\circ$ turns can still score state-of-the-art `FVD`! Always run these **5 domain-grounded tests**:
1. **Action Controllability (`IDM` Cycle-Consistency & Counterfactual Divergence)**:
   - Run a frozen pretrained **Inverse Dynamics Model** $\hat{a}_t = \text{IDM}(\hat{o}_t, \hat{o}_{t+1})$ on generated rollouts and assert **Action Recovery Accuracy / $R^2 > 90\%$**; also verify distinct actions $a^{(1)} \ne a^{(2)}$ from identical $o_0$ produce statistically distinct trajectories!
2. **3D Multi-View Geometric Consistency (`MEt3R` / Sampson Epipolar Error)**:
   - Match keypoints (`MASt3R` / `SuperPoint+LightGlue`) across generated frames along known camera poses $(T_t, T_{t+k})$ and measure **epipolar distance / dense 3D feature reprojection cosine error** on static regions.
3. **360° & Out-and-Back **Loop-Closure Fidelity** (`PSNR` / `LPIPS` / `SSIM` at $T_{\text{return}}$ vs $T_0$)** — directly tests permanent spatial memory (`WorldMem`).
4. **Physical Plausibility & Conservation (`PhysBench` / `WorldScore`)**:
   - Object permanence under full temporary occlusion (object count invariant before/after occlusion!), gravity parabola acceleration fit ($\ddot{y} \approx -g$), rigid-body non-penetration IoU, and momentum/energy conservation drift.
5. **Horizon Rollout Stability Curve (`Metric(t)` vs Rollout Step $t = 1..600$)**:
   - Plot quality/brightness/contrast/gradient-norm at horizons `[1s, 5s, 15s, 60s]` to prove flat stationary statistics (zero washed-out contrast or high-frequency checkerboard explosion!).

## Related skills
- `interactive-video-diffusion-world-models` — `Diffusion Forcing` & `Plücker` camera conditioning integrated with `WorldMem`.
- `spatial-3d-4d-gaussian-and-scene-world-models` — explicit 3D Gaussian scene caches as geometric memory scaffolds.
