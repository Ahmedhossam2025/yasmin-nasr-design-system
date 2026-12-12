# YN_R03_HookOverlay

Hook blocks for the first 3 s of a Reel (transparent file in the package). Template **R03** of the Yasmin Nasr social system v1.0.0 — **1080×1920**, role: **video overlay**.

- Reference image: asset `Templates/ref-R03.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE R03 · Reel Hook Overlay — Yasmin Nasr social system v1.0.0
Purpose: the hook on top of the video for the first ~3 seconds; must read on ANY footage.
Canvas: 1080×1920, transparent. Reels safe zone x 96–930, y 220–1500.
- hook: centred on x 513, top 300. Each line is its own Off-White #F1F2F2 rounded block (radius 22,
  padding 6/32/0, shadow 0 10px 30px rgba(110,95,148,.25)), text Lyon Arabic Display Black 96 / 1.3 Plum-Deep #2F2742.
  The key line sits on a Soft Blush #ECBCBA block instead. 14px between blocks. Max 2 lines / 24 chars.
- If Yasmin's face is in the top third of the shot, move the stack to the centre band (top ≈ 800); never over her face.
Timing: on screen 0–3 s; pop in (scale 96% → 100%, 200 ms), out with the cut.
Do not: put text over the right-side buttons or the bottom 420 px; use white text directly on footage;
use more than one blush block; use dark plum as a block colour.
```

**Sample:** ليه بنخاف / نكون لوحدنا؟ (2nd line on blush). Transparent file: exports/overlays/R03-overlay-transparent.png
