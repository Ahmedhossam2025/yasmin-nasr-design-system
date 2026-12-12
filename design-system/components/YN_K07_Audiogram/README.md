# YN_K07_Audiogram

Audio-only clips (later, audio platforms). Template **K07** of the Yasmin Nasr social system v1.0.0 — **1080×1920**, role: **audiogram 9:16**.

- Reference image: asset `Templates/ref-K07.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K07 · Audiogram (9:16) — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: audio-only clips (for when the podcast reaches audio platforms).
Canvas 1080×1920. Reels safe zone x 96–930, y 220–1500.
Ground: linear-gradient(180deg, #A696C8 0%, #A696C8 55%, #9A8ABF 100%).
- cover art: exports/K01.png at (153,260) 720×720, radius 40, shadow 0 30px 70px rgba(47,39,66,.25).
- episode: {{title}} Lyon Medium 52 Off-White centred at y 1010 + Off-White "الحلقة {{nn}}" pill.
- waveform x 153–873, y 1170–1320: ~40 rounded bars 10px wide driven by the audio; played part Soft Blush, rest Off-White 90%.
- captions at y 1340: Tajawal Bold 44 Off-White on #79689C blocks (R04 style), max 2 lines.
Do not: use a generic stock waveform colour; drop the captions (most people watch muted).
```
