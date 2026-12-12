# YN_S03_YasminsWords

Yasmin's own sentence, signed with photo, name and role. Template **S03** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-S03.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE S03 · Yasmin's Words — Yasmin Nasr social system v1.0.0
Purpose: a personal sentence from Yasmin, signed with her face and name. Warm, intimate, faith-infused.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: vertical gradient Soft Blush #ECBCBA 0% → #EFC9C8 55% → Soft Off-White #F1F2F2 92%.
Layout (px, from top-left):
- series-label top-right: Off-White dot + {{series_name}} (default "من قلبي"), Tajawal Medium 30, Plum.
- quote-mark: Arabic opening guillemet « in Lyon Arabic Display Regular 340px, white at 70%,
  right edge at x≈1000, glyph visible around y 330–445. Decorative.
- quote: right-aligned, x 96–984, top 448. {{quote}} in Lyon Arabic Display Regular 88 / 1.35, Plum #3D3352,
  balanced, max 4 lines / 80 chars. No quote marks around the text (the graphic does that job).
- signature row at y 976, right-aligned: portrait circle 144×144 (start side) + 32px gap + name block:
  "ياسمين نصر" Lyon Medium 44/1.3 Plum; below it {{role}} Tajawal Regular 28 Plum.
  Portrait: supplied photo of Yasmin only, full colour, circular, 3px Off-White ring, face centred.
  No photo → remove the circle, keep name and role.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280) — sits on the off-white end of the gradient.
Fixed: gradient, « graphic, signature row, logo. Adaptable: quote, role. Optional: portrait, series label.
Do not: generate or swap Yasmin's face; put white TEXT on blush (white is only for the « graphic);
use the logo on the pure-blush area; add a card or frame around the quote.
```

**Sample:** من قلبي · لو ربنا خلقني بالتحدي ده، فهو كمان إداني الأدوات اللي أقوم بيها من جديد. · ياسمين نصر · كوتش تفكير حسّي
