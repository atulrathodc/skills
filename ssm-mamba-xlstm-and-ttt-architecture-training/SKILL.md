---
name: ssm-mamba-xlstm-and-ttt-architecture-training
description: Design and train sub-quadratic State-Space, Recurrent-Matrix, and Fast-Weight Neural Memory architectures including Mamba-2 (SSD), RWKV-7, xLSTM (sLSTM/mLSTM), Test-Time Training (TTT-Linear/MLP), and Titans long-term neural memory.
triggers: [mamba-2 architecture, selective state space, rwkv-7, xlstm, slstm, mlstm, test-time training layer, ttt-linear, ttt-mlp, titans architecture, neural long-term memory, fast weights]
aliases: [mamba2-training, rwkv7-training, xlstm-architecture, titans-memory, test-time-training-layers]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[mamba2|rwkv7|xlstm|ttt|titans]"
---

# `Mamba-2` (SSD), `RWKV-7`, `xLSTM` & `Titans` / `TTT` Neural-Memory Training Playbook

Use this skill when building and training modern linear-time recurrent, state-space, and fast-weight test-time-learning sequence architectures (or interleaving them into hybrid backbones).

## 1. `Mamba-2` (`SSD` Structured State Space Duality) Design & Init Invariants
`Mamba-2` unifies Selective SSMs and Linear Attention by constraining the state transition matrix $A_t = a_t I$ to a scalar-times-identity per head, expanding state dimension $N = 64\text{–}128$ ($8\times$ larger than Mamba-1!) while running entirely on **Tensor Core blocked GEMMs** (`chunk_size = 128` or `256`):
1. **Parallel Projection Block Layout**:
   - Unlike Mamba-1 (sequential $X \to \text{Linear} \to \Delta, B, C$), `Mamba-2` projects $[Z;\; X, B, C;\; \Delta] = \operatorname{Linear}(u)$ **in parallel** at block entry (enabling clean Tensor Parallel `TP` column/row sharding!), passes `[X, B, C]` through grouped depthwise causal **`Conv1d(kernel_size=4)` + `SiLU`**, runs the `SSD` scan, applies **`GroupRMSNorm` gated by `SiLU(Z)`** (`norm(y * silu(z))` or `norm(y) * silu(z)`), and projects out via `out_proj`.
2. **MANDATORY Initialization & Optimizer Rules (Diverges Without These!)**:
   - Parameterize continuous decay rate in log-space (`A = -exp(A_log)` so $A < 0 \implies e^{\Delta_t A} \in (0, 1)$ strictly stable!) and step size $\Delta_t = \operatorname{softplus}(\text{dt} + \text{dt\_bias})$ with `dt_bias` inverse-softplus initialized uniformly in $\log[\Delta_{\min}=0.001, \Delta_{\max}=0.1]$.
   - **Set `weight_decay = 0.0` on `A_log`, `D` (skip vector), `dt_bias`, and `Conv1d` biases**, and keep `A_log`, `dt_bias`, and intra-chunk cumulative decay sums in **`float32`**!

## 2. `RWKV-7` ("Goose") & `xLSTM` (`sLSTM` + `mLSTM`)
- **`RWKV-7`**: Replaces scalar vector-state decay with a **data-dependent rank-1 generalized delta transition matrix** $S_t = S_{t-1} (\operatorname{diag}(w_t) - \hat{\kappa}_t^T (a_t \odot \hat{\kappa}_t)) + v_t^T k_t$ ($w_t \in (0, 1)$ decay, $a_t$ in-context learning rate, $\|\hat{\kappa}_t\|_2 = 1$ normalized removal key), solving state-tracking/Automata ($NC^1$) tasks that pure diagonal SSMs (`Mamba-1/2`) provably cannot represent!
- **`xLSTM` Stabilization Trick**: Exponential gating $i_t = \exp(\tilde{i}_t)$ overflows FP32 immediately unless tracked via an explicit **log-domain stabilizer state** $m_t = \max(\log f_t + m_{t-1},\; \tilde{i}_t)$, scaling $i'_t = \exp(\tilde{i}_t - m_t)$ and $f'_t = \exp(\log f_t + m_{t-1} - m_t)$ inside `mLSTM` matrix-memory covariance cells!

## 3. Fast-Weight Neural Memory: `TTT` (Test-Time Training) & `Titans` (`MAC`/`MAG`/`MAL`)
Fixed linear state matrices compress history only via linear outer products. **`TTT`** and **`Titans`** make the hidden state itself the **weights $W_t$ of a small inner neural network** (e.g., 2-layer MLP or Linear+LayerNorm) trained *online* on the incoming sequence via self-supervised reconstruction loss $\ell(W; x_t) = \|f_W(k_t) - v_t\|_2^2$:
- **`Titans` Surprise + Momentum + Weight-Decay Update**:
  $$S_t = \eta_t S_{t-1} - \theta_t \nabla_W \ell(W_{t-1}; x_t), \qquad W_t = (1 - \alpha_t) W_{t-1} + S_t$$
  - High gradient norm ("surprise") writes salient events into long-term neural memory $W_t$; adaptive forget gate $\alpha_t \in (0, 1)$ prevents memory saturation over multi-million-token streams; **`MAC` (Memory as Context)** concatenates retrieved long-term memory tokens + persistent meta-tokens with a local sliding-window full-attention core!
- **Chunkwise Dual-Form Outer-Loop Training (No Sequential Token Autograd!)**:
  - Never unroll `torch.autograd.grad` token-by-token across $S = 8192$! Group tokens into mini-batches of $b = 16\text{–}64$ tokens, compute analytical closed-form inner gradients $\nabla_W \ell$ across the mini-batch via parallel matrix multiplications, and optimize outer projection parameters ($W_K, W_V, W_Q, \eta, \theta, \alpha$) via standard outer-loop AdamW/Muon!

## 4. Verification
- Test **step-by-step stateful recurrent inference** (`state` carried token-by-token) against **parallel chunkwise prefill** on an odd prime sequence length (`S = 317`) and assert output parity (`atol=1e-4` FP32).
- Evaluate on **synthetic state-tracking / parity / associative recall (`MQAR`)** probes early in training to confirm transition gates aren't collapsing to zero memory (`A_log -> +inf`).

## Related skills
- `linear-recurrent-and-hybrid-attention` — `Gated DeltaNet` WY parallelization & `3:1–7:1` hybrid `GQA` interleaving.
- `mlx-kernels` — custom parallel scan / chunked Metal kernels on Apple Silicon.
