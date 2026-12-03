# Hub island: modelling brief

The hub island is Harbour Sector 4: the dock, warehouses, crane and beacon at the centre of the map. This brief explains how to build a replacement model that drops straight into the game.

## Files

- [`assets/reference/hub-island-blockout.glb`](../assets/reference/hub-island-blockout.glb): the island as the game builds it today. Import it and model over it.
- [`docs/hub-island-blueprint.svg`](hub-island-blueprint.svg): top-down plan with measurements.

![Hub island blueprint](hub-island-blueprint.svg)

## Units and axes

- **1 unit = 1 metre.** The boat is about 10 m long and 4.6 m wide. The pilot robot is about 2.4 m tall.
- The game is Y-up, and **north is −Z**. Sea level is **Y = 0**.
- Blender's glTF importer converts this for you. In Blender: **north is +Y, up is +Z, sea level is Z = 0**, and the island centre sits at (0, −64).
- Keep the model where it is: **don't recentre it**. The game places the file at the world origin as-is.

## What must stay where it is

The gameplay depends on these. If you want to move something, tell me and I'll change the code to match.

| Thing | Game position (x, z) | Notes |
|---|---|---|
| Docking zone | centre (9, 4), radius 18 | Open water. The boat must be able to drive in from the north. |
| Boat mooring spot | (9, 4), facing north | Leave about 6 m of open water around it. |
| Dock | x −3.5 to 3.5, z 7 to 14 above water | Deck top at y = 1.6. The current blockout runs on into the island to z = 37 and Warehouse3 sits on its end. That's a leftover from my first pass, so feel free to fix it. What matters is a dock the boat can come alongside next to the mooring spot. |
| Island collision | centre (0, 64), radius 51 | The boat bounces off this circle. |
| Beacon lamp | (−14, y 29.5, 68) | The blinking light players steer home by. Keep it tall and visible from far away. |
| Harbour shelter | radius 70 around (9, 4) | Calm water. Nice place for breakwaters and buoys. |

## Waves

Waves in the harbour are gentle (about ±0.5 m), but out at sea in a surge they reach about ±3 m. So:

- Anything meant to be dry should sit at least **1.5 m above sea level**.
- Extend shorelines, pilings and rocks down to about **y = −3**, so you never see under the island when a wave dips.

## Required names

Name these objects in Blender. The game finds them by name:

| Name | Type | Purpose |
|---|---|---|
| `HubIsland` | root empty | Parent of everything. |
| `DockSpot` | empty | Where the boat moors. Its position becomes the docking zone centre. |
| `Beacon` | empty | Where the game puts the blinking glow sprite. |

Optional:

- `Collider_<anything>`: cylinders that the game will turn into collision circles (centre and radius taken from the cylinder) and hide. Add these if the coastline changes shape.
- Any material with **Emission** set will glow in the dark (windows, lamps, signs). Please do use these; the harbour should look lit up during a surge.

## Budget and style

- **Up to about 30,000 triangles** for the whole hub, and **8 materials or fewer**.
- Textures are optional. If you use them, 2048×2048 at most, embedded in the GLB.
- Keep the file **under 8 MB**.
- **Style:** low-poly, flat-shaded, rusty machine-world. Rust browns, oxidised orange, dull steel, teal coolant accents and warm window light. Everything on Rusty-VIII is a machine, so hills are scrap heaps, trees are antenna masts and the lighthouse is a beacon on a pump tower.
- Ideas: a little kennel for Rivet on the dock 🐺, a bait-and-battery shop sign, the shipwright's slipway, pipes running into the sea (it's a coolant system, after all).

## Exporting from Blender

File → Export → glTF 2.0, with:

- Format: **glTF Binary (.glb)**
- Include: Selected Objects off (or select `HubIsland` and its children)
- Transform: **+Y Up** on
- Mesh: **Apply Modifiers** on
- Apply all transforms on the root first (Ctrl+A → All Transforms), then put the objects back into the hierarchy if needed.

Name it `hub-island.glb` and send it over.

## How the game uses it

- The game loads `assets/hub-island.glb` at startup and hides the procedural island.
- If the file is missing or fails to load, the procedural island stays (the browser console says why).
- `DockSpot` moves the docking zone, `Beacon` places the blinking glow, and `Collider_*` meshes replace the hub's collision circles. Without colliders, the old circles are used.
- Materials get flat shading, to match the rest of the world.
- Press **H** in the game to swap between the model and the procedural island and compare them.
- To update the model, replace `assets/hub-island.glb` and push. GitHub Pages redeploys automatically.

Note: opening `index.html` straight from disk (`file://`) can't load the model. Use `python3 -m http.server` (see the README).
