# Differential Equations Explorer

Interactive journeys through the differential equations that describe motion, diffusion, waves and resonance — with live RK4 integration, direction fields, phase portraits and animated PDE solutions.

### [Launch App](https://brendanjameslynskey.github.io/Differential_Equations_Explorer/)

---

## What is this?

A single-page interactive tool that brings the core topics of ordinary and partial differential equations to life. Each section has its own card with sliders, presets and live plots; underneath the surface a proper RK4 integrator solves the equations in real time and Fourier expansions drive the PDE animations.

## Topics

| Topic | What you can do |
|-------|-----------------|
| **First-order ODEs & direction fields** | Pick from a gallery (y'=y, y'=−xy, y'=x²+y², logistic, y'=sin(x)−y, Ricatti and more). Click anywhere to drop a seed and integrate a trajectory forward and backward with RK4. |
| **Damped driven harmonic oscillator** | Sliders for ζ, ω₀, Ω, F. See y(t), the resonance curve |H(Ω)|, and the characteristic-equation roots in the complex plane. |
| **Phase portraits (2×2 linear systems)** | Edit the matrix entries or load presets (spiral, centre, saddle, node). Eigenvalues, eigenlines and a classification are shown alongside the trajectories. |
| **Series solutions** | Bessel J_n (power series), Legendre P_n (stable recurrence), and the Airy equation y'' = xy integrated by RK4 from user-chosen initial conditions. |
| **Wave equation (1D)** | u_tt = c² u_xx on a fixed string. Toggle between d'Alembert's travelling-wave solution (with reflections) and the separation-of-variables normal-mode sum. Animated in real time. |
| **Heat equation (1D)** | u_t = α u_xx. Pick an initial profile (step, triangle, sine, spike) and watch the Fourier sine series decay mode-by-mode. |
| **Green's function** | Convolve the impulse-response kernel G(t) of the damped oscillator with an arbitrary forcing F(t) from a gallery (pulse, step, square wave, chirp, twin pulses, smooth random). |

## Features

- **Live RK4 integrator** in pure JavaScript — no pre-baked trajectories
- **Clickable direction fields** — drop seeds wherever you like
- **Real-time PDE animations** at ~25 fps using `Plotly.react`
- **Resonance, damping regimes and root loci** for the linear oscillator
- **Trace–determinant classification** of 2×2 systems with eigenlines
- **KaTeX-rendered formulas** throughout
- **Dark theme** UI, fully responsive

## Built with

- [Plotly.js](https://plotly.com/javascript/) for interactive plotting
- [KaTeX](https://katex.org/) for formula rendering
- Vanilla HTML/CSS/JS — no build step, no dependencies to install
