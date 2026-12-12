# YN_K08_YouTubeThumb

Full-episode YouTube thumbnail; reads at 168×94. Template **K08** of the Yasmin Nasr social system v1.0.0 — **1280×720**, role: **YouTube 16:9**.

- Reference image: asset `Templates/ref-K08.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K08 · YouTube Thumbnail — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: full-episode thumbnail. Must read at 168×94. Export 1280×720 JPG < 2 MB.
Canvas: 1280×720. Safe zone x 48–1232, y 48–672. Keep x 1080–1280 × y 640–720 EMPTY (duration stamp).
Ground: Muted Lavender #A696C8 + Soft Blush glow (900px circle at (-160,40), blush 90% → 45% → 0 at 70%).
- photo: Yasmin (cut-out from the episode frame or a supplied photo), grayscale, contrast 1.05,
  (40,70) 520×735 on the LEFT, bleeding off the bottom. Face large, eyes ≈ y 230.
- text column, right-aligned, x 564–1224, vertically centred:
  brand/podcast-logo-karma-offwhite.png 250×154; 24px; Off-White pill "الحلقة {{nn}}" Tajawal Bold 28 Plum-Deep;
  14px; {{title}} Lyon Arabic Display Black 100 / 1.12 Off-White, #79689C bar under each line. Max 2 lines, ≤ 3 words per line.
Do not: use YouTube red, arrows, emoji or shocked-face clichés; add more than the title; put anything in the
bottom-right corner; generate or alter Yasmin's face.
```

**Sample:** الحلقة 03 · الحب مش إنك / تنسي نفسك
