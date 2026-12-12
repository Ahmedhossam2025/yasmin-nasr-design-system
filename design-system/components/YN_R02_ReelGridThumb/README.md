# YN_R02_ReelGridThumb

The Reel's 3:4 tile in the profile grid. Template **R02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **grid thumbnail 3:4**.

- Reference image: asset `Templates/ref-R02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE R02 · Reel Feed Thumbnail (3:4) — Yasmin Nasr social system v1.0.0
Purpose: The 3:4 image the Reel shows in the profile grid — same design as R01, re-composed so it sits with the static posts
Canvas: 1080×1440 px. Safe zone x 96–984, y 96–1344.
Ground: linear-gradient(180deg, #CACACA 0%, #C4C2C8 30%, #A7A1B2 50%, Muted Lavender #A696C8 66%, #A696C8 100%).
Layout:
- photo: SUPPLIED cut-out of Yasmin, grayscale, contained in (150,178) 780×1102, top-anchored;
  mask opaque to 48% → transparent at 70% so she melts into the lavender.
- logo: brand/logo-stacked-reversed-offwhite.png 150×119 at (96,96).
- hook at y 978, centred, x 96–984: {{hook}} Lyon Arabic Display Black 124 / 1.14 Off-White, a #79689C bar under each
  line (58–86% of the line height, 24px past the text). Max 2 lines / 24 chars.
Balance: the block from the top of her hair to the bottom of the hook is centred in the safe band (equal top/bottom gaps).
Do not: add a "ريل جديد" or similar tag; put text under Instagram's buttons or caption; use a colour photo; generate or alter Yasmin's face;
use dark plum as a fill.
```

**Sample:** ليه بنخاف / نكون لوحدنا؟
