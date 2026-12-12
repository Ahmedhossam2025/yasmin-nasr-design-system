# YN_P02_Testimonial

A client's words on lavender-shade, all text off-white. Template **P02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-P02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE P02 · Testimonial — Yasmin Nasr social system v1.0.0
Purpose: a client's own words about her change, one concrete result, a discreet identity.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: #79689C, flat, full bleed. ALL text is Off-White #F1F2F2. RTL, right-aligned on x=984.
Layout (px):
- series-label top-right y 96: blush dot + {{series_name}} (default "قصص تعافي"), Tajawal Medium 30, Off-White; Soft Blush dot.
- testimonial at top 360, w 888: {{testimonial}} in Lyon Arabic Display Regular 64 / 1.55, Off-White,
  balanced, max 5 lines / 140 chars. No quote marks.
- result-pill (optional), 48px below: Blush tint #F6DEDD pill, fully rounded, padding 14/32/10;
  "النتيجة:" Tajawal Bold 30 + {{result}} Tajawal Medium 30, Plum-Deep. One line, max 36 chars.
- client row at top 968: circle 112px Soft Blush with {{initials}} in Lyon Medium 44 Plum-Deep (start side);
  28px; {{client_name}} Lyon Medium 44 Off-White; under it {{client_context}} Tajawal Medium 28 Off-White.
Logo: brand/logo-horizontal-reversed-offwhite.png, 200×64 at (440,1280). Clear space 32.
Fixed: #79689C ground with off-white text, order, initials circle, logo. Adaptable: testimonial, result, name/context.
Optional: result pill, context, client photo in the circle (only with written consent).
Do not: invent testimonials or results; show a client's face or full name without consent; add star ratings;
use dark plum as a ground or fill; use the gradient or lavender logo here.
```

**Sample (invented for layout only — replace with a real testimonial):** قصص تعافي · كنت فاكرة إن الحب يعني إني أنسى نفسي. مع ياسمين اتعلّمت إن أول حب لازم يكون لنفسي. · النتيجة: بقيت أقول «لأ» من غير ذنب · سارة م. · خريجة برنامج الـ 3 شهور
