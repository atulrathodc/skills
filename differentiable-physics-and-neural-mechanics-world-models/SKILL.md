---
name: differentiable-physics-and-neural-mechanics-world-models
description: Build physics-consistent World Models using Differentiable Physics Simulators (NVIDIA Warp, MuJoCo MJX, Brax, SHAC short-horizon optimization), Learned Particle/Mesh Graph Simulators (GNS, MeshGraphNets with symplectic Verlet & random-walk noise), and Structure-Preserving Hamiltonian/Lagrangian Neural Networks (HNN/LNN).
triggers: [differentiable physics, nvidia warp, mujoco mjx, brax physics, shac, short horizon actor critic, graph network simulator, gns, meshgraphnets, hamiltonian neural network, lagrangian neural network, symplectic integrator, grey-box physics]
aliases: [differentiable-physics, graph-network-simulator, meshgraphnets, hamiltonian-lagrangian-nn, shac-physics]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[warp-mjx-shac|gns-meshgraphnet|hamiltonian-lnn]"
---

# Differentiable Physics, Particle/Mesh `GNS` & `Hamiltonian`/`Lagrangian` World Models

Use this skill when building physical world simulators for **deformable solids, fluids, cloth, granular media, articulated robotics, orbital/mechanical systems, and finite-element meshes** where analytical conservation laws and multi-thousand-step rollout stability are non-negotiable.

## 1. Differentiable Physics Engines (`Warp`, `MuJoCo MJX`, `DiffTaichi`) & Curing Contact Chaos
Differentiating directly through analytical ODE/PDE solvers yields exact first-order physical gradients $\frac{\partial s_{t+1}}{\partial a_t}$ (vs noisy zeroth-order `PPO` trial-and-error), **but naive backprop-through-time (`BPTT`) over $T > 100$ steps fails catastrophically** for two mathematical reasons:
1. **Lyapunov Spectrum Explosion**: Unrolling chain-rule Jacobians $\prod_{t=1}^{500} J_t$ through chaotic multi-body dynamics causes gradient norms to grow as $e^{\lambda_{\max} T} \to 10^{30}$ (`NaN`), while clipping the exploded 500-step gradient reduces it to pure directional noise!
2. **Discontinuous Coulomb Contact Cliffs**: Hard rigid-body collision (`distance > 0` $\implies$ zero contact gradient; `distance <= 0` $\implies$ impulse jump!) creates flat plateaus where gradient descent cannot "see" an upcoming grasp or footstep 1 mm away!
- **Three Exact Engineering Solutions (`SHAC` + Soft Contact + Implicit Adjoint)**:
  - **`SHAC` (Short-Horizon Actor-Critic)**: Truncate differentiable physics rollouts to short windows **$H = 16\text{–}32$ steps**, detach gradients at window boundaries, and attach a smooth learned **Terminal Value Critic $V_\phi(s_{t+H})$** (trained via TD($\lambda$))! Smooths contact cliffs globally while harnessing exact analytical physics gradients locally ($10\text{–}50\times$ faster humanoid/dexterous convergence than PPO!).
  - **Compliant Soft-Contact Curriculum (`MJX` / Barrier Potentials)**: Start training with slightly compliant soft contact margins (`solref` / IPC log-barrier distance $\hat{d}$) so pre-contact proximity gradients guide the policy into contact, then anneal stiffness to realistic hard values.
  - **Implicit Adjoint Differentiation**: Never unroll 200 internal Newton/CG linear-solver iterations on the autograd tape! Solve forward to equilibrium $s^*$ without grad, then solve **one single linear adjoint equation** $( \partial R / \partial s^* )^T \lambda = \nabla_{s^*} \mathcal{L}$ in backward!

## 2. Learned Particle & Mesh Graph World Models (`GNS`, `MeshGraphNets`)
Simulates million-particle fluids, sand, cloth, and structural stress $10\text{–}100\times$ faster than FEM/SPH solvers using `Encode -> M-step Message Passing -> Decode` over dynamic radius/mesh graphs:
- **Four Mandatory Rollout-Stability Invariants**:
  1. **Predict Accelerations $\ddot{\mathbf{x}}_t$, NEVER Raw Next Positions $\mathbf{x}_{t+1}$!**: Integrate via **Symplectic Semi-Implicit Euler** ($\dot{\mathbf{x}}_{t+1} = \dot{\mathbf{x}}_t + \Delta t \, \hat{\mathbf{a}}_t,\;\; \mathbf{x}_{t+1} = \mathbf{x}_t + \Delta t \, \dot{\mathbf{x}}_{t+1}$) using normalized acceleration targets!
  2. **Strict Translation Equivariance**: **NEVER feed absolute world coordinates $\mathbf{x}_i$ into node encoders!** Feed only finite-difference **past velocity history** $(\dot{\mathbf{x}}_{t-4:t})$, boundary-distance vectors (clamped to radius $R_c$), material properties, and **relative edge displacements** $(\mathbf{x}_i - \mathbf{x}_j, \|\mathbf{x}_i - \mathbf{x}_j\|_2)$!
  3. **Random-Walk Training Noise ($\sigma_{\text{noise}} \approx 3\times 10^{-4}$)**: Corrupt input velocity histories during 1-step training with cumulative random-walk noise (adjusting target acceleration to compensate so 1-step correction pulls drifted particles back onto the physical manifold!) — extends stable open-loop rollouts from $30$ steps to **$2,000+$ steps**!
  4. **World-Space Collision Edges (`Cloth` / Self-Contact)**: Augment fixed mesh-topology edges with dynamic spatial k-D tree radius edges $(\|\mathbf{x}_i - \mathbf{x}_j\| < r_{\text{world}})$ so folding cloth doesn't pass through itself!

## 3. Structure-Preserving `Hamiltonian` (`HNN`) & `Lagrangian` (`LNN` / `Dissipative Port-Hamiltonian`) Networks
- Instead of learning unconstrained vector fields $\dot{z} = f_\theta(z)$ (whose numerical energy drifts monotonically!), parameterize a **scalar Hamiltonian energy $H_\theta(\mathbf{q}, \mathbf{p})$** (plus symmetric positive-semi-definite Rayleigh dissipation $D_\theta(\mathbf{q})\ge 0$ + control port $G_\theta(\mathbf{q}) \mathbf{u}$ for actuated systems with friction!):
  $$\dot{\mathbf{q}} = +\frac{\partial H_\theta}{\partial \mathbf{p}}, \qquad \dot{\mathbf{p}} = -\frac{\partial H_\theta}{\partial \mathbf{q}} - D_\theta(\mathbf{q})\frac{\partial H_\theta}{\partial \mathbf{p}} + G_\theta(\mathbf{q})\mathbf{u}$$
- Integrate exclusively with a **Symplectic Integrator (`Leapfrog` / `Störmer–Verlet` / `RK4-Symplectic`)** — naive explicit Euler violates Liouville phase-space volume and adds artificial energy even on an exact Hamiltonian!

## 4. Verification
- Run a **1,000-step unforced closed-system rollout ($\mathbf{u} = 0, D = 0$)** and assert total energy $|H(t) - H(0)| / |H(0)| < 10^{-3}$ remains bounded without secular drift, and verify `GNS` predictions are $100\%$ invariant to shifting the entire scene by $+[1000, -500, 250]$.

## Related skills
- `geometric-equivariant-and-scientific-architectures` — $E(3)$/$SE(3)$ molecular force fields & `FNO` spectral PDE operators.
- `computational-science-and-simulation` — dimensional homogeneity & Courant–Friedrichs–Lewy (`CFL`) timestep checks.
