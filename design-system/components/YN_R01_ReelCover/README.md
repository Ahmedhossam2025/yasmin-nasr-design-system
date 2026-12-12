# YN_R01_ReelCover

Reel cover inside Instagram's UI-safe zone; grid crop works. Template **R01** of the Yasmin Nasr social system v1.0.0 — **1080×1920**, role: **reel cover 9:16**.

- Reference image: asset `Templates/ref-R01.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE R01 · Reel Cover (9:16) — Yasmin Nasr social system v1.0.0
Purpose: The Reel's cover frame: Yasmin + a short hook, designed so the 3:4 grid crop (y 240–1680) still works and nothing sits under Instagram's UI
Canvas: 1080×1920 px. Safe zone x 96–930, y 220–1500 (Instagram UI: top 220, right 150, bottom 420). Keep face + hook inside y 240–1680 for the 3:4 grid crop.
Ground: linear-gradient(180deg, #CACACA 0%, #C4C2C8 30%, #A7A1B2 50%, Muted Lavender #A696C8 66%, #A696C8 100%).
Layout:
- photo: SUPPLIED cut-out of Yasmin, grayscale, contained in (63,304) 900×1272 (centred on x 513, the same axis as the hook), top-anchored;
  mask opaque to 48% → transparent at 70% so she melts into the lavender.
- logo: brand/logo-stacked-reversed-offwhite.png 150×119 at (96,272).
- hook at y 1124, x 96–930, centred in that band: {{hook}} Lyon Arabic Display Black 124 / 1.14 Off-White, a #79689C bar under each
  line (58–86% of the line height, 24px past the text). Max 2 lines / 24 chars.
Balance: the block from the top of her hair to the bottom of the hook is centred in the safe band (equal top/bottom gaps).
Do not: add a "ريل جديد" or similar tag; put text under Instagram's buttons or caption; use a colour photo; generate or alter Yasmin's face;
use dark plum as a fill.
```

**Sample:** ليه بنخاف / نكون لوحدنا؟
