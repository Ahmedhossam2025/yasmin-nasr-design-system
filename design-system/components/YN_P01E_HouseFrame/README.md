# YN_P01E_HouseFrame

Yasmin's own layout file over her grayscale photo + barred headline (house style). Template **P01-E** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-P01-E.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE P01-E · House frame — Yasmin Nasr social system v1.0.0
Purpose: the look of Yasmin's existing feed. Her own layout file IS the template; the photo and the headline
are content that change every post.
Canvas: 1080×1440 px. Safe zone for new content: x 96–984, y 96–1344.
Layers (bottom → top):
1. photo — {{photo}}: a SUPPLIED photo of Yasmin, grayscale, full bleed (0,0,1080,1440), object-fit cover,
   anchored to the top. Her face in the upper half (≈ y 160–700). Plain/studio background works best.
2. house-frame — brand/frame-layout-gradient.png placed 1:1 at (0,0). It already contains the grey→lavender
   gradient, the stacked logo with "Codependency Coach" (top-left).
   Do not add another logo. Never edit, move, recolour or redraw anything in this layer.
3. phoenix-wings (optional) — brand/symbol-phoenix-offwhite.png 1020×1596 at (30,860), opacity 26%,
   clipped by the canvas; the two wings frame the headline.
4. headline — top 936, centred: {{headline}} in Lyon Arabic Display BLACK 128 / 1.12, Off-White #F1F2F2.
   Under each line a #79689C bar covering 58–86% of the line height, 24px past the text on each side.
   Max 2 lines / 28 chars, break by meaning.
5. sub-line (optional) — 16px below: {{sub}} Tajawal Regular 40, Plum-Deep #2F2742, centred, max 2 lines.
Fixed: the frame layer, grayscale photo, headline style/position. Adaptable: photo, headline. Optional: wings, sub-line.
Do not: put anything over the logo; use a colour photo; let her face fall below
y 700 (it will sink into the lavender); generate or alter Yasmin's face; add a second logo.
```

**Sample:** التعافي بيبدأ / من جوّه · مش من اللي حواليّا. — photo: Yasmin's cut-out (from the supplied cover) on studio grey.
