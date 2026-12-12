# YN_S01_PhoenixStatement

One belief / philosophy line over the whole phoenix watermark. Template **S01** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-S01.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE S01 · Phoenix Statement — Yasmin Nasr social system v1.0.0
Purpose: one strong belief or philosophy line, held by the rising phoenix. Calm, dignified.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: Soft Off-White #F1F2F2, flat.
Layout (px, from top-left):
- phoenix-watermark: brand/symbol-phoenix-gradient.png, WHOLE symbol (never cropped),
  678×1060 at (201,168), opacity 13%. Behind everything.
- series-label: top-centre at y 96: blush dot 14px + {{series_name}} (default "فلسفتي"),
  Tajawal Medium 30/42, #6E5F94.
- statement: centred both ways in the area y 248–1216, max width 792.
  {{statement}} in Lyon Arabic Display Medium 104 / 1.35, Plum #3D3352, centred.
  2–3 lines, max 45 chars; break lines by meaning (e.g. after the comma).
- support-line (optional): 48px below, {{support}} in Tajawal Regular 40 / 1.7, #6E5F94,
  centred, max width 760, max 2 lines / 60 chars.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Language: Arabic-only (English: same centred layout, Lyon 96 / Tajawal 36, series label uppercase).
Fixed: whole centred phoenix at 13%, centred layout, logo. Adaptable: statement length. Optional: support line, series label.
Do not: crop or rotate the phoenix; raise its opacity above 15% (it must stay behind the text);
add a second colour field or card; put more than ~45 characters in the statement; use lines or rules.
```

**Sample:** فلسفتي · الخزي وسيلة دفاع، مش حكم إلهي. · والذنب ممكن يتحوّل لنمو، لما نبصّ له برحمة.
