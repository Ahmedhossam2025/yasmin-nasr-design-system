# YN_O01C_InviteIconCards

Invitation: 3 icon cards + blush button. Template **O01-C** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-O01-C.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE O01-C — Yasmin Nasr social system v1.0.0
Purpose: centred invitation; details as three icon cards; a highlighted blush CTA button.
Canvas 1080×1440. Safe zone x 96–984, y 96–1344.
Layers: ground #C9C9C9 → photo → house-frame (brand/frame-layout-gradient.png 1:1, never edited, no extra logo) → content.
- photo: SUPPLIED cut-out of Yasmin, grayscale, contained in (230,64) 620×876, centred; mask opaque to 50% → transparent at 72%.
- kicker centred at y 600: Off-White pill, Tajawal Bold 30 Plum-Deep, {{kicker}}.
- title centred at y 676: {{title}} Lyon Black 108 / 1.14 Off-White, #79689C under-bar per line, max 2 lines / 26 chars.
- details: 3 equal cards in a row at y 984 (x 96–984, 20px gaps), 176 tall, Off-White 92%, radius 28.
  Each: line icon 48px #6E5F94, 14px, value Lyon Medium 38 Plum, max 15 chars. Icons: simple line icons drawn on a 48-grid, 3px round stroke, currentColor — calendar (date), clock (time), video camera (online) or map pin (in person). Never emoji, never filled/3D icons.
- CTA button centred at (200,1208) 680×108: Soft Blush pill with a 6px Off-White 55% halo ring,
  {{cta}} Tajawal Bold 40 Plum-Deep + "←".
Do not: add urgency/countdowns; use white text on the blush button; add a second button;
cover the logo; generate or alter Yasmin's face.
```

**Sample:** ماستر كلاس مجاني · أونلاين · استرجعي قوّتك / وقيمتك · الخميس 4 ديسمبر · 8 مساءً · على زووم · سجّلي دلوقتي ←
