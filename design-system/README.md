# Yasmin Nasr

Posts · carousels · Reels · كرمة podcast. Approved 22 Nov 2026. Instagram: **@coachyasminnasr**

---

## 1. The brand in one paragraph

Yasmin Nasr is a Somatic Thinking Coach (**كوتش تفكير حسّي**). She helps people, mostly Arab women, move from emotional codependency to self-honouring, faith-anchored love. The brand is a phoenix: rebirth with dignity. Posts should feel **minimal, premium and feminine**, like a calm, safe room with a strong spine. The voice is empathetic, calming, playful and down-to-earth: short sentences, warm Egyptian Arabic, never shame, never urgency, never "fixing" anyone. Her podcast **كرمة (Karma)** lives inside her brand.

## 2. Confirmed rules vs. system decisions

**Confirmed (from the brand or the owner)**
- Colours: Muted Lavender `#A696C8`, Soft Blush `#ECBCBA`, Soft Off-White `#F1F2F2` and their tints. `#79689C` and studio grey `#CACACA` come from Yasmin's own posts.
- **No dark backgrounds, panels, buttons or overlays.** Dark plum is used only for letters.
- **On a full `#79689C` background, all text is Off-White `#F1F2F2`.**
- Fonts: **Lyon Arabic Display** for headlines and subheads, **Tajawal** for body text. Both are used for Arabic and English.
- One language per post: Arabic or English, depending on the request. Western numerals (1, 2, 3).
- Logo: never stretch, shadow, outline or recolour it. Minimum 160 px wide. Clear space 0.5× its height.
- Sign posts "Yasmin Nasr" only. Role line: "كوتش تفكير حسّي".
- Photos are supplied with each request. Never generate or alter Yasmin's face.
- Yasmin's layout file (`brand/frame-layout-gradient.png`) is a template layer. "Redefine Your Limits" has been removed everywhere.
- No decorative lines or connectors between blocks, and no symbol used as a divider.
- Podcast: YouTube only for now. Video first, audio platforms later. Yasmin hosts alone.

**System decisions (made in this system and approved)**
- Plum `#3D3352` and Plum-Deep `#2F2742` are **text ink only**. Lavender-deep `#6E5F94` is for labels and secondary text.
- Tints: Lavender 50% `#CBC4DD`, Lavender mist `#E4DEF0`, Blush 50% `#F6DEDD`.
- 96 px margins on a 12-column grid with 8 px spacing steps.
- The horizontal gradient logo sits bottom-centre on most posts, and the stacked logo top-left on photo heroes.
- Carousel navigation sits on the physical right.

## 3. Foundations

### Canvases and safe zones

| Format | Size | Safe zone | Notes |
|---|---|---|---|
| Posts and carousels | 1080×1440 | x 96–984, y 96–1344 | Keep essentials out of the top and bottom 45 px, which are lost in a 4:5 crop |
| Reels, stories and clips | 1080×1920 | x 96–930, y 220–1500 | Instagram covers the top 220, the right 150 and the bottom 420. Cover faces and hooks must sit in y 240–1680 for the grid crop |
| Podcast cover art | 3000×3000 | 240 px from every edge | Must still read at 55 px |
| YouTube thumbnail | 1280×720 | 48 px from every edge | Keep the bottom-right corner empty for the duration stamp. Must read at 168×94 |

### Colour roles

| Token | Hex | Role |
|---|---|---|
| offwhite | `#F1F2F2` | Main background (60%). Text on `#79689C` |
| lavender | `#A696C8` | Brand backgrounds, bands, buttons and shapes. Never text on off-white |
| blush | `#ECBCBA` | Feeling cards, accents, pills. No white text on it |
| lavender-shade | `#79689C` | Full backgrounds (with off-white text) and headline highlight bars |
| lavender-tint · mist · blush-tint | `#CBC4DD` · `#E4DEF0` · `#F6DEDD` | Soft fields, gradient ends, pills |
| studio-grey | `#CACACA` | Top of the portrait-hero gradient |
| plum | `#3D3352` | **Text only**, on light backgrounds |
| plum-deep | `#2F2742` | **Text only**, on lavender and blush backgrounds |
| lavender-deep | `#6E5F94` | Labels, secondary text, icons |

### Typography

Arabic letter-spacing is always 0.

| Style | Font and weight | Size / line height |
|---|---|---|
| ar-display | Lyon Medium | 104 / 1.35 |
| ar-h1 | Lyon Medium | 88 / 1.35 |
| ar-h2 | Lyon Regular | 56 / 1.5 |
| ar-body | Tajawal Regular | 40 / 1.7 |
| ar-label | Tajawal Medium | 30 / 1.4 |
| ar-caption | Tajawal | 28 |
| Hero headlines (photo templates) | Lyon **Black** | 100–128 / 1.12–1.14, with `#79689C` bars covering 58–86% of the line |
| en-display / h1 / h2 / body / label | Lyon 96, Lyon 80, Lyon 50, Tajawal 36, Tajawal 26 | Labels in uppercase, letter-spacing .12em |

The phone-readability floor is 24 px.

### Logos

| Logo | Where it's used |
|---|---|
| `logo-horizontal-gradient.png` | 200×64, bottom-centre (440, 1280) on light backgrounds |
| `logo-horizontal-reversed-offwhite.png` | On lavender and `#79689C` backgrounds |
| `logo-stacked-*` | Covers, photo heroes and closing slides |
| `podcast-logo-karma-offwhite.png` / `-lavender.png` | The كرمة logo, which leads on every podcast item |

### Imagery

- Yasmin's photos only, usually cut out and in grayscale, melting into lavender.
- Photo treatments are P01 versions A–E.
- Generated images are allowed only for anonymous mood scenes, always labelled as samples.

### Carousel navigation

- An arrow in a 56 px circle at (928, 1288), on the physical right, pointing →.
- A counter "02 / 05" 16 px to its left.
- The closing slide has no arrow and shows "NN / NN".

## 4. Language rules

- **Arabic first.** Right-to-left, right-aligned unless the template centres.
- Warm Egyptian colloquial for social copy. Simple Modern Standard Arabic only when the request asks for it.
- Use « » quotation marks, set in Lyon.
- Never split an Arabic word into separately styled pieces.
- Balance line breaks, with no single word alone on the last line.
- **English versions** mirror the layout to left-to-right and use the English styles. Translate the meaning, not word for word.

## 6. How to make a new post

1. **Pick the template** by the job the post does (see the index). Check the last 3–6 posts in the feed and avoid repeating the same template.
2. **Read the template's prompt** (`prompts/<ID>.md`) and its entry in the spec.
3. **Write the copy within the slot limits** (maximum lines and characters). If it's too long, edit the copy, split it into a carousel, or pick another template. Never shrink the type below the floor.
4. **Images:** use Yasmin's supplied photo. Cut it out where the template needs it, apply the template's treatment, and keep her face clear of all text.
5. **Logo:** use the real file, at the size and position given, with clear space around it.
6. **Carousels:** use the real counter (01 / 05), with the arrow on every slide except the last.
7. **Run the checklist** in section 8.

## 7. Creative freedom

- **Fixed:** colours and their roles, fonts and type styles, margins and safe zones, logo rules, navigation, the order of content within each template, no dark fills, no lines between blocks.
- **Adaptable:** copy length within limits, photo crop, number of items (points, rows, chips, slides), which P01 or O01 version to use.
- **Optional:** series labels, subtitles, notes, the blush accent line.
- **Where to be inventive:** the hook wording, which word gets the highlight bar, photo choice and crop, the order of carousel slides, mixing P01 versions across the feed.

## 8. Final checklist

- [ ] Everything important is inside the safe zone for the format (and the Reels UI zones for 9:16).
- [ ] No text under 24 px. On `#79689C`, text is 26 px or larger and Medium weight or heavier.
- [ ] Text contrast: plum on light, plum-deep on lavender and blush, off-white on `#79689C`. No lavender text on off-white, and no white text on blush.
- [ ] No dark plum used as a fill.
- [ ] The right logo file, at the right size and position, with clear space.
- [ ] Arabic letter-spacing is 0, no broken joins, no single word alone on a line, « » quotation marks.
- [ ] Carousel: real counter, arrow on the right, no arrow on the last slide.
- [ ] All sample copy and placeholders replaced. No invented quotes or testimonials.
- [ ] Yasmin's face is untouched, and no text crosses it.

## Social templates

The approved social template system (v1.0.0, 22 Nov 2026). Each template is a component below; its README holds the full slot spec and generation prompt, its card shows the reference.

### Carousel (Carousel Crew roles)

| Component | Role |
|---|---|
| YN_C01_CarouselCover | **cover** |
| YN_C02_InnerNumbered | **standard inner — DEFAULT** (use for every inner slide in template mode) |
| YN_C03_InnerExplanation | inner variant — explanation + example |
| YN_C04_InnerPractice | inner variant — steps / practice |
| YN_C05_ClosingCTA | **closing / CTA card** |
| YN_Frame | **frame** |
| YN_SwipeCue | **swipe cue** |

Carousel size 1080×1440 · 4–8 slides (cover → one C02 per point → C03/C04 as needed → C05) · arrow → on the physical right on every slide but the last, counter "02 / 05" · closing: one primary CTA (save) + one secondary (share), handle @coachyasminnasr.

### All templates

| Component | ID | Size | Use for |
|---|---|---|---|
| YN_E01_SayVsFeel / YN_E01EN_SayVsFeel | E01 | 1080×1440 | What we say vs. what we really feel |
| YN_S01_PhoenixStatement | S01 | 1080×1440 | A belief / philosophy line |
| YN_S02_JournalingPrompt | S02 | 1080×1440 | Reflective question + answer space |
| YN_S03_YasminsWords | S03 | 1080×1440 | Yasmin's quote, signed |
| YN_S04_Affirmation | S04 | 1080×1440 | Affirmation |
| YN_E02_ConceptExplainer | E02 | 1080×1440 | Definition + signs |
| YN_E03_OldStoryNewStory | E03 | 1080×1440 | Belief shift |
| YN_E04_SelfCheckin | E04 | 1080×1440 | Self-recognition checklist |
| YN_P01A…YN_P01E | P01 A–E | 1080×1440 | Story with a photo — 5 treatments (E = Yasmin's layout file, house style) |
| YN_P02_Testimonial | P02 | 1080×1440 | Client testimonial |
| YN_O01A…YN_O01D | O01 A–D | 1080×1440 | Masterclass / session invitation — 4 options |
| YN_O02_GuideProgram | O02 | 1080×1440 | Free guide / 3-month program |
| YN_R01_ReelCover · YN_R02_ReelGridThumb | R01 · R02 | 1080×1920 · 1080×1440 | Reel cover + grid tile |
| YN_R03_HookOverlay · YN_R04_CaptionsLowerThird | R03 · R04 | 1080×1920 | Video overlays (hook, captions, name strip) |
| YN_K01 … YN_K09 | K01–K09 | various | كرمة podcast kit: cover art 3000², episode thumb, details, quote, clip hook, audiogram, YouTube thumb 1280×720, story |

### Hard rules

- Grounds, panels, cards, buttons, overlays: **lavender, blush, off-white and their tints only** (+ lavender-shade and studio-grey from Yasmin's frame). Plum / plum-deep are **text ink only**.
- Full lavender-shade ground → **every text off-white**.
- No decorative lines/connectors between blocks; never a symbol as a divider.
- Logos and the podcast calligraphy are supplied files — never redrawn, recoloured or stretched.
- Never generate or alter Yasmin's face; photos come with each request. No invented quotes or testimonials.
- Arabic first, warm Egyptian colloquial, letter-spacing 0, « » quotes, Western digits.

### Iconography

Simple line icons on a 48 grid, 3px round stroke, lavender-deep (or off-white on lavender-shade): calendar, clock, video camera, map pin, play-screen (YouTube without its logo or red). Never emoji, never filled/3D icons.
