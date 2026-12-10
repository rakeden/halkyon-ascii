# Halkyon — WebGL ASCII Shader

The scroll-driven Halkyon kingfisher Three.js animation rendered through a custom real-time **WebGL ASCII & Textmode Shader** (`EffectComposer` + `ShaderPass`).

## Features

- **Exact Halkyon scroll choreography**: Watch → Dive → Catch → Rise → Calm, including skeletal wing/beak animation, branch, wind shards, water surface, splash crown, bubbles, fish shoal, prey strike, and exit flare.
- **Real-time WebGL ASCII / Textmode Shader**:
  - 3×3 supersampled character cells with unsharp-mask contrast punch & Bayer 2×2 dithering
  - 16-level monospace density ramp (`· : - ~ + i x s S % # 8 @ ▒ ▓`) rendered from a high-DPI JetBrains Mono glyph atlas
  - Silhouette edge detection with directional box/line strokes (`─ │ ╱ ╲`)
  - Subtle tile-fill shading and blueprint hairline grid inspired by *toaster.locust.lol*
  - Procedural ASCII underwater caustics (`≈ ~ ·`) and water-exit starburst (`✦ + ·`)
- **Curated 1–2 Color Shading + Extra Accents**:
  - 5 switchable palettes (`1`–`5`): **Cobalt**, **Halcyon**, **Phosphor**, **Riso Paper**, **Orchid**
  - Color mode toggle (`C`): **`+Accents`** (2-tone base + 2–3 scene-driven accent colors), **`2-Tone`** (strict 2-color shading), and **`Chroma`**
  - Cell resolution toggle (`G`): `7px` / `9px` / `12px`
  - Instant **`ASCII` / `3D Raw`** comparison toggle (`A`)

## Local Preview

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.
