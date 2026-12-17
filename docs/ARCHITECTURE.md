# Technical Architecture

## Single-File Static Design

`index.html` is a self-contained static web application designed for zero-build hosting on GitHub Pages (`github.io`) and smooth 60fps performance even on integrated-GPU laptops and tablets.

## Rendering & Performance Choices

- **Engine**: Three.js (`r128`) WebGL renderer with `MeshLambertMaterial` and `MeshBasicMaterial` (avoiding heavy PBR `MeshStandardMaterial` shaders and real-time shadow maps).
- **Instanced Geometry**: The 8 hexagonal Ice Xylophone tiles and particle effects minimize draw calls and avoid per-frame object allocations inside the `requestAnimationFrame` loop.
- **UI Layer**: Warm low-glare parchment CSS theme (`#f3efe4`, `#2c3740`, `#568c80`, `#d4a85a`) with zero `backdrop-filter` blur passes to keep compositing fast on mobile Safari and low-spec devices.

## Procedural Web Audio

- All music and sound effects are synthesized client-side using the Web Audio API (`sine` and `triangle` oscillators only—no external audio asset downloads).
- Includes a warm 3/4 winter celesta/marimba waltz loop and an 8-note C-major scale mapped to the ice xylophone tiles.

## State & Persistence

- Game state lives purely in memory during each session.
- Only lightweight UI preferences (such as selected language) are stored locally in browser `localStorage`.
