# YN_S04_Affirmation

A first-person affirmation in a halo on the 45° brand gradient. Template **S04** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-S04.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE S04 · Affirmation — Yasmin Nasr social system v1.0.0
Purpose: a short first-person affirmation to repeat aloud, held in a halo of light. Calm ritual.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: linear-gradient(45deg, Soft Blush #ECBCBA 0%, #D9B6CC 45%, Muted Lavender #A696C8 100%) —
blush bottom-left, lavender top-right. Full bleed.
Halo: a 900px circle centred at (540,720) filled with radial-gradient Off-White #F1F2F2 at 92% (centre)
→ 75% at 45% → transparent at 70%. Soft edge, no outline.
Layout:
- series-label top-centre y 96: Off-White dot + {{series_name}} (default "كرّري معايا"), Tajawal Medium 30, Plum.
- affirmation: centred both ways in y 248–1216, max width 720. {{affirmation}} in Lyon Arabic Display Medium
  104 / 1.35, Plum #3D3352. Max 3 lines / 36 chars, break by meaning. Must sit inside the halo's bright core.
- breath-cue (optional): 40px below, {{cue}} Tajawal Regular 28, Plum, one line.
Logo: brand/logo-horizontal-reversed-offwhite.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Fixed: gradient direction and stops, halo, centred type, reversed logo.
Adaptable: affirmation length. Optional: breath cue, series label.
Do not: set text in white; move text outside the halo; use the lavender logo here (it disappears);
write affirmations in the negative ("مش هخاف") — keep them positive and present tense.
```

**Sample:** كرّري معايا · أنا أستاهل حب هادي وآمن. · خدي نفس عميق… وقوليها بصوت عالي.
