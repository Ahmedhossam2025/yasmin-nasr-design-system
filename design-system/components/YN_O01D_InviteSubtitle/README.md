# YN_O01D_InviteSubtitle

Invitation: title + subtitle + icon chips + button. Template **O01-D** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-O01-D.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE O01-D — Yasmin Nasr social system v1.0.0
Purpose: centred invitation where a subtitle explains what she will gain; details as compact icon chips;
a highlighted off-white CTA button with a blush ring.
Canvas 1080×1440. Safe zone x 96–984, y 96–1344.
Layers: ground #C9C9C9 → photo → house-frame (brand/frame-layout-gradient.png 1:1, never edited, no extra logo) → content.
- photo: SUPPLIED cut-out of Yasmin, grayscale, contained in (250,72) 580×820, centred;
  mask opaque to 48% → transparent at 68%.
- kicker centred at y 544: Off-White pill, Tajawal Bold 30 Plum-Deep, {{kicker}}.
- title centred at y 616: {{title}} Lyon Black 104 / 1.14 Off-White, #79689C under-bar per line, max 2 lines / 26 chars.
- subtitle 24px below: {{subtitle}} Tajawal Medium 36 / 1.55 Plum-Deep #2F2742, centred, max width 800,
  max 2 lines / 90 chars — the promise in one warm sentence.
- chips: one centred row at y 1040, 12px gaps. Each chip: Off-White pill 72 tall, padding 0 24,
  line icon 34px #6E5F94 (calendar / clock / video or map pin), 12px, value Tajawal Medium 30 Plum. 2–3 chips.
  Icons: simple line icons, 3px round stroke. Never emoji.
- CTA button centred at (160,1180) 760×112: Off-White pill with a 6px Soft Blush 75% ring,
  {{cta}} Tajawal Bold 40 Plum-Deep + "←" in #6E5F94.
Do not: let the subtitle run past 2 lines; add urgency/countdowns; add a second button;
cover the logo; generate or alter Yasmin's face.
```

**Sample:** ماستر كلاس مجاني · أونلاين · استرجعي قوّتك / وقيمتك · ساعة مع ياسمين تفهمي فيها ليه بتنسي نفسك في علاقاتك، وإزاي ترجعي لها خطوة بخطوة. · الخميس 4 ديسمبر · 8 مساءً · على زووم · احجزي مكانك مجانًا ←
