---
name: periodic-implicit-and-spiking-activations
description: Implement sinusoidal, wavelet, variable-frequency, audio-harmonic, physics-informed (PINN), and neuromorphic spiking surrogate-gradient activations (SIREN, WIRE, FINER, Gaussian, Snake, LIF Heaviside surrogate gradients).
triggers: [siren, periodic activation, sinusoidal activation, wire wavelet, finer activation, snake activation, bigvgan, implicit neural representation, pinn activation, spiking neural network, surrogate gradient, lif neuron]
aliases: [siren, snake-activation, periodic-activations, implicit-neural-activations, spiking-surrogate-gradients, pinn-activations]
allowed-tools: Read, Write, Edit, Grep, Glob, Bash
argument-hint: "[siren|wire|finer|snake|pinn|snn]"
---

# Periodic, Implicit (INR/PINN), Audio & Spiking Activations Playbook

Use this skill for coordinate-based Implicit Neural Representations (SDFs, images, 3D fields, NeRFs), Physics-Informed Neural Networks (PINNs solving PDEs), neural audio waveform synthesis (`Snake`), and Spiking Neural Networks (`SNN` LIF/IF surrogate gradients).

## 1. Implicit Neural Representations (`SIREN`, `WIRE`, `FINER`, `Gaussian`)
Standard `ReLU` MLPs suffer severe **spectral bias** (learning only low frequencies unless paired with external Fourier Positional Encoding) and have **identically zero second derivatives** ($\nabla^2 \operatorname{ReLU}(x) = 0$ a.e.), making them unusable for Poisson/Helmholtz/Wave PDEs!
- **`SIREN` ($\sin(\omega_0 (W x + b))$, $\omega_0 = 30.0$)**:
  - $\frac{d}{dx}\sin(\omega_0 x) = \omega_0 \cos(\omega_0 x)$ is itself a phase-shifted SIREN, accurately supervising value, gradient ($\nabla f$), and Laplacian ($\Delta f$) simultaneously.
  - **MANDATORY SIREN Weight Initialization (Standard Kaiming/Xavier Fails Completely!)**:
    - **First layer (`is_first=True`)**: $W \sim \mathcal{U}\left(-\frac{1}{d_{\text{in}}}, +\frac{1}{d_{\text{in}}}\right)$ with coordinate inputs normalized to $[-1, 1]$ so $\omega_0 W x$ spans multiple periods.
    - **Hidden layers (`is_first=False`)**: $W \sim \mathcal{U}\left(-\frac{\sqrt{6 / d_{\text{in}}}}{\omega_0}, +\frac{\sqrt{6 / d_{\text{in}}}}{\omega_0}\right)$ — dividing by $\omega_0$ preserves $\arcsin$-normal distribution variance across arbitrarily deep layers!
- **`FINER` ($\sin(\omega_0 (|x| + 1) x)$)**: Scales instantaneous frequency dynamically with bias/amplitude $|x| + 1$; initialize first-layer bias $b \sim \mathcal{U}(-k, k)$ (e.g., $k = 5\text{–}10$) to unlock broad multi-scale high-frequency capacity without tuning $\omega_0$ sensitivity.
- **`WIRE` (Complex Gabor Wavelet $\exp(i \omega_0 x - |s_0 x|^2)$)**: Localizes *both* frequency ($\omega_0 \approx 20$) and space ($s_0 \approx 10$), suppressing global ringing artifacts on sharp edges, CT/MRI tomography, and noisy images.
- **`Gaussian` ($\exp(-x^2 / (2\sigma^2))$, $\sigma \approx 0.05\text{–}0.1$)**: Non-periodic smooth alternative immune to SIREN init fragility.

## 2. Audio & Periodic Inductive-Bias Activations (`Snake`)
- **`Snake` ($x + \frac{1}{\alpha} \sin^2(\alpha x) = x + \frac{1}{2\alpha}(1 - \cos(2\alpha x))$)** (BigVGAN, Descript Audio Codec / DAC):
  - Unlike $\sin(x)$ (which is non-monotonic and difficult to optimize in deep residual CNNs), `Snake`'s derivative is $1 + \sin(2\alpha x) \in [0, 2]$ — **strictly monotonic ($\ge 0$) with mean gradient `1.0` AND periodic harmonic extrapolation!**
  - Parameterize channel-wise frequency in **log-space** ($\alpha = \exp(\log\_\alpha)$ or clamp $\alpha \ge 10^{-4}$) to guarantee $\frac{1}{\alpha}$ never divides by zero, and pair with anti-aliased $2\times$ upsample-activate-downsample filters (`Activation1d` Kaiser low-pass) in high-fidelity vocoders to prevent folded aliasing harmonics.

## 3. Physics-Informed Neural Networks (`PINN`) Derivative Rule
- Whenever a loss function calls second- or higher-order autograd (`torch.autograd.grad(..., create_graph=True)` for $\partial_{xx} u$, Navier-Stokes viscosity, Schrödinger, elasticity), **ONLY use $C^\infty$ smooth activations** (`Tanh`, `SiLU`, `GELU`, `Sin`/`SIREN`, `Softplus`).
- Never use `ReLU`, `LeakyReLU`, `HardSwish`, or `ELU` ($\operatorname{ELU} \in C^1$ only; its second derivative jumps discontinuously at $x=0$, destabilizing L-BFGS PDE solvers). Always train PINNs in **FP32 or FP64** (BF16/FP16 finite precision ruins higher-order PDE residuals).

## 4. Spiking Neural Networks (`SNN`) Surrogate Gradients
- Spiking LIF/IF neurons emit binary spikes via the Heaviside step $\Theta(V - V_{\text{th}})$, whose true derivative is the Dirac delta ($0$ almost everywhere, $\infty$ at $V_{\text{th}}$).
- Override `backward` in a custom `autograd.Function` using a smooth **Surrogate Gradient** around $u = V - V_{\text{th}}$:
  - **Arctan surrogate**: $\frac{\partial S}{\partial V} = \frac{\alpha / 2}{1 + (\frac{\pi}{2} \alpha u)^2}$ ($\alpha \approx 2.0$)
  - **Fast-Sigmoid surrogate**: $\frac{\partial S}{\partial V} = \frac{1}{(1 + k |u|)^2}$ ($k \approx 10\text{–}25$)
  - Keep surrogate integral $\int_{-\infty}^{\infty} \Theta'(u)\,du \approx 1$ so gradient norm neither explodes nor vanishes across $T$ unrolled timesteps.

## 5. Verification
- For `SIREN`, assert pre-activation std at hidden layers 2..5 stays $\approx \sqrt{1/3}$ ($\approx 0.577$ after divided by $\omega_0$) before training starts.
- For `PINNs`, verify `second_grad = autograd.grad(first_grad.sum(), coords, create_graph=True)[0]` is non-zero, continuous across $x=0$, and finite.
- For `Snake`, test $\alpha \to 10^{-4}$ stability (`output ≈ x`, zero `NaN` division) and non-negative derivative `grad >= 0`.

## Related skills
- `computational-science-and-simulation` — PDE residual verification, conservation laws, and dimensional checks.
- `learnable-adaptive-and-spline-activations` — exclude `Snake` $\alpha$ from `weight_decay`.
- `activation-functions-guide` — global activation taxonomy.
