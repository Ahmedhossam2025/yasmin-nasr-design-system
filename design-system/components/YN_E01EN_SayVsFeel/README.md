# YN_E01EN_SayVsFeel

English mirror of E01. Template **E01-EN** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post (English)**.

- Reference image: asset `Templates/ref-E01-EN.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE E01-EN · What We Say / What We Feel (English) — Yasmin Nasr social system v1.0.0
Purpose: English-only version of E01. Same layout mirrored to LTR.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: Soft Off-White #F1F2F2, flat. Direction LTR, everything left-aligned on x=96.
Layout:
- series-label top-left (96,96): 14px Soft Blush dot, 16px gap, {{series_name}} in Tajawal Medium 26,
  UPPERCASE, letter-spacing 0.12em, #6E5F94. Max 20 chars.
- Flow vertically centred between y 248 and 1216:
  1. say-label {{say_label}} (default "What we say"), Tajawal Medium 26 uppercase 0.12em, #6E5F94.
  2. 24px gap, say-text “{{what_they_say}}” in Lyon Arabic Display Medium 96 / 1.1, Plum #3D3352,
     balanced, max 2 lines / 36 chars. Curly quotes.
  3. 96px gap, feel-card: x 96, w 888, Soft Blush #ECBCBA, radius 40 all corners, padding 56/64/64.
     Inside: feel-label {{feel_label}} (default "What we really feel") Tajawal Medium 26 uppercase in Plum;
     24px gap; feel-text {{what_they_feel}} Lyon Arabic Display Regular 50 / 1.3, Plum. Max 4 lines / 100 chars.
     No lines or connectors between sentence and card.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280), bottom-centre. Clear space 32. Never redraw.
Fixed / Adaptable / Optional and Do-nots: as E01.
Content: {{series_name}}, {{what_they_say}}, {{what_they_feel}}
```

**Sample:** Beneath the words · “I’m scared to be alone.” · If I’m alone, I’m not worthy of love. I don’t even know if I can enjoy my own company.
