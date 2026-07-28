# Apex Overdrive

> A browser-based 3D racing game — get in, hit the gas, and see how clean you can take the corners.

**[▶ Play it live](https://apex-overdrive-tumo.netlify.app/)**

## What is Apex Overdrive?

Apex Overdrive is a lightweight 3D car racing game that runs entirely in the browser, built with Vite and a public 3D car model rendered on a race track. No install, no login — open the link and drive.

This was built during a TUMO "Code Smarter with AI" workshop, with a track's worth of features packed into a short build window.

## Controls

| Key | Action |
| --- | ------ |
| `↑` / `W` | Accelerate |
| `↓` / `S` | Brake / Reverse |
| `←` / `A` | Steer left |
| `→` / `D` | Steer right |

*(Update this table if your actual key bindings differ.)*

## Tech Stack

- **Vite** — dev server and build tooling
- **JavaScript** — game logic and rendering
- **Three.js-style 3D rendering** *(confirm and swap in the actual library you used, e.g. Three.js / Babylon.js)*
- Public 3D car model assets

## Known Issues

- **Track border collisions are inconsistent** — the car can occasionally clip through or catch on the track's edge geometry instead of bouncing/blocking cleanly. This is the main thing on the list to fix next.
- Built in a short (~7 day) workshop window, so this is a first pass rather than a polished release — expect rough edges.

## Status

Actively playable, not actively maintained. Track collision fixes are the next planned update.

## License

MIT
