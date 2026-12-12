# YN_E02_ConceptExplainer

Define a concept, then list its signs. Template **E02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-E02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE E02 · Concept Explainer — Yasmin Nasr social system v1.0.0
Purpose: define one concept in plain words, then list its signs/key points. Editorial, kind, no jargon.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: split. Top band 1080×584 full-bleed Muted Lavender #A696C8; below it Soft Off-White #F1F2F2.
Layout (px, from top-left), RTL, right-aligned on x=984:
- series-label at (top-right, y 96): blush dot + {{series_name}} (default "يعني إيه؟"), Tajawal Medium 30, Plum-Deep #2F2742; Off-White dot.
- term: {{term}} in Lyon Arabic Display Medium 104 / 1.35, Plum-Deep #2F2742, width 888. Bottom-anchored:
  its box ends 72px above the band edge (box bottom y 512). Max 2 lines / 28 chars; extra lines grow upward.
- definition at y 664: {{definition}} Tajawal Regular 40 / 1.7, Plum. Max 3 lines / 120 chars.
- points-label 48px below: {{points_label}} (default "من علاماتها"), Tajawal Medium 30, #6E5F94.
- points 16px below: 3–4 rows, 8px apart. Each row: Western numeral in Lyon Medium 44, #6E5F94
  (32px column on the right), 24px gap, then {{point_n}} Tajawal Regular 40, Plum, one line, max 40 chars.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Fixed: plum band height, term position, order, logo. Adaptable: term, definition, 3–4 points.
Optional: points + label (definition-only version).
Do not: use clinical/academic wording; exceed 4 points (use a carousel instead); use dark plum as a fill (text ink only); add bullets, icons or divider lines.
```

**Sample:** يعني إيه؟ · الاعتمادية العاطفية · لما إحساسك بقيمتك وأمانك يبقى متعلّق بشخص تاني، لدرجة إنك تنسي نفسك واحتياجاتك. · من علاماتها: 1 بتحسّي بالذنب لما تقولي «لأ» · 2 مزاجك مربوط بمزاجه · 3 بتخافي من الوحدة أكتر من الأذى
