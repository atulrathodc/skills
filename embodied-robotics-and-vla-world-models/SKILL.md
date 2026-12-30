---
name: embodied-robotics-and-vla-world-models
description: Build Embodied Robotics Manipulation & Locomotion World Models combining Joint Video-Action Flow Generation (UniSim, UVA, GR00T/Pi0 dynamics), Inverse-Dynamics Video Pretraining (IDM), Subgoal Diffusion Planning (SuSIE), Tactile/Contact Dynamics, and Sim-to-Real Residual & RMA Adaptation.
triggers: [robotics world model, vla world model, vision language action, unisim, joint video action, inverse dynamics model, idm pretraining, subgoal diffusion, susie, sim to real, rapid motor adaptation, rma, residual physics, action chunking]
aliases: [robotics-world-model, vla-world-model, unisim-simulator, sim-to-real-dynamics, inverse-dynamics-idm]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[joint-video-action|idm-video|subgoal-susie|sim2real-rma]"
---

# Embodied Robotics, `VLA` Dynamics & Sim-to-Real World Models Playbook

Use this skill when building world models for **robotic arms, dexterous hands, humanoids, and quadrupeds** — unlocking massive unlabeled human/robot video pretraining, contact-rich imagination planning, policy evaluation without hardware wear, and sim-to-real physical transfer.

## 1. Joint Video–Action World Models & `VLA` Co-Generation (`UniSim`, `UVA`, `GR00T-Dreams`)
Robot teleoperation trajectories $(o_t, a_t)$ are scarce ($100\text{–}10,000$ hrs), while unlabeled human/ego manipulation video $(o_t)$ is $1,000\times$ larger:
1. **Unified Video + Action Chunk Flow-Matching (`UVA` / `π0-World` Architecture)**:
   - Condition on multimodal context `(language goal, wrist + third-person RGB views, proprioception q_t)` and jointly denoise **both future visual latent tokens $\hat{z}_{t+1 : t+K}$ AND continuous $50\text{ Hz}$ motor Action Chunks $\hat{\mathbf{a}}_{t : t+H} \in \mathbb{R}^{H \times d_a}$** ($H = 16\text{–}50$ steps; action chunking cures non-Markovian human pause/hesitation multimodality!).
   - **Modality Masking Trick**: During training, drop action targets on unlabeled internet videos (training visual physics alone) and occasionally **skip visual decoding at test time** (denoising only the lightweight Action Expert stream in `< 10 ms` for `50 Hz` real-time control, while running full visual rollout verification only at key decision milestones!).
2. **Inverse-Dynamics Model (`IDM`) + Latent Action Bootstrapping (`LAPA` / `Genie-Robot`)**:
   - Train a bidirectional non-causal Inverse Dynamics Model $p_\phi(a_t \mid o_{t-1}, o_t, o_{t+1})$ on a small labeled robot dataset (or learn unsupervised quantized **Latent Actions** $\tilde{a}_t$ across cross-embodiment human+robot videos!), annotate millions of unlabeled video transitions with pseudo-actions, pretrain the World Model / VLA, and map latent actions to target robot joint/end-effector deltas with just 30–100 real demos!

## 2. Hierarchical Visual Subgoal World Modeling (`SuSIE` / `UniPi`)
High-frequency motor control ($50\text{–}200\text{ Hz}$) and semantic multi-object contact reasoning operate at radically different timescales:
- **High-Level Visual World Planner (`1 Hz`)**: An image/video edit diffusion model $p_\theta(\hat{o}_{t+\Delta} \mid o_t, \text{instruction})$ imagines **what the scene should visually look like 1–2 seconds in the future** (e.g., mug grasped and lifted 10 cm).
- **Low-Level Goal-Conditioned Flow Policy (`50 Hz`)**: Tracks $(o_t, q_t, \hat{o}_{t+\Delta}) \to \mathbf{a}_{t : t+16}$ — requires **zero language annotations** to train (trained self-supervised on arbitrary `(frame_t, frame_{t+Δ}, actions)` slices from unlabeled play trajectories!), automatically retrying failed grasps until visual reality $o_t$ matches imagined subgoal $\hat{o}_{t+\Delta}$!

## 3. Sim-to-Real Contact Physics, Residual World Models & `RMA`
Analytical rigid-body simulators (`Isaac Lab`, `MuJoCo MJX`) run at $100,000+$ FPS on GPU, **but fail on soft deformables, cable drag, actuator backlash, and discontinuous Coulomb stick-slip friction**:
1. **Grey-Box Residual Dynamics ($f_{\text{sim}} + \Delta_\theta$)**:
   - Predict only the **Sim-to-Real Residual** $\hat{s}_{t+1} = f_{\text{sim}}(s_t, a_t) + \Delta_\theta(s_{t-k:t}, a_{t-k:t})$ bounded by spectral norm / physical torque limits, zero-initialized at step 0 so analytical gravity & kinematics hold globally while $\Delta_\theta$ corrects actuator delay (`15–30 ms` real motor latency — **always simulate action-queue delay randomization during training!**) and nonlinear joint friction!
2. **Online System Identification via `RMA` (Rapid Motor Adaptation)**:
   - Phase 1 (Sim): Condition policy/dynamics on ground-truth privileged physics vector $\mathbf{e}_t$ (payload mass, friction $\mu$, terrain compliance, motor strength) projected to extrinsics latent $z_t = \mu(\mathbf{e}_t)$.
   - Phase 2 (Supervised Distillation): Train a causal 1D-CNN/Transformer **Adaptation Module** $\hat{z}_t = \phi(s_{t-50:t}, a_{t-50:t})$ to infer $z_t$ purely from the last $0.5\text{ s}$ of real joint error discrepancies (`commanded_pos - actual_pos` instantly reveals payload weight and surface slip!) — adapting to unseen real-world payloads in `< 0.5 seconds`!

## 4. Verification
- Validate real-robot policy rankings inside your learned `UniSim` / Offline World Model first (**Pearson correlation $r > 0.85$** between simulated world-model success rate and real hardware rollout success rate!), enforce **joint-limit, velocity, and self-collision safety clamps** on every output action chunk, and test `20 ms` simulated motor latency robustness.

## Related skills
- `self-supervised-world-models-and-jepa-training` — `V-JEPA 2` action-conditioned `CEM` latent trajectory planning.
- `differentiable-physics-and-neural-mechanics-world-models` — `MuJoCo MJX` / `NVIDIA Warp` differentiable contact mechanics.
