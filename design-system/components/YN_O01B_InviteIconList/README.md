# YN_O01B_InviteIconList

Invitation: side portrait, icon list, full-width button. Template **O01-B** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-O01-B.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE O01-B — Yasmin Nasr social system v1.0.0
Purpose: invitation with Yasmin on one side, the title on the other, details as an icon list, a strong CTA button.
Canvas 1080×1440. Safe zone x 96–984, y 96–1344.
Layers: ground #C9C9C9 → photo → house-frame (brand/frame-layout-gradient.png 1:1, never edited, no extra logo) → content.
- photo: SUPPLIED cut-out of Yasmin, grayscale, contained in (-70,216) 620×877 on the LEFT (end side);
  mask opaque to 55% → transparent at 78%. Face clear of the logo (below y 200).
- title column, right-aligned x 484–984, top 288: kicker pill (Off-White, Tajawal Bold 30, Plum-Deep) {{kicker}};
  32px; {{title}} Lyon Black 96 / 1.16 Off-White, #79689C under-bar per line; 1 short phrase per line, max 3 lines.
- details list from y 872: 2–4 rows, 88 tall, 12 apart. Each: 80px Off-White circle with a line icon 44px in #6E5F94,
  24px gap, value Lyon Medium 44 Plum-Deep #2F2742, optional note Tajawal Medium 28 Plum-Deep.
  Icons: simple line icons drawn on a 48-grid, 3px round stroke, currentColor — calendar (date), clock (time), video camera (online) or map pin (in person). Never emoji, never filled/3D icons.
- CTA button at (96,1208) 888×112: Off-White pill, soft lavender shadow, {{cta}} Tajawal Bold 40 Plum-Deep + "←" in #6E5F94.
Do not: add urgency/countdowns; use a second button; put detail text in white (low contrast on lavender);
cover the logo; generate or alter Yasmin's face.
```

**Sample:** ماستر كلاس مجاني · استرجعي / قوّتك / وقيمتك · الخميس 4 ديسمبر · 8 مساءً بتوقيت القاهرة · أونلاين على زووم · احجزي مكانك مجانًا ←
