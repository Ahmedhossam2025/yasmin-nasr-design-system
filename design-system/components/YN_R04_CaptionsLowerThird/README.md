# YN_R04_CaptionsLowerThird

Lower third + caption style for talking videos. Template **R04** of the Yasmin Nasr social system v1.0.0 — **1080×1920**, role: **video overlay**.

- Reference image: asset `Templates/ref-R04.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE R04 · Captions + Lower Third — Yasmin Nasr social system v1.0.0
Purpose: a name strip for the first seconds and the caption style for the whole talking video.
Canvas: 1080×1920, transparent. Reels safe zone x 96–930, y 220–1500.
- lower third (0–4 s, 300 ms fade): Off-White pill at (96,1036), padding 14/36/14/18, soft lavender shadow.
  Inside (RTL): brand/symbol-phoenix-gradient.png 64×100, 20px, "ياسمين نصر" Lyon Medium 42 Plum
  over "كوتش تفكير حسّي" Tajawal Medium 26 #6E5F94. Keep it on the LEFT (Instagram's buttons cover the right).
- captions (whole video): centred on x 513, top 1250. Tajawal Bold 54 / 1.75 Off-White on #79689C blocks
  (one per line, radius 14, padding 6/20/2). The word being spoken: Soft Blush chip, Plum-Deep text.
  Max 2 lines, 6–8 words per screen, break by meaning. Western digits.
Do not: caption below y 1500 or right of x 930; use white captions without the #79689C block; show the lower third
for the whole video; use dark plum blocks; use emoji in captions.
```

**Sample:** ياسمين نصر · كوتش تفكير حسّي · الوحدة مش عقاب… [دي مساحة] ترجعي فيها لنفسك. Transparent file: exports/overlays/R04-overlay-transparent.png
