# ⚡ 2D FDTD Electromagnetic Simulator

A real-time 2D finite-difference time-domain (FDTD) solver for Maxwell's equations, running entirely in the browser.

## Features

- **TMz mode** FDTD solving Ez, Hx, Hy on a 300×300 grid
- **Mur absorbing boundary conditions** (first-order ABC)
- **Interactive tools:** place point/plane sources, draw PEC conductors and dielectrics
- **Multiple colormaps:** Blue-White-Red, Hot, Cool, Phase
- **Field visualization:** Ez, |H|, or energy density
- **6 presets:**
  - Double Slit — wave diffraction & interference
  - Waveguide — parallel plate with bend
  - Resonant Cavity — rectangular cavity with coupling aperture
  - Dielectric Lens — convex lens focusing a plane wave
  - Corner Reflector — 90° PEC reflector
  - Yagi Array — driven element with reflector and directors

## Physics

The simulation solves the 2D transverse-magnetic (TMz) Maxwell's equations:

```
∂Hx/∂t = -(1/μ₀) ∂Ez/∂y
∂Hy/∂t =  (1/μ₀) ∂Ez/∂x
∂Ez/∂t =  (1/ε)  (∂Hy/∂x - ∂Hx/∂y)
```

Using the Yee grid with leapfrog time-stepping. PEC boundaries enforce Ez=0, dielectrics modify the local permittivity.

## Run

Open `index.html`. No dependencies.

## License

MIT
