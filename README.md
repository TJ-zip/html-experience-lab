# PRISM / Interactive Creative Lab

A polished, dependency-free HTML experience designed to demonstrate how much can be built with the native web platform alone.

## Features
- Three generative visual systems: constellation networks, flow fields, and orbital blooms
- Real-time particle simulation with pointer repulsion and click bursts
- Adjustable particle count, movement speed, and connection distance
- Four palettes, remix button, pause/reset, PNG export, and fullscreen
- Responsive interface, keyboard shortcuts, semantic controls, reduced-motion-aware styling
- High-DPI canvas rendering with device pixel ratio scaling
- No packages, build step, API keys, frameworks, or external assets

## Run locally
Open `index.html` in any modern browser. That's it.

## Keyboard shortcuts
| Key | Action |
|---|---|
| Space | Pause / resume |
| R | Remix settings |
| S | Download PNG |

## Deploy
Enable GitHub Pages in repository Settings → Pages, choose **Deploy from a branch**, select `main` and `/ (root)`, and save. The site will then be served as a static page.

## Architecture
All code is intentionally contained in `index.html` to demonstrate semantic HTML, responsive CSS, accessible UI controls, Canvas 2D, animation loops, pointer events, ResizeObserver, and client-side file export without a toolchain.

## Notes
The particle-link algorithm is O(n²) and capped at 350 particles for a reasonable browser experience. This is a creative demo, not a physics engine benchmark. Fullscreen availability varies by browser.

## License
MIT. See `LICENSE`.
