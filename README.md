# Black Hole – Gravitational Lensing Simulation

A real-time, interactive black hole simulation rendered entirely in the browser using WebGL and GLSL shaders. It visualises gravitational lensing, a glowing accretion disk with relativistic Doppler shift, and a procedurally generated starfield — all running at 60 fps on any modern device.

---

## Features

- **Schwarzschild geodesic ray marching** — each pixel fires a ray that is numerically bent around the black hole following the approximate Schwarzschild null-geodesic equation, placing the photon sphere at `r = 1.5 · RS`.
- **Accretion disk** — a flat disk in the equatorial plane spanning from the innermost stable circular orbit (ISCO = 3 RS) out to 14 RS.
  - Temperature follows a power-law approximation to the Novikov-Thorne profile (hottest near the ISCO).
  - Relativistic Doppler beaming: the approaching side is brighter and blue-shifted; the receding side is dimmer and red-shifted.
  - Co-rotating turbulence pattern driven by Keplerian angular velocity.
- **Blackbody (Planckian) colour** — stellar and disk colours are computed from a fast Tanner-Helland blackbody approximation covering 3 000 K – 30 000 K.
- **Procedural starfield** — multi-scale hash-noise point stars plus a diffuse Milky Way band.
- **ACES filmic tone mapping** and gamma correction (γ = 2.2).
- **Interactive camera** — orbit, tilt, and zoom with mouse or touch.

---

## How to Run

No build step, server, or installation is required.

### Option 1 – Open directly in a browser (simplest)

1. Locate `blackhole.html` in the project folder.
2. Double-click the file — it will open in your default browser.
3. The simulation starts immediately.

> **Note:** A live internet connection is needed on first load to fetch Three.js from the CDN (`cdn.jsdelivr.net`). After that the page is self-contained.

### Option 2 – Serve locally (recommended for development)

If you want to avoid any browser security restrictions on local files:

```bash
# Python 3
python3 -m http.server 8080
```

Then open [http://localhost:8080/blackhole.html](http://localhost:8080/blackhole.html) in your browser.

---

## Controls

| Action | Mouse | Touch |
|---|---|---|
| Orbit (rotate view) | Click & drag | Single-finger drag |
| Tilt up / down | Click & drag vertically | Single-finger drag vertically |
| Zoom in / out | Scroll wheel | Pinch |

Camera distance is clamped between **3 RS** (just outside the photon sphere) and **40 RS**.

---

## Physics Notes

| Symbol | Value | Meaning |
|---|---|---|
| `RS` | 1.0 | Schwarzschild radius (G = c = 1 units) |
| `M` | 0.5 | Black hole mass (`RS = 2M`) |
| `ISCO` | 3.0 | Innermost stable circular orbit (3 RS) |
| `ROUT` | 14.0 | Outer accretion disk radius |
| `NSTEP` | 800 | Ray-march iterations per pixel |

The geodesic integrator uses an adaptive step size — fine near the horizon, coarse far away — for accuracy without excess computation.

---

## Dependencies

| Library | Version | Source |
|---|---|---|
| [Three.js](https://threejs.org/) | 0.158.0 | CDN (loaded at runtime) |

No other dependencies. All physics and rendering logic is written in plain GLSL and JavaScript inside `blackhole.html`.

---

## Browser Requirements

Any browser that supports **WebGL 1** and **ES5 JavaScript**:

- Chrome / Edge 56+
- Firefox 51+
- Safari 15+
- Mobile Chrome / Safari (touch controls supported)
