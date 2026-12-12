# YN_K01_PodcastCoverArt

كرمة show artwork; reads at 55px. Template **K01** of the Yasmin Nasr social system v1.0.0 — **3000×3000**, role: **show cover 3000²**.

- Reference image: asset `Templates/ref-K01.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K01 · Podcast Cover Art — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: the show artwork. Must read at 55px in apps. Export 3000×3000 (JPG/PNG, RGB).
Canvas: 3000×3000 px. Safe zone 240 px from every edge (apps may round corners).
Ground: Muted Lavender #A696C8, plus a Soft Blush glow: 2400px circle at (300,1250),
radial-gradient(blush 85% → 45% at 40% → transparent at 68%).
- show logo: brand/podcast-logo-karma-offwhite.png at (390,300), 2220×1366. The hero. Never redraw/recolour.
- host photo: SUPPLIED cut-out of Yasmin, grayscale, (820,1560) 1360×1922, bleeding off the bottom edge.
- host pill: centred at y 2570: Off-White pill, padding 30/90/18, "مع ياسمين نصر" Tajawal Bold 96 Plum-Deep.
Do not: add episode numbers or titles (this is the SHOW cover); add more text; use the lavender logo on lavender;
put the logo smaller than 70% of the width; generate or alter Yasmin's face.
```
