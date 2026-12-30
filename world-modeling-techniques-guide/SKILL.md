---
name: world-modeling-techniques-guide
description: Select, architect, and evaluate World Models across Interactive Video Diffusion (Genie/Cosmos/Diffusion Forcing), Latent Predictive (V-JEPA/Dreamer/TD-MPC2), Discrete Token AR (IRIS/MaskGIT), 3D/4D Gaussian Scene Memory, 4D Driving Occupancy, Robotics VLA Simulators, Differentiable Physics, Causal Object Slots, and Programmatic Code World Models.
triggers: [world model, world modeling, physical ai, world simulator, choose world model, dynamics model, latent vs pixel world model, action conditioned simulation, rollout drift]
aliases: [world-models-guide, choose-world-model, physical-ai-world-models, world-modeling-taxonomy]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[domain, control-horizon, or representation-type]"
---

# World Modeling Techniques Master Taxonomy & Physical AI Guide

A **World Model** learns an internal causal predictive simulator of an environment $P(s_{t+1}, o_{t+1} \mid s_{\le t}, a_{\le t})$, enabling counterfactual lookahead, policy training in imagination, 3D spatial permanence, and safe zero-shot physical or digital planning.

## 1. World-Model Paradigm Selection Matrix
| Target Application & Constraint | Optimal World-Model Representation | Why It Wins | Playbook |
| :--- | :--- | :--- | :--- |
| **Interactive Playable Worlds & Photoreal Visual Sim (`20–60 FPS`)** | **Causal Video Diffusion (`Diffusion Forcing` + 3D Causal `VAE`)** | Models multimodal stochastic visual futures + real-time action/camera control | `interactive-video-diffusion-world-models` |
| **Exact Discrete Mechanics / Crisp Pixel Games (`Atari` / Grid / UI)** | **Discrete Delta-Token Transformer (`Δ-IRIS` / `MaskGIT`)** | Avoids VAE blur on 2-pixel sprites/cursors with KV-cached discrete transitions | `discrete-token-autoregressive-world-models` |
| **Fast Control Planning (`MPC`) & High-Sample-Efficiency RL** | **Decoder-Free / Compact Latent (`V-JEPA 2`, `DreamerV3`, `TD-MPC2`)** | $1000\times$ faster rollouts than pixel generation; ignores irrelevant background noise | `world-model-imagination-and-dyna-self-learning`, `self-supervised-world-models-and-jepa-training` |
| **Strict 3D Viewpoint Permanence & Free-Viewpoint Rendering** | **Dynamic `4DGS` Gaussian Splatting / Streaming `CUT3R` Pointmaps** | Turning $360^\circ$ preserves exact metric geometry via explicit 3D primitives | `spatial-3d-4d-gaussian-and-scene-world-models` |
| **Autonomous Driving & Mobile Navigation Safety** | **4D Semantic Voxel Occupancy & `BEV` (`OccWorld` / `DriveWorld`)** | Captures arbitrary open-set 3D obstacles + reactive multi-agent counterfactuals | `autonomous-driving-bev-and-4d-occupancy-world-models` |
| **Robotic Manipulation, Locomotion & Sim-to-Real** | **Joint Video–Action Flow (`UniSim`/`UVA`) + Residual Physics/`RMA`** | Leverages internet human video priors + adapts online to real contact friction | `embodied-robotics-and-vla-world-models` |
| **Engineering PDEs, Fluids, Deformable Solids & Mechanics** | **Differentiable Physics (`Warp`/`MJX`), `GNS` Verlet, or `HNN`/`LNN`** | Enforces exact conservation of momentum, symplecticity, and material laws | `differentiable-physics-and-neural-mechanics-world-models` |
| **Compositional Multi-Object Generalization & Counterfactuals** | **Object-Centric `DINOSAUR` Slots + Sparse Causal Graph** | Generalizes zero-shot from $4$ to $12$ interacting objects + Pearl $do(a)$ queries | `object-centric-and-causal-relational-world-models` |
| **Deterministic Rules, Software/Web GUIs, Logic & Multi-Agent Beliefs** | **Program-Synthesized Python (`WorldCoder`), `WebDreamer`, `ToM`** | $100\%$ zero-drift exact symbolic execution learned in `< 50` samples | `symbolic-code-and-cognitive-llm-world-models` |
| **Multi-Minute Exploration without Scene Forgetting** | **3D Frustum-Indexed Memory (`WorldMem`) + Hierarchical Timescales** | Exact loop closure after 30 minutes + physical/epipolar consistency verification | `long-horizon-memory-and-consistent-world-simulation` |

## 2. Three Fundamental Laws of World Model Design
1. **Match State Abstraction to the Downstream Consumer**:
   - If a **human** views the output (playable game engine, VR telepresence, driving sensor validation), use **Generative Video / 4DGS**.
   - If an **autonomous planner (`CEM`/`MPPI`/`MCTS`)** consumes the output at $1,000$ rollouts/sec, **never decode pixels inside the planning loop** — plan directly in compact latent, 3D occupancy, slot, or symbolic Python state!
2. **Teacher-Forcing $\ne$ Autoregressive Rollout Stability**:
   - A world model with `0.001` 1-step teacher-forced error will still diverge within 20 self-fed steps if trained exclusively on clean ground-truth history! Always train with **`Diffusion Forcing` (independent per-frame noise)**, **scheduled history corruption ($\sigma_{\text{aug}}$)**, or **multi-step open-loop rollout loss ($H = 4\text{–}8$)**!
3. **Never Confuse Visual correlation with Action Causality**:
   - Passive video pretraining often attributes motion to background correlations rather than agent action $a_t$ (e.g., predicting brake lights cause deceleration rather than pedal action!). Enforce action controllability via **Classifier-Free Action Guidance dropout**, **Inverse-Dynamics (`IDM`) cycle loss**, and counterfactual random-action data mixtures!
