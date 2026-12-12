# YN_P01C_PhotoGlow

Grayscale photo + soft radial off-white/blush glow behind the text. Template **P01-C** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-P01-C.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE P01-C · Story with a Photo · Grayscale + radial glow — Yasmin Nasr social system v1.0.0
Purpose: one real photo + one short story line from Yasmin's journey.
Use this variant for: busy photos that need a calm area; softer, lighter mood.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Image: the SUPPLIED photo, object-fit cover, focal point at 50% / 20% (subject in the upper half).
Keep x 96–984, y 880–1216 calm for text.
Treatment: Grayscale photo (brightness 1.08, contrast .9) with a light lavender→blush tint at 28%, then a radial glow behind the text: ellipse 120%×62% at (50%, 92%) Off-White 97% → 93% at 38% → Soft Blush 55% at 62% → 0 at 80%. Text Plum.
Layout (RTL, right-aligned on x=984):
- story-block, bottom edge at y 1200:
  series-label (optional): blush dot 14px + {{series_name}} (default "من رحلتي"), Tajawal Medium 30, #6E5F94;
  16px; story {{story}} in Lyon Arabic Display Medium 88 / 1.35, Plum #3D3352. Max 3 lines / 55 chars.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Fixed: treatment recipe, text position, logo. Adaptable: photo, story. Optional: series label.
Do not: generate or alter Yasmin's face; place text over the subject's face or a bright window;
put white text on blush; use text without the scrim/glow/panel of this variant; stack two treatments.
```

**Sample (example only; photo is an AI-generated SAMPLE, not Yasmin):** من رحلتي · التعافي بيبدأ من جوّه… مش من اللي حواليّا.
