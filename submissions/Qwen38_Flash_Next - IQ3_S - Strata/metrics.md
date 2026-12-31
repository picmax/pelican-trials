# Session metrics — Pelican Cruise (`index.html`)

Source: this session's own DSH log file
`~/.dsh/sessions/…/session.v4.jsonl.zstd`
(zstd frame, 1,044,191 B compressed → 4,413,330 B of JSONL, 576 records).
Numbers below are the sum of every `assistant/message → data.usage` record plus the two
`compaction/summary → data.usage` records, read at **2026-12-30 22:39:21 (America/Los_Angeles)**.

## Tokens

| Bucket | Total | Input (fresh) | Input (cache read) | Output |
|---|---|---|---|---|
| Agent steps (80 LLM steps) | 8,841,169 | 281,855 | 8,336,901 | 222,413 |
| Context compactions (2) | 210,160 | 154,017 | 45,926 | 10,217 |
| **Whole session** | **9,051,329** | **435,872** | **8,382,827** | **232,630** |

- **Total tokens: 9,051,329** (≈ 9.05 M, of which 92.6 % is prompt-cache reads).
- **Input tokens: 435,872** uncached + 8,382,827 served from the prompt cache = 8,818,699 in.
- **Output tokens: 232,630** (≈ 48 % of it landed in the seven large geometry chunks).
- Largest single step: 166,201 total tokens (41,017 output — the bicycle chunk).

## Elapsed time

| Mark | Local (UTC−8) | UTC |
|---|---|---|
| Session created | 2026-12-30 21:51:16.541 | 2026-12-31T05:51:16.541Z |
| Last flushed record | 2026-12-30 22:36:39.705 | 2026-12-31T06:36:39.705Z |
| Log read for this file | 2026-12-30 22:39:21.516 | 2026-12-31T06:39:21.516Z |

- **Total elapsed: 2,884,975 ms ≈ 48 min 05 s (0.80 h)** from session start to the read.
- Interval covered by flushed usage records: 2,723,164 ms ≈ 45 min 23 s; the steps after
  22:36:39 were still buffered when this file was written, so the token figures are a
  small (a few percent) undercount of the finished run.

## Work profile (recorded)

- LLM steps: 80 (`step/end` events: 79, one step still open) · user turns: 14 · compactions: 2
- Tool calls: 81 → `edit` 41, `pwsh` 13, `read` 12, `grep` 8, `write` 3, `apply_patch` 2,
  `todo_write` 1, `load_workspace_dependencies` 1
- Model: `qwen4-35b-a3b-gsq-rco-iq3_s` (provider `qwen`) · agent preset `standard` · no subagents used

## Deliverable

- `index.html` — 155,582 bytes, 3,526 lines, single file, no build step;
  ~146,700 characters of ES-module JavaScript inside one `<script type="module">`
  (Three.js `0.169.0` pulled from unpkg through an import map).
- Validation performed without a browser (the page loads Three.js from a CDN):
  `node --check` on the extracted module (exit 0), a namespace/property audit of
  `MAT` / `TX` / `U` / `sim` / `W.*` handles (0 unresolved), a GLSL uniform
  cross-check (14 declared, 14 supplied), and 36 numeric `smoothstep` edge pairs
  scanned for reversed (undefined-in-GLSL) bounds — 2 found and fixed.
