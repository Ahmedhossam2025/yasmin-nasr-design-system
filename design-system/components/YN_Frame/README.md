# YN_Frame

The fixed frame every carousel slide sits in: 1080×1440, 96px margins, runner label top-right, small logo bottom-left, swipe cue bottom-right.

- Safe zone x 96–984, y 96–1344; nothing essential in the top/bottom 45px (4:5 crop).
- Runner (inner slides): blush dot 14px + series short name, Tajawal Medium 30, lavender-deep, top-right at y 96.
- Small logo 175×56 at (96,1288): `logo-horizontal-gradient` on light grounds, `logo-horizontal-reversed-offwhite` on lavender / lavender-shade. Closing slide uses the stacked logo instead.
- Inner content anchors to fixed tops (y 216 for label-led slides, y 500 for numbered titles) — never vertical centring — so content lines up on swipe.
- Swipe cue: see YN_SwipeCue.
