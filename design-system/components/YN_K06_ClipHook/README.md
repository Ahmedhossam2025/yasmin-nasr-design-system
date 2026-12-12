# YN_K06_ClipHook

First frame of a vertical episode clip: badge + hook. Template **K06** of the Yasmin Nasr social system v1.0.0 — **1080×1920**, role: **clip overlay 9:16**.

- Reference image: asset `Templates/ref-K06.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K06 · Episode Clip Hook (9:16) — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: first frame / first 3 s of a vertical clip from the episode. Overlay file: exports/overlays/K06-overlay-transparent.png
Canvas 1080×1920. Reels safe zone x 96–930, y 220–1500.
- the clip (Yasmin talking), reframed to 9:16, face in the upper half.
- shade: linear-gradient(180deg, lavender 0 at 45%, rgba(166,150,200,.55) at 70%, .85 at 100%).
- podcast badge top-left at (96,240): #79689C capsule (radius 999, padding 10/14/10/30, soft shadow) holding
  brand/podcast-logo-karma-offwhite.png 180×111 and an Off-White "الحلقة {{nn}}" pill (Tajawal Bold 28 Plum-Deep).
  Never over her face — if the face is top-left, mirror the badge to top-right inside x ≤ 930.
- hook centred on x 513, top 1080: line 1 on a #79689C block, Off-White Lyon Black 92; line 2 (key) on an Off-White
  block, Plum-Deep. Radius 22, padding 6/32/0, 14px apart. Max 2 lines / 26 chars. On screen 0–3 s.
- captions after the hook: R04 style.
Do not: cover her face; put text under Instagram's buttons/caption; use more than 2 hook lines.
```
