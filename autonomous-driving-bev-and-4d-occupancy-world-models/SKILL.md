---
name: autonomous-driving-bev-and-4d-occupancy-world-models
description: Architect and train Autonomous-Driving & Mobile-Navigation World Models using Multi-Camera BEV & Tri-Perspective Lifting, 4D Semantic & Flow Voxel Occupancy Forecasting (OccWorld, Cam4DOcc, DriveWorld), Ego-Pose Alignment, and Reactive Multi-Agent Counterfactual Simulation.
triggers: [occupancy world model, 4d occupancy, occworld, bev world model, bevformer, tri-perspective view, driveworld, gaia-1, autonomous driving world model, semantic voxel forecasting, closed loop driving simulation]
aliases: [4d-occupancy-world-model, bev-world-model, occworld, autonomous-driving-world-model, closed-loop-driving-sim]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[occworld-4d|bev-lifting|reactive-traffic|sensor-sim]"
---

# Autonomous-Driving `BEV` & 4D Semantic Occupancy World Models Playbook

Use this skill when designing spatial-temporal world models for **autonomous vehicles, drones, warehouse AMRs, and outdoor mobile robots** fusing surround cameras, LiDAR, radar, and ego-kinematics to forecast 3D physical space and plan collision-free trajectories.

## 1. Why 4D Voxel Occupancy Beats 3D Bounding-Box World Models
3D bounding-box trackers recognize only a closed list of rigid cuboids (`car`, `pedestrian`, `cyclist`) — completely blind to **open-set irregular hazards** (overturned cargo, articulated excavator arms, road debris, overhanging branches)!
- **4D Semantic + Flow Occupancy Grid $\mathbf{O}_t \in \{0..C\}^{X \times Y \times Z}$ (`200 × 200 × 16` at `0.4m` voxels)**:
  - Models **every cubic decimeter of 3D space** (`empty`, `drivable_surface`, `general_static_obstacle`, `dynamic_vehicle` + 3D voxel velocity vector $(v_x, v_y)$) purely from surround RGB video or self-supervised LiDAR/NeRF ray rendering!
- **Multi-View 2D $\to$ 3D `BEV` / `TPV` Lifting + Ego-Motion Alignment**:
  - Lift multi-camera features via explicit depth-distribution frustums (`LSS` Lift-Splat-Shoot supervised by LiDAR/stereo depth) + `BEVFormer` 3D pillar deformable cross-attention (or factorized **Tri-Perspective View `TPV` $[XY, XZ, YZ]$ orthogonal planes** cutting $O(X Y Z)$ memory to $O(XY + XZ + YZ)$!).
  - **CRITICAL Ego-Pose Alignment Invariant**: Between frame $t-1$ and $t$, the ego vehicle translates and rotates by $\Delta T_{t-1 \to t} \in SE(3)$! **Always spatially warp historical $\text{BEV}_{t-1}$ features into frame $t$'s ego coordinate system via bilinear `grid_sample` using $\Delta T_{t-1 \to t}$ *before* temporal fusion**, or static curbs/buildings smear unpredictably whenever ego turns!

## 2. Forecasting 4D Occupancy + Joint Ego Planning (`OccWorld` / `DriveWorld`)
1. **3D Scene `VQ-VAE` Compression**:
   - Directly predicting $200 \times 200 \times 16 = 640,000$ dense voxels per future timestep is sparse ($> 90\%$ air!) and memory-heavy. Collapse the vertical $Z$-axis into multi-height BEV channels, quantize into a compact multi-scale $50 \times 50$ discrete Scene Token map via 3D `VQ`/`FSQ` (weighted with **Lovász-Softmax + Geo-Scal / Sem-Scal IoU loss** so rare `0.05%`-volume pedestrians/poles aren't drowned out by `92%` empty air!), and predict future scene tokens autoregressively!
2. **Disentangling Ego-Motion from World Dynamics (Eliminating the Inertia Shortcut!)**:
   - **Top Autonomous World-Model Bug**: If ego velocity $v_t$ is fed naively alongside past frames without counterfactual diversity, the planner/world-model learns a trivial **kinematic inertia shortcut** ("if moving fast, keep moving fast; if stopped behind car, stay stopped forever" — causal confusion!).
   - **Fix**: Condition step $t \to t+1$ transition explicitly on **planned relative ego waypoint action** $\Delta \mathbf{p}_{t+1} = (\Delta x, \Delta y, \Delta \psi)$, apply **ego-velocity dropout ($20\text{–}30\%$)**, and verify counterfactual steering interventions (`swerve left` vs `hard brake` from identical history $\mathbf{O}_{\le t}$)!

## 3. Closed-Loop Reactive Multi-Agent Traffic Simulation
- **Why Non-Reactive Log-Replay Evaluation Fails**: If ego brakes slightly harder than the logged human driver, non-reactive logged trailing cars drive straight through ego's rear bumper!
- Couple the 4D Occupancy / Sensor World Model (`GAIA` / `DriveArena`) with **reactive surrounding-agent policies** (`SMART` / `MotionLM` tokenized discrete trajectory tokens `[B, N_agents, T]` with symmetric local-frame relative pairwise attention + `k`-disks collision constraint) so surrounding vehicles yield, lane-change, and brake realistically in response to counterfactual ego actions!

## 4. Verification
- Evaluate **Future Occupancy `mIoU` & Non-Empty Geometry `IoU`** at `[1s, 2s, 3s]` horizons, **Camera-Ray Rendering Depth Error** (eliminates invisible hallucinated "thick walls" behind visible surfaces — train only on **camera-visible ray masks** when supervising from sparse LiDAR!), and closed-loop **Collision Rate + Off-Road Rate + Progress (`PDMS` / `NavSim`)**.

## Related skills
- `spatial-vision-and-graph-attention` — Multi-Scale `Deformable Attention` radial initialization for `BEVFormer`.
- `interactive-video-diffusion-world-models` — conditioning multi-camera surround video generation on forecasted 4D occupancy layouts.
