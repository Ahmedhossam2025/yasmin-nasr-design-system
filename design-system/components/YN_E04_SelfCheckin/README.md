# YN_E04_SelfCheckin

A gentle self-recognition checklist on lavender. Template **E04** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-E04.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE E04 · Self Check-in — Yasmin Nasr social system v1.0.0
Purpose: gentle self-recognition checklist ("do you do this?") with tickable rows and a kind closing note.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: Muted Lavender #A696C8, flat, full bleed.
Text on the lavender ground uses Plum-Deep #2F2742 (5.25:1). Text inside the off-white rows uses Plum #3D3352.
Layout (px), RTL, right-aligned on x=984:
- series-label top-right y 96: Off-White dot + {{series_name}} (default "وقفة مع نفسك"), Tajawal Medium 30, Plum-Deep.
- headline at y 200, w 888: {{headline}} Lyon Arabic Display Medium 88 / 1.35, Plum-Deep. Max 2 lines / 40 chars.
- checklist from y 488: {{items}} — 4 to 6 rows. Each row: 888×104, Off-White #F1F2F2, radius 28,
  16px between rows. Inside: empty checkbox 44×44, radius 12, 3px Muted Lavender border, at the right (start);
  28px gap; item text Tajawal Regular 40 / 1.3, Plum, one line, max 34 chars.
- footnote 40px below the last row: {{footnote}} Tajawal Regular 28, Plum-Deep, max 2 lines.
Logo: brand/logo-horizontal-reversed-offwhite.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Fixed: lavender ground, off-white rows, empty checkboxes, reversed logo.
Adaptable: headline, 4–6 rows (with 6 rows keep the headline to 1 line or drop the footnote). Optional: footnote, series label.
Do not: pre-tick boxes; use white or lavender text; write items as accusations or a diagnosis;
let an item wrap to 2 lines; use the gradient or lavender logo on this ground.
```

**Sample:** وقفة مع نفسك · بتعملي كده من غير ما تاخدي بالك؟ · بتعتذري حتى لما مش غلطانة / بتوافقي عشان تتجنّبي الزعل / بتحسّي إنك مسؤولة عن مشاعر الكل / بتأجّلي احتياجاتك لآخر اليوم / بتقلقي لو حد سكت فجأة · لو علّمتي على 3 أو أكتر… ده مش عيب، ده نداء إنك تهتمي بنفسك.
