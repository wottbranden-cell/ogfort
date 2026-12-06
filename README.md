# OG Island — Chapter One Inspired

A browser-based 3D third-person battle royale prototype built with Three.js.

## Run locally
This project loads Three.js as a JavaScript module, so run it through a local web server (not by double-clicking `index.html`).

```bash
python -m http.server 8000
```
Then open http://localhost:8000.

## Publish with GitHub Pages
1. Create a GitHub repository.
2. Upload `index.html` and `README.md` to the repository root.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Choose branch **main** and folder **/(root)**, then save.
6. Wait for GitHub to provide your Pages URL.

## Controls
- WASD: move
- Mouse: look around (click the world to lock the pointer)
- Space: jump
- Shift: sprint
- Left click: shoot
- R: reload
- Q: build a wall
- E: pick up nearby loot
- 1–5: select inventory slot

## Current prototype features
- Procedurally generated island with colorful terrain, trees, rocks, and POI-style areas
- Third-person player character and follow camera
- Basic AI opponents, hits, eliminations, loot, health and shield
- Shrinking storm, minimap, HUD, and simple wall placement

This is an original fan-made prototype inspired by early battle royale games. It does not include Fortnite proprietary assets, game files, branding, or online services. It is not a full Fortnite recreation or multiplayer game. Three.js is loaded from jsDelivr, so an internet connection is required when playing.
