# Coolant

*A Bad Ideas Works production.*

You are a small robot with a small fishing boat on **Rusty-VIII**, a planet where everything is a machine. Its ocean is the planet's ancient cooling system. The coolant pays well and rusts you while it does.

This is the **first playable slice**: one harbour, one stretch of sea, fishing, rust, battery, hull damage, pressure-surge storms and a shipwright with upgrades. Also Rivet, the husky-model robo-dog, who does nothing and is perfect.

## Run it

Open `index.html` in a browser. It is a single file: no build step, and Three.js loads from a CDN.

If your browser complains about loading modules from `file://`, serve the folder:

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Controls

| Key | Action |
|---|---|
| W / S | Throttle lever up / down (it stays where you leave it) |
| A / D | Rudder |
| X | Cut throttle |
| Space or E | Context action: lower the magnet line, reel, tie up at the dock |
| C | Cycle camera: chase, high, Rivet cam |
| H | Swap the hub island between the hand-made model and the procedural one |
| T | Call a tow (costs bolts, you lose your catch) |

Touch controls appear on phones and tablets.

## How a trip works

1. Cast off from the harbour.
2. Find glowing drone schools on the radar. Rarer species live further out.
3. Slow down near a school and lower the magnet. Hold to winch up and keep the amber marker in the green zone.
4. Watch **rust** (builds up away from the harbour, faster in surges), **battery** (drains with throttle) and **hull** (collisions, lightning, full throttle in heavy seas).
5. Get home before a pressure surge, sell the catch, pay for de-rusting and fit upgrades.

Rust at 100% or hull at 0% means the harbour tug drags you home: you pay a fee and lose the catch.

Progress (bolts, upgrades, stats) is saved in the browser's localStorage.

## Code map

Everything is in `index.html`, split into labelled sections in the script:
`CONFIG · SAVE · STATE · INPUT · WORLD (sky, sea, islands) · BOAT · RIVET · SCHOOLS · FISHING · SURGE · AUDIO · HUD · CAMERA · LOOP · BOOT`.

Tuning numbers (prices, speeds, rust rates, species, upgrades) live at the top in `CFG`, `SPECIES`, `UPGRADES` and `PRICES`.

For debugging, `window.__coolant` exposes the game state in the browser console.

See [`docs/DESIGN.md`](docs/DESIGN.md) for the setting and the roadmap, and [`docs/HUB_ISLAND.md`](docs/HUB_ISLAND.md) for the hub island modelling brief.
