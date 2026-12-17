# Bliss, alive

The Windows XP Bliss hill rebuilt in real time, then and now, plus a summer meadow, with up to 1,000
GPU-skinned fruit flies flocking with the boids from joethesaint/boids_algo_sim and perching on grass.
Everything is in one file, `index.html` (three.js r161 from jsDelivr), plus the baked fly model `flies.glb`.

## Run it

Browsers block `fetch()` from `file://`, so serve the folder; don't double-click the file:

    cd bliss-alive
    python3 -m http.server 8000
    # open http://localhost:8000/

It's live on GitHub Pages at https://joethesaint.github.io/bliss-alive/. It began as `bliss-alive/` in joethesaint/boids_algo_sim (PR #1).

## Where things are in index.html

Each system has a `// ───── Name ─────` banner, so search for it.

| Look for | What it is |
|---|---|
| `const PRESETS` / `applyPreset` | bliss, autumn, meadow: sun, fog, sky, clouds, hill |
| `float terrainH` (GLSL) and `function terrainH` (JS twin) | the hill; `uShape` = Bliss-only shoulder and swell |
| `cumulusSky` / `cumulus` | clouds (sky dome and the shadow bake use the same field) |
| `grassMaterial`, `function grass()` | procedural grass, near/far rings, near-lens cull (`uNearCull`) |
| `vineyard`, `LEAF_ROWS` | autumn vines: per-plant leaf colour, back-light |
| `meadowTrees` | hedgerow, understory and field trees (instanced) |
| `MAX_FLIES`, `LIVE_ROWS`, `writeAtlas`, `bakedRow` | 1,000 flies: bone atlas (live rows for the nearest 96) |
| `LOD_CAP`, the speck block in `buildFromBin` | LOD budgets per tier; LOD3 is a 200-triangle fly |
| `splatMat`, `writeSplats`, `SPLAT_PX` | far-field swarm: one instanced gaussian-splat quad per fly past the tier's switch size |
| `stepBoids`, `buildSlots`, `updatePerching` | boids (16-neighbour cap), perch slots, landing and take-off |
| `SHOTS`, `director` | follow-the-flock shot director (cuts on a new subject, 0.6–1.2 s blends otherwise) |
| `applyCamera`, `startBlend`, `hardCut` | camera blend/cut layer and the ground rule every mode passes through |
| `trackingShot`, `panTiltShot`, `flyEyeCamera` | Tracking, Pan & tilt and Mounted (fly's-eye) camera modes |
| `simulate`, `SIM_H` | fixed-step simulation (1/60 s, max 4 steps a frame) with interpolated drawing |
| `setSpecimen` | dark Specimen view (camera layer 2) |
| `TIERS`, `gpuInfo`, `tierWhy` | quality tiers 0–3 and the starting tier from device signals |
| `probeFrame`, `governor`, `stepDown`/`stepUp`, `RES_STEPS` | warm-up probe, then the quality ladder (resolution → flies/splats → tier) with hysteresis |
| `watchMemory`, `SpatialHashGrid` | memory watchdog in the stats; allocation-free neighbour grid |
| `SIGNATURE`, `placePhotograph` | the three photo framings |

From the browser console, `window.__dbg` exposes the controls: `setCount(n)`, `applyPreset('bliss')`,
`applyTier(0..3)`, `setView('auto'|'tracking'|'mounted'|'pantilt'|'orbit'|'photo')` (keys 1–6), `camCheck()`, `setSpecimen(true)`, `setPond(true)`, and more.

## Tools (optional)

`tools/` holds the Playwright scripts used to render and check the views headlessly
(`pip install playwright`, Chrome installed; set `THREE_DIR` to a local `node_modules/three` of r161):

    THREE_DIR=/path/to/node_modules/three python3 tools/render_views.py v1 out
    THREE_DIR=/path/to/node_modules/three python3 tools/sweep_all.py   # every preset × tier × view

## Credits

Fly meshes: TuragaLab/flybody (Apache-2.0), see NOTICE.txt. Perching is ported from boids_algo_sim
(credited there to Danny Gelman's Wings, MIT). three.js (MIT).
