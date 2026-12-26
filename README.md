# Pen Fight 3D

A cinematic 3D pen-fight game set in a school environment, built with **Three.js**, **Rapier 3D physics**, and **Vite**. Runs directly in the browser (Chrome recommended, best with sound on).

---

## Project Overview

Pen Fight 3D brings the classic classroom desk game to life in 3D with physically simulated pen flicks, spin mechanics, rival AI opponents, animated characters, and a story-driven progression. Players aim, pull back, and flick their pen across the desk to knock the opponent's pen off the table in best-of-three rounds.

---

## Features & Gameplay

- **3D Physics-Based Pen Combat:** Powered by `@dimforge/rapier3d-compat` for realistic collisions, momentum, friction, and off-center spin.
- **Cinematic Presentation:** Post-processing pipeline (`postprocessing`, `n8ao` ambient occlusion), dynamic camera angles, and lightmapped school environments.
- **Story & Matches:** Multi-scene narrative with Hindi and English voiceovers, Hinglish/English/off subtitles, and rival AI opponents.
- **Custom Web Audio & Lip Sync:** Procedural DSP, background score, crowd sounds, and character lip-syncing.
- **Scene Jump Support:** Query parameters (`?at=`, `&quick`, `&auto=yes`, `&lang=en` / `&lang=hi`) for jumping directly to specific scenes or matches.

---

## Tech Stack

- **3D Rendering:** [Three.js](https://threejs.org/) (`three`)
- **Physics Engine:** [Rapier 3D](https://rapier.rs/) (`@dimforge/rapier3d-compat`)
- **Post-Processing & AO:** `postprocessing`, `n8ao`
- **Build Tool & Dev Server:** [Vite](https://vite.dev/)
- **Asset Tooling:** `@gltf-transform/cli`

---

## Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/Babul422/pen-fight-3d.git
   cd pen-fight-3d
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

---

## Running Locally

Start the development server:

```bash
npm run dev
```

Open [http://localhost:5178](http://localhost:5178) in your browser.

To create and preview a production build:

```bash
npm run build
npm run preview
```

The preview server runs at [http://localhost:5179](http://localhost:5179).

---

## Project Structure

```text
pen-fight-3d/
├── docs/              # Architecture & asset documentation
├── public/            # Static models, audio, textures, and HDRI assets
├── src/
│   ├── audio/         # DSP, sound effects, music score, and lip-sync
│   ├── chars/         # Character loading, cast, and arm IK
│   ├── core/          # Engine loop, event bus, and camera controller
│   ├── pens/          # Pen models, materials, shapes, physics, and rival AI
│   ├── story/         # Story progression, match logic, and EN/HI scripts
│   ├── ui/            # Menus, HUD, settings, and styling
│   ├── world/         # School environment, lightmaps, and reflections
│   └── main.js        # Application entry point
├── tools/             # Asset & build helper scripts
├── index.html         # App entry HTML
├── package.json       # Project metadata and scripts
├── THIRD_PARTY.md     # Third-party asset and library licenses
├── vercel.json        # Static deployment configuration
└── vite.config.js     # Vite configuration
```

---

## Controls & Gameplay Instructions

| Control | Action |
|---|---|
| **Drag empty space, scroll, or pinch** | Look around the desk, zoom in or out |
| **Press `1`, `2`, `3` (during match), `R`** | Switch camera presets (Sit, Lean in, Side) / Reset view |
| **Press on your pen, pull back, release** | Flick your pen (pull further for more power; off-center for spin) |
| **Click or `Space`** | Advance dialogue |
| **`1`, `2`, `3` or Arrow keys + `Enter`** | Select choices and pens |
| **Hold `F`** | Fast-forward a cutscene |
| **`Esc`** | Pause menu and settings |

**Rule:** A pen that falls off the desk loses the round. Matches are best of three.

### Scene Jump Query Parameters

Append `?at=<scene>` to the URL to jump directly to a scene:
`title`, `corridor`, `offer`, `lesson`, `dream`, `behind`, `party`, `ask`, `caught`, `fight1`–`fight4`, `after1`–`after4`, `zoya`, `window`, `kabir`, `invite`, `teacher`, `terrace`, `eleven`, `copy`, `monday`.

Optional flags: `&quick` (skip match intro), `&auto=yes` (auto-play), `&lang=en` or `&lang=hi` (skip language popup).

---

## Future Improvements

- Additional pen types with distinct weight and balance profiles
- Local or online multiplayer versus mode
- Expanded tournament/arcade mode outside the story campaign
- Mobile touch-control refinements

---

## Attribution & Third-Party Licenses

This repository is an independent continuation based on the original open-source project [`vivekmishraishere/pen-fight-3d`](https://github.com/vivekmishraishere/pen-fight-3d). The original repository did not include a root `LICENSE` file; all original code and asset rights remain with their respective creators.

Third-party assets and libraries used in this project include:
- **MakeHuman / MPFB** community assets (CC0)
- **Microsoft Rocketbox Avatar Library** motion-capture clips (MIT License)
- **Poly Haven** textures and lighting (CC0)
- **Topview** generated voices, music, and crowd sounds
- **three.js**, **postprocessing**, **n8ao**, **Rapier**, **Vite**, and **glTF-Transform**

See [THIRD_PARTY.md](THIRD_PARTY.md) for full license texts and attribution details.
