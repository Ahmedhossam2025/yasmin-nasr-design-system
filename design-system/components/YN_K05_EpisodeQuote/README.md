# YN_K05_EpisodeQuote

A sourced quote from an episode. Template **K05** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-K05.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K05 · Episode Quote — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: one strong line from an episode, sourced, sending viewers to the full episode.
Canvas 1080×1440. Safe zone x 96–984, y 96–1344. Ground: Soft Off-White #F1F2F2.
- show logo: brand/podcast-logo-karma-lavender.png 330×203 centred at y 112.
- quote panel: Blush tint #F6DEDD, radius 56, (96,392) 888×720, content centred both ways, padding 0 80:
  «{{quote}}» Lyon Regular 72 / 1.5 Plum (max 4 lines / 90 chars); 36px; "ياسمين نصر" Tajawal Medium 32 #6E5F94.
- source chip centred at y 1176: #79689C pill 68 tall, play-screen line icon + "من الحلقة {{nn}} · على يوتيوب"
  Tajawal Bold 30 Off-White.
- Yasmin Nasr logo: brand/logo-horizontal-gradient.png 175×56 at (452,1288).
Do not: invent quotes — use her exact words from the episode (light trimming only); drop the episode source.
```
