# YN_K09_NewEpisodeStory

Launch-day story with space for the link sticker. Template **K09** of the Yasmin Nasr social system v1.0.0 — **1080×1920**, role: **story 9:16**.

- Reference image: asset `Templates/ref-K09.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE K09 · New Episode Story (9:16) — Yasmin Nasr social system v1.0.0 (كرمة بودكاست)
Purpose: launch-day story with space for Instagram's link sticker.
Canvas 1080×1920. Story safe zone: keep text out of the top 250 and bottom 340; centre everything on x 513 so the same file also works as a Reel.
Ground: Muted Lavender + Soft Blush glow (1000px circle at (40,560)).
- "حلقة جديدة" Soft Blush pill (Tajawal Bold 32 Plum-Deep) centred on x 513 at y 270.
- brand/podcast-logo-karma-offwhite.png 420×258 centred at y 356.
- Yasmin cut-out, grayscale, (203,640) 620×876, mask opaque to 50% → transparent at 72%.
- "الحلقة {{nn}}" Off-White pill at y 1120; {{title}} Lyon Black 100 / 1.14 Off-White with #79689C under-bars at y 1196.
- link sticker area (263,1478) 500×96: leave EMPTY — place Instagram's link sticker there when posting.
Do not: write the URL as text; put anything in the sticker area; generate or alter Yasmin's face.
```
