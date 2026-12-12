# YN_K02_EpisodeFeedThumb

Each episode's grid post. Template **K02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-K02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K02 · Episode Feed Thumbnail — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: each episode's post in the Instagram grid.
Canvas: 1080×1440 px. Safe zone x 96–984, y 96–1344.
Ground: Muted Lavender #A696C8 + Soft Blush glow (1000px circle at (40,420), blush 85% → 45% → 0 at 68%).
- show logo: brand/podcast-logo-karma-offwhite.png 420×258, centred at y 96.
- photo: SUPPLIED cut-out of Yasmin, grayscale, (220,372) 640×905; mask opaque to 52% → transparent at 74%.
- episode pill centred at y 872: Off-White pill, "الحلقة {{nn}}" Tajawal Bold 30 Plum-Deep (2-digit Western number).
- title at y 944, centred: {{title}} Lyon Arabic Display Black 104 / 1.14 Off-White, #79689C bar under each line.
  Max 2 lines / 26 chars.
- watch chip centred at y 1262: #79689C pill 64 tall, a simple line icon (rounded screen + play triangle) and
  "الحلقة كاملة على يوتيوب" Tajawal Bold 28 Off-White.
Do not: use the YouTube logo or red; add a second CTA; drop the episode number; generate or alter Yasmin's face.
```

**Sample:** الحلقة 03 · الحب مش إنك / تنسي نفسك
