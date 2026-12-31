# Pelican Coast Ride — Metrics

Generated 2026-12-31 (America/Los_Angeles). Companion document to `index.html`.

## 1. Deliverables

| File | Size | Role |
|---|---|---|
| `index.html` | 84,090 bytes / 1,983 lines | The entire scene: single self-contained HTML file, no build step |
| `preview-hero.png` | 1,130,056 bytes | Headless-Chrome capture of the hero camera at golden hour (t = 3 s) |
| `metrics.md` | this file | Scene/kinematic constants, measured runtime metrics, verification log |

Runtime dependency: `three@0.160.0` from jsDelivr via an import map (needs network on first load).
All geometry, materials, and textures are procedural — no external assets.

## 2. Run & controls

Open `index.html` in any modern browser (`file://` works).

- Mouse: drag = orbit, wheel = zoom, right-drag = pan (OrbitControls).
- HUD: camera presets **Hero 3/4 / Low Wheel / Portrait / Top-Down**, light moods **Morning / Golden Hour / Twilight**, speed slider, pause.
- Deep links: `?cam=hero|wheel|portrait|top` (aliases `lowwheel`, `topdown`), `?mood=morning|golden|twilight`, `?t=<seconds>` (sim-time jump with physics pre-warm), `?speed=<m/s>`, `?debug=1` (live metrics overlay, §5).

## 3. Kinematic correctness relations

All angles are exact integrals of ground distance — no per-frame accumulation drift.

| Relation | Formula / constant | Value at default v = 5.2 m/s |
|---|---|---|
| Wheel spin | `wheelAngle = −distance / WHEEL_R`, `WHEEL_R = 0.34 m` | ω = 15.29 rad/s ≈ 146 rpm |
| Chain constraint | `ω_crank · RING_R = ω_wheel · COG_R`, `RING_R = 0.095`, `COG_R = 0.045` | gear ratio 2.111 : 1 |
| Crank spin | `crankAngle = −distance · (COG_R / (RING_R · WHEEL_R)) + 0.6` | ω = 7.24 rad/s ≈ 69 rpm; chain speed 0.688 m/s |
| Pedal leveling | `pedalR.rotation.z = −crankAngle`; `pedalL = −crankAngle − π` (left arm group pre-rotated π) | pedals stay horizontal through every revolution |
| Chain travel | `CHAIN_LINKS = round(chainPath.total / 0.024)` instanced links on the tangent-wrap path | 68 links, loop ≈ 1.63 m |
| Leg IK | analytic two-bone solve, `LEG_L1 = 0.40`, `LEG_L2 = 0.52` (reach envelope 0.92 m), hip anchor + knee pole vector; foot target = pedal platform world position | feet locked to pedals |
| Wing IK | `WING_L1 = 0.36`, `WING_L2 = 0.42` (reach 0.78 m), shoulder anchor; target = grip world position | hands locked to handlebars |
| Scarf | verlet chain, `SCARF_SEGS = 15` (16 points), segment 0.075 m, 4 constraint iterations; forces in real m/s²: gravity −3, airflow lift `v · 0.78`, flutter ±3.8; integrated as `a·dt²` | streams behind at ride speed, clears tail fan |
| Rider bob / lean | crank-synchronous: bob `0.011·(1−cos 2θ)/2`, roll `0.012·sin(2θ+1.2)`, steer lean `steer · 0.15` | subtle pedal cadence |

## 4. Scene composition (static)

Instanced meshes (9 draw-call batches for 268 repeated objects):

| Instance batch | Count |
|---|---|
| Deck planks | 110 (loop 24.84 m) |
| Rail posts / top rails / mid rails | 17 each (loop 26.35 m) |
| Lamp poles / arms / bulbs | 5 each (loop 31 m) |
| Grass blades | 90 (18 clumps × 5, loop 30.6 m) |
| Chain links | 68 |

All loops scroll at the same ground speed via modular offsets, so plank seams, rails, lamps and grass stay phase-locked with wheel rotation. Other counts: 215 mesh objects, 1 points object (90 spray particles), 3 lights (sun directional, hemisphere ambient, lamp point), 10 textures, 23 shader programs.

## 5. Measured runtime metrics

Measured in headless Chrome (`--headless=new --disable-gpu`, i.e. SwiftShader **software** rasterization) at 1600×900, hero camera, golden hour, v = 5.2 m/s. Read live from a `?debug=1` DOM overlay via CDP `Runtime.evaluate` after 6 s of wall-clock time; render stats cross-checked against a `--virtual-time-budget` run (identical within ±3).

| Metric | Value | Note |
|---|---|---|
| Frame rate | **13.1 fps** | software rasterizer only — not representative of GPU hardware; scene is light (§4) |
| Draw calls / frame | 200–205 | |
| Triangles / frame | 52,021–52,131 | |
| Points drawn | 90 | spray particles |
| Lines drawn | 0 | |
| Geometries in memory | 182–185 | |
| Textures in memory | 10 | |
| Compiled shader programs | 23 | |
| Mesh objects / instanced meshes | 215 / 9 | |
| Lights | 3 | |

## 6. Verification log

- **Syntax**: module script extracted and passed `node --check` (bundled Node v24) after every edit round.
- **Rendered & visually inspected** (headless Chrome screenshots, stability-wait on PNG size): hero / portrait / low-wheel / top-down at golden hour; hero at morning; portrait at twilight; 4× zoom crop of the drivetrain (chain wrap, pedal levelness, foot lock).
- **Fixes applied during verification**: scarf force scaling (`a·dt²`, was ~60× too stiff); steering composed about world UP via quaternion; left-pedal π counter-rotation phase; chain link instance colors multiplied by a dark base color (links read black); lighthouse band z-fighting; horizon seam band; sun azimuths moved over the ocean; fish re-seated into the basket; scarf lift raised to clear tail feathers; top-down preset framing tightened; deep-link param aliases (`lowwheel`→`wheel`, `topdown`→`top`).

## 7. Reproduction commands

```powershell
# syntax check (extract module script, then node --check)
python .verify-extract.py   # writes .verify-main.mjs from index.html
node --check .verify-main.mjs

# screenshot at a chosen sim time / camera / mood
chrome --headless=new --disable-gpu --no-first-run --user-data-dir=<isolated> `
  --window-size=1600,900 --screenshot=out.png --virtual-time-budget=4000 `
  "file:///.../index.html?cam=hero&t=3"

# runtime metrics: append the ?debug=1 overlay probe (see §5), read via CDP
chrome --headless=new --disable-gpu --remote-debugging-port=9333 "...index.html?debug=1&t=2"
node -e "fetch('http://127.0.0.1:9333/json/list')..."  # Runtime.evaluate on #metricsOverlay
```

## 8. Known limitations

- FPS figure is software-rendered; no adaptive quality or resolution scaling is implemented.
- First load requires network access for the Three.js CDN import map.
- Scarf verlet chain has no self-collision; extreme steer angles can interpenetrate the body.
- Single scene state: no persistence of speed/camera/mood across reloads (deep links only).