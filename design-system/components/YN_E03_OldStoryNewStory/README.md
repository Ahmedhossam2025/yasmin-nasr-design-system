# YN_E03_OldStoryNewStory

A mindset shift: new story above, old story below. Template **E03** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-E03.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE E03 · The Old Story → The New Story — Yasmin Nasr social system v1.0.0
Purpose: show a mindset shift — limiting belief below, rewritten story above, space and hierarchy carry the change.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: linear-gradient(to top, #E4DEF0 0%, #ECEAF2 40%, Soft Off-White #F1F2F2 70%) — lavender mist
at the bottom, light at the top.
Layout: everything centred on x=540. The stack (new block → 128px empty space → old block) is centred in y 200–1216.
- series-label top-centre y 96: blush dot + {{series_name}} (default "أعيدي كتابة قصتك"), Tajawal Medium 30, #6E5F94.
- new-label "القصة الجديدة" Tajawal Medium 30 #6E5F94; 16px; new-story {{new_story}}
  Lyon Arabic Display Medium 88 / 1.35, Plum, max width 840, max 2 lines / 45 chars.
- 128px of empty space — nothing placed in it.
- old-label "القصة القديمة" Tajawal Medium 30 #6E5F94; 16px; old-story {{old_story}}
  Lyon Arabic Display LIGHT 56 / 1.5, Plum, max width 760, max 2 lines / 50 chars.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Fixed: new on top / old below, 128px empty gap, gradient, logo. Adaptable: both stories. Optional: series label.
Do not: strike through or cross out the old story (no shame); make the old story larger or bolder than the
new; put any symbol, arrow, line or phoenix between them.
```

**Sample:** أعيدي كتابة قصتك · القصة الجديدة: احتياجاتي مهمة، وكلمة «لأ» بتحميني. · القصة القديمة: لو قلت «لأ» هبقى أنانية ومحدش هيحبني.
