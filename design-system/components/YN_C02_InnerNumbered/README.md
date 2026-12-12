# YN_C02_InnerNumbered

Numbered point: huge blush numeral, title, body — repeat per point. Template **C-02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **standard inner (DEFAULT)**.

- Reference image: asset `Templates/ref-C-02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE C · Carousel sequence — Yasmin Nasr social system v1.0.0
Purpose: a coordinated swipe sequence. Build: C01 → C02 × (one per point) → C03 and/or C04 as needed → C05.
Canvas: 1080×1440 px per slide. Safe zone x 96–984, y 96–1344. RTL, right-aligned on x=984 unless stated.

NAVIGATION (identical on every slide):
- arrow: 56px circle at (928,1288) on the PHYSICAL RIGHT, containing a line arrow → (3px round stroke, 28px).
  Light grounds: Muted Lavender circle, Plum-Deep arrow. #79689C grounds: Off-White circle, #79689C arrow, Off-White counter.
- counter: "{{nn}} / {{NN}}" (zero-padded Western digits, REAL slide number and total), Tajawal Medium 26,
  letter-spacing .04em, 16px left of the arrow, same centre line. #6E5F94 on light grounds, Plum-Deep on lavender.
- closing slide: NO arrow; counter shows NN / NN.
- small logo bottom-left 175×56 at (96,1288) on cover and inner slides
  (reversed off-white on #79689C, gradient on light grounds). Closing uses the stacked logo instead.

C01 · COVER — ground #79689C. ALL text Off-White #F1F2F2.
- series-label top-right y 96: blush dot + {{series}} Tajawal Medium 30 Off-White; Soft Blush dot.
- hook at top 360, w 888: {{hook}} Lyon Arabic Display Black 120 / 1.2 Off-White, 2–3 lines / 36 chars;
  underline the KEY phrase (usually the number, e.g. "3 علامات") with a Soft Blush bar under the letters (90–97% of the line).
- hook-sub 40px below: {{hook_sub}} Tajawal Medium 38 / 1.55 Off-White, max 2 lines.

C02 · NUMBERED POINT — ground Off-White #F1F2F2. Repeat once per point; positions never move.
- runner top-right y 96: blush dot + {{series_short}} Tajawal Medium 30 #6E5F94.
- step-number: {{n}} Lyon Black 300, Soft Blush, top-right at (…,150) right edge x 996.
- point-title anchored at top 500: Lyon Medium 88 / 1.35 Plum, max 2 lines / 40 chars.
- point-body 32px below: Tajawal 40 / 1.7 Plum, max 3 lines / 120 chars.

C03 · EXPLANATION + EXAMPLE — ground Off-White.
- runner as C02. label at top 216 ("ليه بيحصل كده؟") Tajawal Medium 30 #6E5F94; 16px; explanation Lyon Regular 56 / 1.5 Plum, max 3 lines.
- example card at (96,600) w 888: Soft Blush, radius 40, padding 56/64; label "مثال" Tajawal Medium 30 Plum;
  20px; {{example}} Lyon Regular 52 / 1.5 Plum, max 3 lines.
- aside (optional) at top 1040: Tajawal 40 #6E5F94, one line.

C04 · PRACTICE — ground gradient #F1F2F2 → #E4DEF0 (top → bottom).
- runner as C02. label at top 216 ("جرّبي دلوقتي"); 16px; title Lyon Medium 88 Plum, 1–2 lines.
- steps from y 560: 2–4 rows, white 70%, radius 28, padding 32/40, 16px apart; 64px Muted Lavender circle with
  Lyon Medium 36 Plum-Deep numeral at the start; 28px; step text Tajawal 40 / 1.5 Plum, max 2 lines each.

C05 · CLOSING — ground gradient Soft Blush 0% → #EFC9C8 45% → Off-White 85%.
- centred stack in y 248–1192: brand/logo-stacked-gradient.png 300×237; 72px; {{closing_line}} Lyon Regular 56
  Plum, max 2 lines; 48px; two pills (80 tall, Tajawal Bold 32): primary Muted Lavender/Plum-Deep {{cta_primary}}
  ("احفظي البوست"), secondary white 75%/Plum {{cta_secondary}} ("شاركيه"); 40px; {{handle}} Tajawal Medium 30 #6E5F94.
- counter NN / NN, no arrow.

Do not: point the swipe arrow left or move it to the left in Arabic; use placeholder counters (0X / 0Y);
put an arrow on the closing slide; change anchors between C02 slides; add decorative lines or symbols between blocks;
use more than one primary CTA on the closing; use dark plum as any fill.
```

**Sample (5 slides):** ما وراء الكلام · 3 علامات إنك بتحبي على حساب نفسك → 1 بتقولي «آه» وإنتي عايزة تقولي «لأ» → ليه بيحصل كده؟ + مثال → جرّبي دلوقتي: وقفة الـ 3 أنفاس → احفظي البوست / شاركيه. Handle: @coachyasminnasr.
