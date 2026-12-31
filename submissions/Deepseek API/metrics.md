# Session metrics

> Snapshot read directly from this session’s own DSH transcript at report-writing time.

| Metric | Value |
|---|---:|
| **Total token usage** | **27,745,051 tokens** |
| **Input tokens** | **144,194 tokens** (+ 27,333,632 cache-read input tokens) |
| **Output tokens** | **267,225 tokens** |
| **Total elapsed time** | **0h 31m 18s (1,879 s)** |

## Accounting

- **Source:** own session transcript `session.v4.jsonl.zstd` (session `[session ID removed]`), decompressed and summed over all `assistant/message` usage records.
- **Records included:** 111 assistant usage records; 130 tool calls made during the build.
- **Token reconciliation:** uncached input 144,194 + cache-read input 27,333,632 + output 267,225 = **27,745,051 total tokens** (the transcript’s summed `totalTokens` field).
- **Other usage fields:** cache-write tokens 0; recorded reasoning tokens 0.
- **Session created:** Dec 30, 2026, 9:58:57 PM Pacific (2026-12-31 05:58:57 UTC).
- **Snapshot taken:** Dec 30, 2026, 10:30:16 PM Pacific (2026-12-31 06:30:16 UTC); the latest recorded event in the transcript is timestamped 2026-12-31 06:30:16 UTC.
- **Cutoff:** the transcript is live while the session is open, so usage from the closing assistant message (and anything after this snapshot) is not included.

## Deliverable

- [index.html](index.html) — 190,113 bytes, 3,090 lines. One self-contained page: all custom geometry, procedural canvas textures, bicycle and pelican rigging, shaders, animation, and the glass HUD live in this file. The only runtime downloads are Three.js r170 and OrbitControls via the pinned jsDelivr import map.
- Verification scratch files were removed; the workspace holds only the page and this report.

## Verification summary

- **Full-crank self-test (145 samples over one crank revolution):** no IK clamping; maximum leg reach 0.87001 of full extension; maximum wing reach 0.90382; maximum foot-lock error 0; maximum grip-lock error 0; maximum front-wheel contact error 0.0000023 m; rear-wheel contact error 0; both wheel radii 0.48 m.
- **Runtime checks (desktop 1100×700 and emulated mobile 390×844):** 0 console errors, 0 console warnings, WebGL error code 0. Play/pause advanced the ride at 18.36 km/h; the speed slider reached 1.30× / 23.9 km/h / 74 rpm; the twilight transition settled; the portrait preset tween completed; orbit dragging moved the camera; the `H` HUD shortcut hid and restored the interface.
- **Mobile layout:** document scroll width 390 px (no horizontal overflow); dock right edge 379 px, bottom 832 px; all four camera chips and all three mood buttons fully inside the 390 px viewport.
- **Final page diagnostics:** golden hero, t = 2.4 s, 507 draw calls, 206,892 triangles, 23 textures, 0 runtime errors, `glError` 0.
