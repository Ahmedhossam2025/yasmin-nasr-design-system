# Yasmin Nasr — Social Template System

## Stage
4 — E01 APPROVED 2026-11-22. Building remaining templates one at a time — approved: E01, E01-EN, S01. Approved S02. Approved S03 (role كوتش تفكير حسّي). Approved S04. Approved E02. Approved E03 (phoenix removed). Approved E04 + plum-deep. Approved P01 A–E. Approved P02. Approved O01 A–D (all kept). Approved O02 (new book mockup). Presented: carousel C01–C05 (one sequence, template id C). Numerals default Western (no objection)

## Assets (brand/)
- logo-horizontal-lavender / -gradient / -reversed-offwhite / -tagline-lavender
- logo-stacked-lavender / -gradient / -reversed-offwhite / -tagline-lavender
- symbol-phoenix-gradient (lavender → blush line phoenix)
- brand-guidelines.md (v1.0 2026), coach-to-well-brand-plan.pdf (May 2025, by movu hub)

## Confirmed rules (from material)
- Colours: Muted Lavender #A696C8 (30%), Soft Blush #ECBCBA (10%), Soft Off-White #F1F2F2 (60%)
- Optional gradient blush→lavender 45°, low contrast, subtle backgrounds only
- Type: Headlines Playfair Display + IBM Plex Sans Arabic SemiBold; Body Inter + IBM Plex Sans Arabic Regular; Captions Inter Light
- AA contrast for text; no white text on blush
- Logo: min 160px screen width; clearspace 0.5× logo height; no stretch/shadow/outline/recolour; busy bg needs solid overlay
- Voice: empathetic, calming, playful, down-to-earth; short sentences, warm verbs, no jargon; avoid urgency, judgement, over-formality
- Keywords: Minimal • Premium • Feminine; phoenix = rebirth, rising with grace

## Stage 1 decisions (user, 2026-11-22)
- FONTS OVERRIDE guidelines: Lyon Arabic Display (headlines + subheads) and Tajawal (body), for BOTH Arabic and English. Both cover Latin + Arabic. Files in fonts/.
- Language: one language per post — Arabic-only OR English-only depending on request. Build Arabic (RTL) first; English = LTR mirror of every template.
- Photos: supplied per request → photo slots are optional/placeholder in templates.
- Sign posts as "Yasmin Nasr" only (no "Coach to Well™").
- Arabic identity statement: keep Arabic for now (not used in templates yet).
- Deep text colour #3D3352 proposed; user did not object → in use, flag again at Stage 3.

## Open questions
- Dialect for sample copy: simple MSA leaning warm/Egyptian? (using light, simple Arabic for samples)

## Approved principles
(none yet)

## Stage 3 foundations (proposed with E01)
- Margins 96 all sides; safe zone 96,96 888x1248; 12 col / 24 gutter / col 52; 8px spacing
- Colours: plum #3D3352 ink, lavender-deep #6E5F94 labels; lavender & blush shapes only
- Type: ar-display Lyon 500 104/1.35 · ar-h1 Lyon 500 88/1.35 · ar-h2 Lyon 400 56/1.5 · ar-body Tajawal 400 40/1.7 · ar-label Tajawal 500 30/1.4 · ar-caption 28
- Logo: horizontal gradient 200x64 at (440,1280) bottom-centre, not mirrored, clear space 32
- Series label: blush dot + ar-label, top-right (RTL start)
- base.css shared; helper /home/claude/addtpl.py builds spec entries from measured + meta json (spec/<ID>.meta.json)

## Approved principles
- (user 2026-11-22) NO decorative connector lines/rules between blocks — removed descent line from E01. Keep compositions clean: space does the separating.
- (user 2026-11-22) E01 approved → foundations approved: plum ink, lavender-deep labels, logo gradient bottom-centre 200x64, 104 display, Egyptian colloquial samples (implicit). Numerals still open → default Western, confirm.
- (user 2026-11-22) GRADIENTS allowed between brand colours (lavender/blush/offwhite/plum) where useful.
- (user 2026-11-22) Full-bleed photo templates (P01, also O01/C01 if photo-led) must show treatment variants:
  a) grayscale photo + brand gradient overlay, b) full-colour photo + gradient, c) different gradient SHAPES
  (linear fade from text side, 45° diagonal, radial glow, corner wash), d) no gradient at all. Suggest which fits when.

- (user) Arabic role title: "كوتش تفكير حسّي" = Somatic Thinking Coach. Use everywhere a role line appears.
- (user 2026-11-22) NO symbol/phoenix as a divider in the middle of a composition (removed from E03). Phoenix only as background watermark (S01) or in the logo.
- (user 2026-11-22) Shared 3 existing posts (brand/reference/): grayscale cut-out portrait, grey→lavender gradient, big off-white phoenix wings, headline with plum highlight bars, stacked logo top-left, "Redefine Your Limits" script mark top-right, logo lockup "Codependency Coach". → built P01-E in this style. Asked: include Redefine Your Limits mark? (no file yet) Role: Codependency Coach vs كوتش تفكير حسّي?
- Assets made: brand/yasmin-portrait-cutout-01.png (cut from ref-cover via rembg), brand/symbol-phoenix-offwhite.png (cropped from reversed stacked logo).
- (user) P01-E first version rejected → reworked to match ref closely (sampled colours, Lyon Black 128, #79689C under-bars, large portrait, off-white stacked logo, wings at canvas width, clean human-seg cut-out).
- (user) CLARIFIED: the attached layout PNG IS the template (frame layer); photo + statement are content. P01-E now = photo → brand/frame-layout-gradient.png (logo 'Codependency Coach' + Redefine Your Limits inside it) → optional wings → barred headline. This answers the Limits-mark question (it's in the frame).
- (user 2026-11-22) REMOVE 'Redefine Your Limits' from all designs → erased from brand/frame-layout-gradient.png (row-copy of gradient), specs/prompts cleaned. O01 A–D all kept (no default picked yet).
- (user 2026-11-22) TOO MUCH DARK: grounds/panels/buttons/overlays only #A696C8 / #ECBCBA / #F1F2F2 + tints. Plum & plum-deep = text ink only. Reworked E02 band→lavender, P02→lavender+offwhite card, C01→lavender, C05/O02 buttons→lavender, O01-B/D buttons→offwhite, O02 book→lavender, P01-A/B scrims→off-white, nav arrows lavender/offwhite.
- (user 2026-11-22) Full background #79689C → all text Off-White #F1F2F2. Applied to C01 cover and P02 (no card). Token lavender-shade.

## EXTENSION (user 2026-11-22): Reels + Podcast kit
- Podcast logo supplied: brand/podcast-logo-karma-lavender.png, brand/podcast-logo-karma-offwhite.png (calligraphic "كَرمة" with grapes + "بودكاست").
- Static/carousel collection (16 templates) presented complete; handle still open.
- Requested: Reel thumbnail (9:16), Reel feed thumbnail (3:4 grid), Podcast feed thumbnail, other podcast kit, Reel hook overlay, podcast details.
- Status: building. R01+R02 presented.
- (user) Podcast is part of Yasmin's brand (use both: كرمة logo leads on podcast items, Yasmin Nasr logo small). YouTube only for now (audio platforms later). Video podcast → YouTube thumbnail + vertical clips; audiogram for audio platforms later. Yasmin alone → K04 guest card dropped. Handle @coachyasminnasr (applied to C05).
- Extension list APPROVED (implicitly): R01 Reel cover 9:16, R02 Reel feed thumb 3:4, R03 hook overlay, R04 captions+lower third, K01 cover art 3000², K02 episode feed thumb, K03 episode details, K05 episode quote, K06 episode reel hook, K07 audiogram (later/optional), K08 YouTube thumb 1280x720, K09 new-episode story.
- Specs per format: spec/system.json (1080x1440), spec/video.json (1080x1920), spec/square.json (3000x3000), spec/youtube.json (1280x720).
- (user) R01/R02: removed "ريل جديد" kicker — no tag on reel covers.
- (user) "check vertical alignment": R01/R02 re-balanced — photo+hook block centred in the safe band (equal gaps), photo & hook on one centre axis (R01 axis x 513 = centre of 96–930).
- R03 hook overlay + R04 captions/lower third built (transparent exports in exports/overlays/). Presented.
- K01 podcast cover art (spec/square.json) + K02 episode feed thumb built. Presented.
- (user) K01+K02 approved. Next K08 YouTube thumb, K03 details.
- K08 YouTube thumb (spec/youtube.json) + K03 episode details built. Presented.
- K05 quote, K06 clip hook (+transparent overlay), K09 new-episode story, K07 audiogram built. All 16 + R01–R04 + K01–K09 (no K04) done → next: Stage 5 package.

## STAGE 5 DONE (2026-11-22)
- All specs v1.0.0 approved; validator 0 errors on system/video/square/youtube.
- Package: dist/yasmin-nasr-social-template-system-v1.0.0.zip (209 files; Lyon not redistributed, Tajawal included).
- Design System created: "Yasmin Nasr — Design System" slug ac6f68ac-a644-4dc3-9b25-2979e1fe7f9d, https://claude.ai/artifact/NHzmAE32TyTF4FRUNvoMBi
  37 template components (YN_*), YN_Frame, YN_SwipeCue, Cover, tokens, fonts, 51 assets (Logos, Podcast, Brand, Templates).
  Carousel roles: C01 cover · C02 standard inner DEFAULT · C03/C04 inner variants · C05 closing · Frame · SwipeCue.
