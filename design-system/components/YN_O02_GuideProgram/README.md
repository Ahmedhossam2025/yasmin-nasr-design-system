# YN_O02_GuideProgram

Free guide / 3-month program with a live book mockup. Template **O02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-O02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE O02 · Guide / Program — Yasmin Nasr social system v1.0.0
Purpose: promote a free guide (lead magnet) or the 3-month program with a cover mockup, the promise, one CTA.
Canvas 1080×1440. Safe zone x 96–984, y 96–1344.
Ground: Soft Off-White #F1F2F2. Top stage: Soft Blush #ECBCBA panel 1080×800 at (0,0), bottom corners radius 80.
Layout:
- series-label top-right y 96: Off-White dot + {{series_name}} (default "هدية مجانية"), Tajawal Medium 30, Plum.
- guide-cover — a live book mockup built from brand parts (never a stock 3D mockup), in box (300,148) 480×600, rotated -3°:
  • page block: off-white #F7F4F2 card offset 14px left and 12px down from the cover, fine 1px page lines (#E6DFE0)
    showing on its left and bottom edges;
  • cover 452×576, radius 6/18/18/6, gradient 160° #BCB0DA → Muted Lavender #A696C8 → #9384B9,
    shadow 18px 26px 44px rgba(110,95,148,.30); a 26px shaded spine on the right edge; a soft white sheen from the
    top-left (115°, 28% → 0 at 40%); brand/symbol-phoenix-offwhite.png at 22% opacity bleeding off the cover's left;
  • cover text centred: {{cover_tag}} in an Off-White pill (Tajawal Bold 22, Plum-Deep); 56px; {{cover_title}}
    Lyon Medium 62/1.25 Plum-Deep (2–3 lines); 24px; {{cover_sub}} Tajawal Medium 26 Plum-Deep;
    "ياسمين نصر" Lyon Regular 28 Plum-Deep 80% pinned to the bottom.
  Program version: cover_tag "برنامج 3 شهور", cover_title = program name.
- headline centred at y 840: {{headline}} Lyon Medium 80 / 1.35 Plum, max 2 lines / 32 chars.
- subtitle (optional) 16px below: {{subtitle}} Tajawal Medium 36 #6E5F94, one line.
- CTA button centred at (180,1140) 720×104: Muted Lavender pill, {{cta}} Tajawal Bold 38 Plum-Deep + "←" Off-White.
Logo: brand/logo-horizontal-gradient.png 200×64 at (440,1280). Clear space 32.
Do not: use a 3D stock book/phone mockup; add price slashes or urgency; put more than one CTA;
use white text on the blush stage; crowd the cover with more than tag + title + sub + phoenix.
```

**Sample:** هدية مجانية · cover: دليل مجاني / اكسري دايرة الاعتمادية / 5 عوائق خفية مخلياكي محلّك · 5 عوائق خفية مخلياكي محلّك · اعرفيها… وابدئي تتحرري منها النهارده. · حمّلي الدليل مجانًا ←
