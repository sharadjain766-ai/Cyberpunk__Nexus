<div align="center">

<img src="assets/banner.svg" alt="Cyberpunk Nexus, a game by Sharad Jain" width="100%">

<img src="assets/tagline.svg" alt="Outrun the grid. Own the night." width="600">

<br>

![Three.js](https://img.shields.io/badge/Three.js-r128-00f0ff?style=for-the-badge&logo=threedotjs&logoColor=white&labelColor=1a0036)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-ff2bd6?style=for-the-badge&logo=javascript&logoColor=white&labelColor=1a0036)
![Single file](https://img.shields.io/badge/Single%20file-~28%20KB-8b5cff?style=for-the-badge&labelColor=1a0036)
![Mobile](https://img.shields.io/badge/Desktop%20%2B%20Mobile-ready-00f0ff?style=for-the-badge&labelColor=1a0036)

**A 3D neon racing game that runs in your browser. No install, no build step, no downloads.**

Designed and developed by **[Sharad Jain](#-credits)**

</div>

<img src="assets/divider.svg" alt="" width="100%">

## ⚡ Quick start

```bash
# 1. Unzip, then open the file directly
open index.html            # macOS
start index.html           # Windows
xdg-open index.html        # Linux

# 2. Or serve it locally
python3 -m http.server 8000
# then visit http://localhost:8000
```

> The game loads Three.js and two fonts from a CDN, so you need an internet connection the first time.

<img src="assets/divider.svg" alt="" width="100%">

## 🎮 How to play

Drive through a neon city, dodge traffic and barriers, and collect power-ups. The faster you go, the more points you earn, and the road gets harder the longer you survive.

| Action | Keyboard | Mobile |
| --- | --- | --- |
| Accelerate | `W` or `↑` | **GAS** button |
| Brake | `S` or `↓` | **BRK** button |
| Steer left | `A` or `←` | ◀ button |
| Steer right | `D` or `→` | ▶ button |
| Pause or resume | `P` or `Esc` | **PAUSE** button |
| Mute | `M` | **SOUND** button |

### Pickups

| Pickup | Look | Effect |
| --- | --- | --- |
| Credit | Gold ring | +100 score |
| Shield | Cyan wireframe | Absorbs your next crash |
| Nitro | Pink wireframe | 5 seconds of extra speed, smash through traffic, double score |

### Difficulty

| Level | Top speed | Traffic |
| --- | --- | --- |
| Easy | 230 km/h | Sparse |
| Normal | 290 km/h | Balanced |
| Hard | 350 km/h | Dense and fast |

<img src="assets/divider.svg" alt="" width="100%">

## ✨ Features

- **Neon city:** procedural skyscrapers with glowing windows, neon gantries, a glowing road and a retro sun
- **Detailed sports car:** clear-coat body, glass cabin, spinning wheels, underglow, tail lights and nitro flames
- **Gameplay:** traffic, barriers, collision detection, hull damage, shield, nitro and rising difficulty
- **Scoring:** distance, score, credits, top speed and a saved high score
- **Cinematic camera:** orbiting menu camera, smooth chase camera, speed-based field of view and crash shake
- **Effects:** particle sparks and explosions, speed lines, dynamic neon lights
- **Interface:** animated loading screen, menu, settings, countdown, HUD, pause and game-over screens
- **Audio:** engine sound that follows your speed, crash and pickup effects, looping synth music, volume sliders and mute
- **Responsive:** keyboard on desktop, touch buttons on mobile, safe-area aware layout

<img src="assets/divider.svg" alt="" width="100%">

## 🚀 Performance

The game is built to start fast and stay smooth on modest hardware.

- **One small file:** the whole game is about 28 KB, with no images, models or audio files to download
- **Everything is generated at runtime:** road, window and glow textures are drawn on canvas, and all sounds come from the Web Audio API
- **Object pooling:** traffic, barriers, coins and power-ups are created once and reused, so there is no garbage-collection stutter during play
- **Recycled world:** buildings and gantries loop back to the horizon instead of being created and destroyed
- **One draw call for effects:** all sparks and explosions share a single particle system, and speed lines share another
- **Cheap materials:** buildings, road and neon strips use unlit materials, so they cost very little to render
- **Fog hides spawning:** obstacles appear inside thick fog, so there is no pop-in
- **Pixel ratio cap:** rendering is limited to 2x on desktop and 1.5x on touch devices
- **Smart pausing:** the game pauses by itself when you switch tabs or windows
- **Time-step clamp:** large frame gaps are capped so physics never jumps

<img src="assets/divider.svg" alt="" width="100%">

## 🗂 Project structure

```
cyberpunk-nexus/
├── index.html        # the complete game (HTML, CSS and JavaScript)
├── README.md
└── assets/
    ├── banner.svg    # animated header
    ├── tagline.svg   # typing animation
    └── divider.svg   # animated divider
```

## 🛠 Customize

Open `index.html` and search for these names.

| What to change | Look for |
| --- | --- |
| Difficulty values | `const DIFF` |
| Car colour | `mkCar(0xff2bd6, true)` |
| Colours of the city | `--c`, `--p`, `--v` in the CSS |
| Fog distance | `FogExp2` |
| Number of buildings | `16` in the `city` loop |
| Music notes | `const BASS` |

## 🌐 Deploy

| Host | Steps |
| --- | --- |
| **GitHub Pages** | Push the folder, then open Settings, Pages, and choose the main branch |
| **Netlify** | Drag the unzipped folder onto [app.netlify.com/drop](https://app.netlify.com/drop) |
| **Vercel** | Run `npx vercel` inside the folder |

## 🧭 Roadmap

- [ ] Opt-in online leaderboard
- [ ] Bloom and real-time shadows
- [ ] More car skins and tracks
- [ ] Gamepad support

## 🙌 Credits

<div align="center">

<img src="assets/divider.svg" alt="" width="100%">

**Cyberpunk Nexus** was designed and developed by **Sharad Jain**.

Built with [Three.js](https://threejs.org). Fonts: Orbitron and Rajdhani from Google Fonts.

Copyright © 2026 Sharad Jain. All rights reserved.

</div>
