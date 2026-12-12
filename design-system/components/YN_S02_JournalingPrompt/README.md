# YN_S02_JournalingPrompt

A reflective question with an empty answer field. Template **S02** of the Yasmin Nasr social system v1.0.0 — **1080×1440**, role: **static post**.

- Reference image: asset `Templates/ref-S02.jpg` (shown above).
- Source HTML, annotated guide and the full JSON spec live in the downloadable package (`templates/`, `guides/`, `spec/`).
- Brand rules that always apply: README → *Social templates* (colours as grounds only lavender/blush/off-white + tints; plum is text ink only; off-white text on lavender-shade; Lyon + Tajawal; Arabic letter-spacing 0; logo files never redrawn).

## Generation prompt / slot spec

```
TEMPLATE S02 · Journaling Prompt — Yasmin Nasr social system v1.0.0
Purpose: one reflective question + a visible, quiet space for her answer. Gentle invitation, never a test.
Canvas: 1080×1440 px. Safe zone: x 96–984, y 96–1344.
Ground: vertical gradient Soft Off-White #F1F2F2 (0–35%) → lavender mist #E4DEF0 (100%).
Layout (px, from top-left):
- series-label top-right (RTL start): blush dot + {{series_name}} (default "اسألي نفسك"), Tajawal Medium 30, #6E5F94.
- qmark: an Arabic question mark "؟" set in Lyon Arabic Display Light 520px, Soft Blush #ECBCBA at 90%,
  top-left at (80,136). Decorative graphic only.
- question: right-aligned box x 240–984 (w 744), top 376. {{question}} in Lyon Arabic Display Medium 88 / 1.35,
  Plum #3D3352, balanced, max 3 lines / 60 chars, ends with "؟".
- answer-space: rounded field 888×384 at (96,800), white at 55% opacity, radius 40, padding 48/64.
  Top-right: label {{space_label}} (default "مساحتك") Tajawal Medium 30 #6E5F94.
  Bottom-right: {{hint}} Tajawal Regular 28 #6E5F94, max 2 lines. The middle stays EMPTY — no ruled lines.
Logo: brand/logo-horizontal-gradient.png, 200×64 at (440,1280). Clear space 32. Never redraw.
Fixed: gradient ground, blush ؟, empty field, logo. Adaptable: question, hint. Optional: hint.
Do not: add writing lines or rules in the field; fill the field with text; colour the ؟ in plum
(it would compete with the question); ask judgemental questions ("ليه دايمًا…").
```

**Sample:** اسألي نفسك · إمتى آخر مرة قلتي «لأ» من غير ما تحسّي بالذنب؟ · اكتبي إجابتك في دفترك، أو شاركيها معايا في التعليقات.
