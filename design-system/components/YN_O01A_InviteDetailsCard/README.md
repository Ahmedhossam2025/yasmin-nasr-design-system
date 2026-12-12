# YN_O01A_InviteDetailsCard

Masterclass invitation with a 3-column details card. Template **O01** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-O01.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE O01 · Masterclass Invitation — Yasmin Nasr social system v1.0.0
Purpose: invite to a masterclass / live / free calls — Yasmin's face, the title, when & where, one action.
Canvas: 1080×1440 px. Safe zone for new content: x 96–984, y 96–1344.
Layers (bottom → top):
1. ground #C9C9C9.
2. photo: SUPPLIED photo of Yasmin, background removed, grayscale, contained in (200,72) 680×961,
   top-anchored; face between y 160 and 560. Mask: opaque to 50% of the frame → transparent at 70%.
3. house-frame: brand/frame-layout-gradient.png 1:1 at (0,0) (gradient + logo lockup).
   No other logo. Never edit this layer.
4. kicker at y 672, centred: Off-White pill, fully rounded, padding 12/32/8, {{kicker}}
   (e.g. "ماستر كلاس مجاني · أونلاين") Tajawal Bold 30, Plum-Deep #2F2742. Max 30 chars.
5. title at y 752, centred: {{title}} Lyon Arabic Display Black 112 / 1.14, Off-White, a #79689C bar under
   each line (58–86% of line height, 24px past the text). Max 2 lines / 26 chars.
6. details-card at (96,1056) 888×152: Off-White, radius 32, three equal columns, centred:
   label Tajawal Medium 26 #6E5F94 ("اليوم" / "الساعة" / "المكان") over value Lyon Medium 40 Plum
   ({{date}} / {{time}} / {{place}}), each max 16 chars. Use 2 columns if only two facts. Western digits.
7. cta at y 1248, centred: {{cta}} (e.g. "سجّلي من اللينك في البايو") Tajawal Bold 34 Plum-Deep. One action only.
Fixed: frame layer, order kicker → title → details → CTA, fading portrait.
Adaptable: title, details values, kicker, CTA. Optional: 2-column details; price instead of place for paid events.
Do not: add urgency ("آخر فرصة!", countdowns) — the brand never pressures; add a second CTA or a QR code;
put details as loose text instead of the card; cover the logo; generate or alter Yasmin's face.
```

**Sample:** ماستر كلاس مجاني · أونلاين · استرجعي قوّتك / وقيمتك · الخميس 4 ديسمبر · 8 مساءً · على زووم · سجّلي من اللينك في البايو
