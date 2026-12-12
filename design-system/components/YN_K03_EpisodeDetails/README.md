# YN_K03_EpisodeDetails

Episode topics, duration, where to watch. Template **K03** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-K03.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K03 · Episode Details — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: what the episode is about — number, title, description, topics, where / how long / when.
Canvas 1080×1440. Safe zone x 96–984, y 96–1344.
Ground: linear-gradient(180deg, #F1F2F2 0%, #F1F2F2 55%, #E4DEF0 100%).
- header: Muted Lavender 1080×400 at (0,0), bottom corners radius 72.
- show logo: brand/podcast-logo-karma-offwhite.png 370×228 centred at y 100.
- episode pill centred at y 368 (straddling the header edge): Off-White, Tajawal Bold 30 Plum-Deep, soft lavender shadow.
- content, right-aligned, w 888, top 488: {{title}} Lyon Medium 80 Plum (max 2 lines); 20px;
  {{description}} Tajawal 36 / 1.65 #6E5F94 (max 3 lines); 40px; label "في الحلقة دي" Tajawal Medium 30 #6E5F94;
  12px; 3–4 {{topics}} Tajawal Medium 36 / 1.6 Plum, each with a 14px Soft Blush dot, one line each.
- chips row at y 1120, right-aligned, 12px gaps, 72 tall: first a #79689C chip (play-screen line icon + "على يوتيوب",
  Tajawal Bold 30 Off-White), then Off-White chips with line icons (#6E5F94) + Tajawal Medium 30 Plum: {{duration}}, {{date}}.
- Yasmin Nasr logo: brand/logo-horizontal-gradient.png 175×56 at (96,1288).
Do not: use the YouTube logo; list more than 4 topics; use dark plum fills; drop the Yasmin Nasr logo.
```

**Sample:** الحلقة 03 · الحب مش إنك تنسي نفسك · topics ×3 · على يوتيوب · 45 دقيقة · الخميس 4 ديسمبر
