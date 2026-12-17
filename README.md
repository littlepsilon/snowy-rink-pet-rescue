# Snowy Rink Pet Rescue ⛸️

A cozy, relaxing 3D winter ice-skating browser game built with Three.js and procedural Web Audio. Glide across a snowy village rink with one hand, play the 8-note C-major ice xylophone, and guide adorable pets back to your warm cabin yard.

[![Play Now](https://img.shields.io/badge/Play%20Now-GitHub%20Pages-568c80?style=for-the-badge)](https://littlepsilon.github.io/snowy-rink-pet-rescue/)
[![Watch 30s Trailer](https://img.shields.io/badge/YouTube-30s%20Trailer-c27e8f?style=for-the-badge&logo=youtube)](https://youtu.be/AFmc6B6ku3k)
[![License: MIT](https://img.shields.io/badge/License-MIT-d4a85a?style=for-the-badge)](./LICENSE)

![Live 3D Gameplay Preview](./assets/promo/preview.gif)

## Highlights

- **Instant Visual Onboarding**: Clean picture-first 3-step start strip and uncluttered top HUD with a circular sun timer.
- **One-Hand Mouse & Touch Skating**: Smooth ice-glide controls with gentle pet magnetism and a 4-slot convoy trail.
- **3 Cozy Modes**: Choose between 90s (`🐣 ⭐`), 120s (`🦊 ⭐⭐`), and 140s (`🦁 ⭐⭐⭐`) sessions with calibrated pacing.
- **Interactive Winter World**: 8-note hexagonal C-major ice xylophone (`InstancedMesh`), growing snowballs, species-distinct pet dances, playful Blackfang, and warm twilight visuals.
- **Gentle Audio & Built-in Break Prompts**: Soft 3/4 winter celesta/marimba waltz synthesized in real time via Web Audio, plus optional cozy rest prompts every 3 rounds.
- **3 Languages Built In**: Instant switching between English (`EN`), Bahasa Melayu (`BM`), and Korean (`한국어`).

## Screenshots

| Start Screen | Live 3D Gameplay |
| :---: | :---: |
| ![Start Screen](./assets/screenshots/start-screen-en.png) | ![Live Gameplay](./assets/screenshots/live-gameplay.png) |

## Run Locally

No build step is required. Open `index.html` through any static local server:

```bash
git clone https://github.com/littlepsilon/snowy-rink-pet-rescue.git
cd snowy-rink-pet-rescue
python3 -m http.server 8000
```

Then visit `http://localhost:8000/`.

## Documentation

- [Game Guide](./docs/GAME_GUIDE.md) — Controls, modes, and interactive rink features
- [Architecture](./docs/ARCHITECTURE.md) — Single-file structure, rendering optimization, and Web Audio synthesis
- [Privacy Policy](./PRIVACY.md) — Zero-tracking, zero-ads local-only notice
- [Changelog](./CHANGELOG.md) — Release history
