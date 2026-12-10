# Halkyon — WebGL Living-ASCII Shader

The scroll-driven Halkyon kingfisher Three.js animation rendered through a custom real-time **WebGL Living-ASCII & Flow-Stroke Shader** (`EffectComposer` + `ShaderPass`).

**Live Demo:** https://rakeden.github.io/halkyon-ascii/

## Features

- **Exact Halkyon scroll choreography**: Watch → Dive → Catch → Rise → Calm, including skeletal wing/beak animation, branch, wind shards, water surface, splash crown, bubbles, fish shoal, prey strike, and exit flare.
- **High-Detail Flow-Oriented ASCII Shader** *(inspired by `yusen-dev/living-ascii`)*:
  - Hand-crafted **5×7 pixel-crisp bitmap font** (` .:-+=o*#@`) plus **32 directional flow strokes** (8 angles × 4 tonal weights) packed into a crisp `DataTexture` atlas
  - Per-cell **2×2 Structure Tensor** orientation & coherence estimation so strokes rotate organically along feathers, wing edges, beak, branch limbs, water ripples, and flying splash arcs
  - 3×3 supersampled cells with unsharp-mask contrast punch, Bayer 4×4 dithering, and subtractive print/etching shading on light paper themes
  - Procedural ASCII underwater caustics (`≈ ~ ·`) and water-exit starburst (`✦ + ·`)
- **Light Paper Default + Curated Palettes**:
  - 5 switchable palettes (`1`–`5`): **Riso Paper** *(Light Default)*, **Botanical** *(Light)*, **Cobalt** *(Dark)*, **Halcyon** *(Dark)*, **Phosphor** *(Dark)*
  - Color mode toggle (`C`): **`+Accents`** (2-tone base + 2–3 scene-driven accent colors), **`2-Tone`** (strict 2-color shading), and **`Chroma`**
  - Detail resolution toggle (`G`): **`Ultra`** (`4×6px`) / **`Fine`** (`5×7px`, default) / **`Bold`** (`8×11px`)
  - Instant **`ASCII` / `3D Raw`** comparison toggle (`A`) and dock hide (`H`)
