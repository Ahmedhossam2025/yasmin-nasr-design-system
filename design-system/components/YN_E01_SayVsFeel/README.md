# YN_E01_SayVsFeel

What we say / what we really feel (Pain Language Grid). Template **E01** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-E01.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE E01 · What We Say / What We Feel — Yasmin Nasr social system v1.0.0
Purpose: reveal the real feeling hidden under a sentence people say out loud
(Pain Language Grid). Warm, non-judgemental, no shame.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344. Keep all text and the logo inside.
Ground: Soft Off-White #F1F2F2, flat. No photos, no texture.
Direction: Arabic → RTL, everything right-aligned on x=984. (English version: mirror to LTR, align on x=96.)

Layout (px, from top-left):
- series-label: top-right at (792,96), height 42. 14px Soft Blush (#ECBCBA) dot on the right,
  16px gap, then {{series_name}} in Tajawal Medium 30/42, Lavender-deep #6E5F94. Max 20 chars.
- Content flow, vertically centred between y 248 and y 1216, in this order:
  1. say-label: {{say_label}} (default "اللي بنقوله"), Tajawal Medium 30/42, #6E5F94, right-aligned.
  2. 16px gap, then say-text: «{{what_they_say}}» in Lyon Arabic Display Medium 104 / line-height 1.35,
     Plum #3D3352, width 888, right-aligned, balanced lines. Max 2 lines / 40 chars.
     Use Arabic guillemets « » set in the same font.
  3. 96px gap, then feel-card: full safe-zone width (x 96, w 888), Soft Blush fill,
     corner radius 40 on all corners. No lines, rules or connectors between the sentence and the card.
     Padding 56 top, 64 sides, 64 bottom. Height adapts to content (≈ 438 for 3 lines).
     Inside: feel-label {{feel_label}} (default "اللي بنحسّه فعلًا"), Tajawal Medium 30/42 in Plum;
     24px gap; feel-text {{what_they_feel}} in Lyon Arabic Display Regular 56 / 1.5, Plum,
     right-aligned, balanced. Max 4 lines / 110 chars.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280), bottom-centre, same position
in Arabic and English. Clear space 32px all round. Use the supplied file; never redraw or recolour.
Language: Arabic-only post. Arabic letter-spacing 0, no word split into styled spans,
no single word alone on the last line. Warm Egyptian colloquial, first person.
Fixed: series label position, order label → statement → blush card, logo, margins, colours.
Adaptable: say-text 1–2 lines; feel-text 2–4 lines (card grows, the whole flow re-centres).
Optional: series label (remove for one-off posts).
Content to fill: {{series_name}}, {{what_they_say}}, {{what_they_feel}}, optional {{say_label}}, {{feel_label}}
Do not: put text in Lavender on off-white (fails contrast); put white text on blush;
add photos, icons or emojis; shrink say-text below 88px; move or recolour the logo;
use a judgemental or "fix you" tone.
```

**Sample (example only):**
- series_name: ما وراء الكلام
- what_they_say: أنا خايفة أكون لوحدي
- what_they_feel: لو فضلت لوحدي، يبقى أنا مش مستاهلة الحب. ومش عارفة أصلًا أستمتع بصحبة نفسي.
