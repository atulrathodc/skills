---
name: interactive-video-diffusion-world-models
description: Build real-time action- and 6-DoF camera-controlled Generative Video World Models (Genie-2/3, Cosmos-Predict, Oasis, DIAMOND, GameNGen) using Diffusion Forcing, 3D Causal Spatiotemporal VAEs, Plucker Ray Conditioning, and KV-Cached Rolling Denoising.
triggers: [video world model, interactive video generation, diffusion forcing, genie world model, cosmos world model, oasis world model, gamengen, diamond world model, plucker coordinates, causal video vae, history noise augmentation]
aliases: [interactive-video-world-model, diffusion-forcing, genie-world-model, cosmos-world-model, plucker-camera-control]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[diffusion-forcing|causal-3d-vae|plucker-camera|realtime-rollout]"
---

# Interactive Action- & Camera-Conditioned Video Diffusion World Models Playbook

Use this skill when building playable, real-time ($20\text{–}60\text{ FPS}$) or photorealistic **generative video world simulators** (`Genie-2/3`, `NVIDIA Cosmos`, `Oasis`, `GameNGen`, `DIAMOND`, `Matrix`) driven step-by-step by user keyboard/joystick controls, robot actions, or 6-DoF camera poses.

## 1. Why Standard Video DiTs Fail Interactively (And the `Diffusion Forcing` Fix)
Standard text-to-video models (`Sora` / `Wan` bidirectional DiTs) denoise an entire fixed 5-second clip jointly at a **single scalar noise level $t$** with full future-to-past attention — making frame-by-frame live action injection impossible and causing severe drift at clip boundaries!
1. **`Diffusion Forcing` (Independent Per-Frame Noise Training — Mandatory!)**:
   - Replace scalar clip timestep $t$ with a **vector of independent per-frame noise levels** $\mathbf{t} = (t_1, t_2, \dots, t_F) \sim \mathcal{U}[0, 1]^F$ (mixed with $20\%$ monolithic & causal pyramid schedules) inside a **block-causal Spatiotemporal `DiT`** (tokens in frame $f$ attend bidirectionally within frame $f$ and causally to frames $< f$)!
   - **Why it unlocks everything**: At inference, past frames sit in the KV cache at low/zero noise ($t_{<f} \approx \sigma_{\min}$) while new frame $f$ (or a sliding pyramid pipeline of frames $f..f+3$ at staggered noise levels $[0.25, 0.5, 0.75, 1.0]$!) denoises in just **$2\text{–}4$ rectified-flow / EDM steps per frame** with full causal KV-cache reuse!
2. **History Noise-Conditioning Augmentation (`GameNGen` / `DIAMOND` Anti-Drift Trick)**:
   - Even with `Diffusion Forcing`, autoregressive rollouts accumulate subtle high-frequency quantization/ODE errors that push clean history out-of-distribution after 50 frames.
   - **Exact Fix**: During training (and/or conditioning), corrupt clean past context frames $x_{<f}$ with variable **known Gaussian noise level $\sigma_{\text{ctx}} \in [0, 0.3]$** and pass $\sigma_{\text{ctx}}$ into `adaLN`! At test time, injecting a tiny stabilization noise $\sigma_{\text{ctx}} \approx 0.05$ masks rollout artifacts so the model continuously **self-heals** over multi-minute interactive play!

## 2. Strictly Causal 3D Spatiotemporal `VAE` Tokenizer (`Cosmos-Tokenizer` Rule)
- **NEVER use a symmetric temporal `Conv3d` VAE** for an interactive world model! Symmetric temporal convolutions leak future frame $t+1$ into latent $z_t$, causing shape mismatch or blur when decoding frame-by-frame live!
- Pad temporal `Conv3d(kernel_size=(k_t, k_h, k_w))` **exclusively on the past (`replicate` first-frame padding of size `k_t - 1`, zero future padding!)** and use causal temporal attention so frame $0$ encodes solo at full crispness and subsequent chunks stream causally ($4 \times 8 \times 8$ latent compression, `16` channels, KL/FSQ regularized with `PatchGAN` + `LPIPS` + 3D Gram/optical-flow temporal loss).

## 3. Fine-Grained Action & 6-DoF Camera `Plücker Ray` Conditioning
- **Discrete / Continuous Controller Actions**: Embed button bitmasks + continuous mouse/joystick $(\Delta\text{yaw}, \Delta\text{pitch})$ per frame and inject via **frame-synchronous `adaLN-Zero`** (never pool actions across temporal chunks — if $4$ video frames share 1 latent step, concatenate the 4 sub-frame actions `[a_{4k}, a_{4k+1}, a_{4k+2}, a_{4k+3}]` in exact temporal order so `4`-frame sub-step timing isn't lost!).
- **Pixel-Exact 6-DoF Camera Pose Control (`Plücker Coordinates`)**:
  - Global `[R | t]` matrices injected via `adaLN` struggle to align pixel motion with camera intrinsics $K$. Instead, compute dense per-pixel **6D Plücker Ray Embeddings** $\mathbf{P}(u, v) = (\mathbf{d},\; \mathbf{o} \times \mathbf{d}) \in \mathbb{R}^6$ (expressed relative to frame 0's canonical camera coordinate frame!), downsample to patch resolution, and add directly to noisy video patch tokens!
- **Action Classifier-Free Guidance (`Action-CFG`)**: Drop action/camera conditioning to a learned null token $\varnothing_a$ on $10\text{–}15\%$ of training clips; at runtime, light `Action-CFG` ($w_a \in [1.2, 2.0]$) or **History Guidance** sharpens responsiveness to rapid steering/jump inputs!

## 4. Real-Time Inference Acceleration (`< 40 ms` / Frame)
- Combine **4-step Consistency / `DMD2` Distribution-Matching Step Distillation** + **Rolling Pyramid Denoising** + **Sliding-Window + Sink Frame KV Cache** + `FP8` Tensor Cores to stream $720\text{p}$ interactive worlds at $20\text{–}30+$ FPS on a single GPU.

## 5. Verification
- Test **Zero-Latency Action Responsiveness** (measure frame delta between pressing `"Jump"`/`"Turn Right"` and optical-flow motion onset — must be **1 frame**, zero lag!), **500-Frame Closed-Loop PSNR/FID Stability** (no color saturation blow-up or contrast wash-out!), and **Inverse-Dynamics (`IDM`) Action Recovery Rate $> 90\%$**.

## Related skills
- `diffusion-llm-and-flow-matching-training` — `adaLN-Zero`, Logit-Normal shifted flow-matching, and `REPA` training acceleration.
- `long-horizon-memory-and-consistent-world-simulation` — adding 3D spatial pose memory (`WorldMem`) so rooms persist when turning around.
