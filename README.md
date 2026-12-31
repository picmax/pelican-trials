# The Pelican Trials

**[Watch the synchronized comparison and read the full report](https://picmax.github.io/pelican-trials/)** · [Original prompt](prompt.md) · [Scores](results/scores.csv) · [Full-resolution downloads](https://github.com/picmax/pelican-trials/releases/tag/v1.0)

Eight AI builds had the same assignment. Put a pelican on a bicycle at golden hour, keep both webbed feet on the pedals and make the wheels roll at exactly the speed of the boardwalk. Deliver the ride in a single HTML file.

[![The eight scenes at golden hour, arranged in order of combined score](media/cover.jpg)](https://picmax.github.io/pelican-trials/#watch)

Try watching the **front tire at 0:05**. In the Qwen4 build, the front hub sat 4.35–5.15 cm higher than its wheel radius across 720 sampled crank positions. You can [inspect the marked frame](https://picmax.github.io/pelican-trials/#q4) and [run the scene](https://picmax.github.io/pelican-trials/submissions/Qwen4-35B-A3B%20-%20NVFP4%20-%20Basalt/) to compare the evidence with the ride.

## What does the prompt test?

A bicycle ties every part of the animation together. Change the crank position and the foot must follow, the knee must clear the frame and the rider must stay on the saddle. The pelican adds a second challenge. Its bill, pouch and feathers have to convey weight and character as the camera moves.

[Switch between two views of the same ride and explore the eight capabilities behind the quality scores.](https://picmax.github.io/pelican-trials/#background)

## Results

| Rank | Entry and files | Quality | Rules | Combined | Explore |
|---:|:---|---:|---:|---:|:---|
| 1 | [DeepSeek API](submissions/Deepseek%20API/) | 93.5 | 95 | **93.8** | [Run](https://picmax.github.io/pelican-trials/submissions/Deepseek%20API/) · [Findings](https://picmax.github.io/pelican-trials/#ds) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/01-DeepSeek-API.mp4) |
| 2 | [Codex · Pelican Coast](submissions/Codex/) | 90 | 92.5 | **90.5** | [Run](https://picmax.github.io/pelican-trials/submissions/Codex/) · [Findings](https://picmax.github.io/pelican-trials/#local) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/02-Codex-Pelican-Coast.mp4) |
| 3 | [Nemochonk](submissions/Nemochonk%20-%20MXFP4%20-%20Basalt/) | 72.25 | 82.5 | **74.3** | [Run](https://picmax.github.io/pelican-trials/submissions/Nemochonk%20-%20MXFP4%20-%20Basalt/) · [Findings](https://picmax.github.io/pelican-trials/#nemo) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/03-Nemochonk.mp4) |
| 4 | [Qwen4-35B-A3B](submissions/Qwen4-35B-A3B%20-%20NVFP4%20-%20Basalt/) | 65.25 | 70 | **66.2** | [Run](https://picmax.github.io/pelican-trials/submissions/Qwen4-35B-A3B%20-%20NVFP4%20-%20Basalt/) · [Findings](https://picmax.github.io/pelican-trials/#q4) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/04-Qwen4-35B-A3B.mp4) |
| 5 | [Hy41 Flash](submissions/Hy41%20Flash%20-%20GSQ-RCO%20IQ3_K_S%20-%20Strata/) | 61.75 | 80 | **65.4** | [Run](https://picmax.github.io/pelican-trials/submissions/Hy41%20Flash%20-%20GSQ-RCO%20IQ3_K_S%20-%20Strata/) · [Findings](https://picmax.github.io/pelican-trials/#hy) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/05-Hy41-Flash.mp4) |
| 6 | [Muse Glimmer 3.5-bit](submissions/Muse%20Glimmer%20-%203.5bit%20STQ%20-%20Basalt/) | 56 | 75 | **59.8** | [Run](https://picmax.github.io/pelican-trials/submissions/Muse%20Glimmer%20-%203.5bit%20STQ%20-%20Basalt/) · [Findings](https://picmax.github.io/pelican-trials/#m35) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/06-Muse-Glimmer-3.5bit.mp4) |
| 7 | [Muse Glimmer 3-bit](submissions/Muse%20Glimmer%20-%203bit%20STQ%20-%20Basalt/) | 48.75 | 65 | **52** | [Run](https://picmax.github.io/pelican-trials/submissions/Muse%20Glimmer%20-%203bit%20STQ%20-%20Basalt/) · [Findings](https://picmax.github.io/pelican-trials/#m3) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/07-Muse-Glimmer-3bit.mp4) |
| 8 | [Qwen38 Flash Next](submissions/Qwen38_Flash_Next%20-%20IQ3_S%20-%20Strata/) | 44.25 | 57.5 | **46.9** | [Run](https://picmax.github.io/pelican-trials/submissions/Qwen38_Flash_Next%20-%20IQ3_S%20-%20Strata/) · [Findings](https://picmax.github.io/pelican-trials/#q38) · [MP4](https://github.com/picmax/pelican-trials/releases/download/v1.0/08-Qwen38-Flash-Next.mp4) |

The combined score gives 80% to production quality and 20% to instruction following. The [quality matrix](https://picmax.github.io/pelican-trials/#quality) covers eight weighted aspects, and the [rules matrix](https://picmax.github.io/pelican-trials/#rules) covers ten requirements. Both consider mechanical defects. The scores describe these eight outputs from individual runs. Codex evaluated its own entry alongside the other seven. The two Muse Glimmer entries use different quantizations.

## Explore the evidence

- [Compare equivalent views](https://picmax.github.io/pelican-trials/#compare) across all eight builds, including mobile layouts. Open an image to enlarge it.
- [Review 51 findings](https://picmax.github.io/pelican-trials/#findings) with annotated captures, measurements and source references. Use the marker toggle to inspect the original image.
- [Read the method and limits](https://picmax.github.io/pelican-trials/#method). Session metrics are self-reported and cache accounting varies. Missing counts are recorded as unavailable. Private session IDs and a local directory path have been removed.
- [Download the offline report](https://github.com/picmax/pelican-trials/releases/download/v1.0/Pelican-trials.html) or [all 33 annotated images](https://github.com/picmax/pelican-trials/releases/download/v1.0/Labeled-screenshots.zip), including six file audits.

## Video guide

[4K montage](https://github.com/picmax/pelican-trials/releases/download/v1.0/Pelican-Trials-4K.mp4) · [All eight original 1080p videos](https://github.com/picmax/pelican-trials/releases/download/v1.0/Pelican-Trials-1080p.zip) · [Shareable 1080p montage](media/montage.mp4)

| Time | Camera | Light |
|:--|:--|:--|
| 0–5 s | Hero 3/4 | Golden Hour |
| 5–10 s | Low Wheel | Golden Hour |
| 10–15 s | Portrait | Golden Hour |
| 15–20 s | Top-Down | Golden Hour |
| 20–23 s | Hero 3/4 | Golden Hour |
| 23–26 s | Hero 3/4 | Morning |
| 26–29 s | Hero 3/4 | Twilight |

Each silent film uses 870 frames at 30 fps. For the films, temporary recording copies advanced the scene clock in fixed steps, switched presets at the cuts and captured the canvas without the page controls. Each build kept its own framing and speed. Scores and labels were added after capture. The HTML submissions here retain the original code and controls.

## Files and playback

Each [submission](submissions/) includes its original HTML scene, metrics, full-size screenshots, marked evidence, gallery previews and web-optimized video. The [CSV](results/scores.csv) includes all three rankings and the component ratings. The [findings data](results/findings.json) contains the inspection notes, circle positions in screenshot pixels and source references.

Use a WebGL 2 browser. Seven scenes load pinned Three.js modules from their original CDNs. Codex uses native WebGL 2. To run a downloaded copy, serve the repository root with `python -m http.server 8000 --bind 127.0.0.1` and open [the local report](http://127.0.0.1:8000/). No build step is required.
