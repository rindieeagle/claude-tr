# Therapist Resources — Design System

**Smart Tools for Modern Therapists.** A peer-to-peer brand from Rindie Eagle, MA, LPCC. Educational tools, courses, and AI-assisted clinical resources for licensed and pre-licensed therapists.

This design system is the source of truth for visuals, voice, and components across the Therapist Resources family of products: the main site (`therapistresources.com`), the Write it Right course series (Diagnostic Assessment, Treatment Planning, SOAP Notes, Discharges) and the Golden Thread hub.

> Sister brands sharing the same author and voice: **The Modern Therapist** (TMT) and **QEEGenius**. Voice DNA below applies across all three.

---

## Source materials

| Source | What it gave us |
|---|---|
| `assets/tr-brand-guide-v2.0.pdf` | Color palette, type scale, glassmorphism rules, brand voice, banned words, pre-ship checklist |
| `voice-dna.md` (Rindie Eagle) | Voice fingerprints, banned phrases, exemplars, fabrication rules |
| Write it Right series overview HTML | Live product CSS variables, card system, signature gradient bar, component patterns |
| Logo set (PNG) | Rectangle (primary), Vertical, Circle, Retro Rectangle, Favicon |
| Background plates (PNG) | Soft pastel gradient and teal-lavender gradient backgrounds |

The original PDF is preserved at `assets/tr-brand-guide-v2.0.pdf`.

---

## Index

```
README.md                  ← you are here
SKILL.md                   ← agent skill manifest (download-friendly)
colors_and_type.css        ← CSS custom properties for color, type, spacing, motion
voice-dna.md               ← full voice rules from Rindie (banned phrases, exemplars)
assets/                    ← logos, backgrounds, brand guide PDF
preview/                   ← design-system review cards (one concept per file)
ui_kits/
  web/                     ← TR website + course-page UI kit (index.html + JSX components)
```

---

## CONTENT FUNDAMENTALS

The voice across Therapist Resources is **Rindie's voice**, first person. It is not a marketing voice. It is one therapist talking to another in the hallway, with ten years of clinical work behind it and a clinician building tools alongside the reader.

Read `voice-dna.md` for the full rules. The high-level shape:

**Person and stance.** First person. Peer-to-peer. Mentor, not guru. Direct address using "you" rather than "the clinician." Acknowledges the reader is competent before naming a problem.

**Tone.** Grounded warmth. Encouraging without toxic positivity. Humble hedging ("hopefully," "can," "might") is honest, not weak. Self-deprecation is allowed when it is true (e.g. "recovering perfectionist"), never when invented for character.

**Sentence shape.** Rhythm comes from the thought, not from theatrical fragmentation. Short sentences appear when the point is short. Longer sentences appear when something needs explaining. Do not manufacture three-fragment runs.

**Specifics.** Be specific only when the specific is true. If the brief does not give you a quotation, a frequency, a supervisee question, write the general phrase. General and honest beats specific and invented.

**Casing and punctuation.**
- Sentence case in body copy and most headings. Title Case is fine for product titles ("Write it Right," "Diagnostic Assessment").
- **No em dashes, anywhere in front-end content.** Use periods, parentheses, or colons. The brand guide repeats this twice.
- One exclamation point maximum per piece.
- No emoji in professional content.

**Banned phrases (hard stop).** "In my work with clients...", "Here's the part nobody tells you...", "It's not X, it's Y" (any contrast-flip), "Transformational," "game-changer," "revolutionary," "groundbreaking," "delve," "dive in," "in the realm of," "passionate about," "excited to announce." See `voice-dna.md` for the full list.

**Examples that hit the voice.**

> Most of the therapists I talk to have more ideas than time. A course they keep meaning to build. A handout they rewrite every third session. A group program living in a Google Doc.

> "Client is doing much better and may not need therapy much longer" could be an accurate statement and absolutely appropriate when the client is wrapping up treatment. To an auditor, it sounds like a case that should be closing.

**Required footer disclaimer (every TR-branded artifact):**

> Therapist Resources provides educational content only, not medical advice. This material is not a substitute for professional help. No provider-client relationship is created through use of these materials. Consult a healthcare provider for medical concerns. In emergencies, call 911.

---

## VISUAL FOUNDATIONS

### Color
Two primaries (Deep Teal `#1B4D5C`, Rich Purple `#7B6BA3`), two accents (Light Aqua `#7EC8D9`, Soft Lavender `#B8A9C9`), and a tinted neutral surface family (page `#f5f8f9`, wash `#e8f4f7`, card `#dceef3`). The signature gradient runs teal → purple → aqua and shows up as a 4px top bar on hero cards and as a 4px line at the top of the page chrome.

**Color usage rules** (from the brand guide, enforce these):
- Use **colored card borders** (aqua, lavender, or purple). Never plain transparent or pure white edges.
- Gradient backgrounds at **20–30% opacity** in hero sections.
- At least **one Deep Teal element** per page.
- Alternate section backgrounds: white → gradient → deep teal → white.
- Body contrast 4.5:1 minimum, prefer 7:1.

### Type
**Inter** is the only typeface (Bold / Semibold / Regular / Medium). Fallback to system. The scale per the brand guide:

| Level | Size | Weight | Color |
|---|---|---|---|
| Display | 48–64 | Bold | Deep Teal |
| H1 | 32–40 | Bold | Deep Teal |
| H2 | 24–28 | Bold | Rich Purple |
| H3 | 20–22 | Semibold | Rich Purple |
| Body | 16–18 | Regular | Dark Text |
| Caption | 14 | Regular | Muted Text |

Letter-spacing tightens at display sizes (`-0.02em`). Eyebrows / step labels are uppercase + `0.07em` tracking + muted color. Body line-height stays at 1.6 for readability.

### Backgrounds
Three options:
1. **Page neutral** (`#f5f8f9`) for default reading surfaces.
2. **Soft hero gradient** — teal-aqua to lavender at 20–30% opacity, used behind hero panels. The provided gradient PNGs (`assets/bg-soft-gradient.png`, `assets/bg-teal-lavender.png`) are the canonical plates.
3. **Deep Teal full-bleed** for emphasis sections (testimonials, CTA bands).

Never use grain, photographic textures, or hand-drawn organic shapes. Backgrounds are clean.

### Cards
Rounded corners at **16px**. Tinted card surface `#dceef3` for the feature card variant; white `rgba(255,255,255,0.7)` glass for the workflow / secondary variant. Border `1px solid rgba(27, 77, 92, 0.10)` plus a 4px **left accent border** in one of the accent colors (teal, purple, aqua, lavender) to mark category. Optional 4px signature-gradient strip across the top (`.with-bar`).

### Shadows
Always tinted with deep teal — never neutral grey.
- Soft: `0 8px 32px rgba(27, 77, 92, 0.08)` — default card resting state
- Elevated: `0 12px 48px rgba(27, 77, 92, 0.12)` — hover
- Press: `0 2px 6px rgba(27, 77, 92, 0.10)` — active
- Button: `0 4px 10px rgba(27, 77, 92, 0.20)`

### Glassmorphism
Apple-inspired. Frosted glass surfaces on top of soft gradients.
- Background `rgba(255,255,255,0.70)`
- Backdrop filter `blur(20px)`
- Border `1px solid rgba(255,255,255,0.30)`
- Radius 16px, padding 24px

### Borders and rules
Section dividers are 2px of `--tr-wash` (a tinted teal), not a hairline neutral grey. Hairline rules use `rgba(27, 77, 92, 0.10)`.

### Animation and motion
Soft, decisive, never bouncy.
- Easing: `cubic-bezier(0.25, 1, 0.5, 1)` for UI; `cubic-bezier(0.2, 0.8, 0.2, 1)` for entrance.
- Durations: 150ms (fast), 250ms (base), 400ms (slow).
- Cards lift 4px on hover with shadow upgrade. Buttons translate -2px on hover and translate +1px on press. Callouts shift right 4px on hover.
- Slide entrances cascade at 100ms intervals (children fade up 20px).
- No bounces, no overshoot, no rotation, no parallax.

### Hover and press states
- **Hover:** lift (`translateY(-2px)` or `-4px`), shadow upgrade, color darken on filled buttons (`#153e4a`), background tint deepen on translucent surfaces.
- **Press:** translate +1px or scale 0.98, shadow drop. Filled buttons return to base.
- Underlines on text links use a 2px dashed underline in `--tr-success` for emphasized links; otherwise solid 1px in current color.

### Layout
Clinical, generous, columnar. 24–32px gutter, 48–80px outer padding on desktop. Two-column grids for paired concepts; three-column for course/workflow rows. Hero copy max-width ~860px so headlines stay readable.

### Iconography
The brand uses **inline stroke SVGs**, 2px stroke, round caps, round joins (Lucide style). The site code uses 16–22px icons inside buttons and 22–24px on FABs. There is no emoji in professional content. There is no custom icon font. **We use the Lucide CDN** as the canonical set across the design system, since it matches the existing inline SVG pattern — flag this as a substitution for any custom icons that might exist on production. Hand-drawn SVGs are not used; the only proprietary illustration is the **TR tree-of-leaves logo mark**, which appears in 5 lockups (rectangle, vertical, circle, retro rectangle, favicon).

### Logos
Five lockups, all in `assets/`:
- `logo-rectangle.png` — primary horizontal lockup
- `logo-vertical.png` — stacked, for narrow placements
- `logo-circle.png` — circular avatar / app-icon use
- `logo-retro.png` — outlined rectangle, social-card variant
- `favicon.png` — square, app icon
- `newsletter-banner.png` — email banner crop of the rectangle lockup with soft gradient backdrop

**Clear space:** at least one tree-trunk width on every side. **Minimum size:** rectangle lockup 120px wide; circle 64px; favicon 32px. **Never** recolor the mark — it is multi-color (purple, lavender, aqua, teal) by design.

### Pre-ship checklist (from the brand guide)
- Logo present in header, footer, or cover
- Footer has URL, version number, date, and the required disclaimer
- At least one colored section or gradient background
- Card borders use a brand color (aqua, lavender, or purple)
- Contrast 4.5:1 minimum
- No em dashes, no emoji in professional content, one `!` max
- No banned words, no contrast-flip structures
- Active voice throughout
- Credentials line: "Rindie Eagle, MA, LPCC"

---

## ICONOGRAPHY

The brand does not ship its own icon set. In production HTML for the Write it Right series, icons are inline SVG (2px stroke, Lucide-style) used inside buttons and as small UI affordances. For this design system we standardize on the **Lucide** CDN (matches the existing stroke style and was the most likely source). If TR has a different in-house pack, swap it in — the design tokens, sizing, and stroke weight match.

```html
<!-- Inline 2px stroke, round caps -->
<svg width="20" height="20" viewBox="0 0 24 24" fill="none"
     stroke="currentColor" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round">
  <polyline points="9 18 15 12 9 6"></polyline>
</svg>
```

Sizing: 16px inline-with-text, 20px in buttons, 22–24px FABs and section heads. Color: `currentColor` so the icon picks up the surrounding text color.

**Emoji.** Never in professional content. Sparingly OK in newsletters, never in courses, brand guides, or product UI.

**Unicode glyphs as icons.** The product CSS uses `→` and `✓` as `::before` markers in styled lists. Keep these — they are part of the visual language.

---

## What's in `preview/`

Design-system review cards (one concept per file) covering: brand colors, neutrals, semantic colors, signature gradient, type scale, weights and pairings, spacing scale, radius scale, shadow system, button states, card variants, badges, callouts, form inputs, the navigation bar, and the five logo lockups. Each registered to the Design System tab in its own group (Type, Colors, Spacing, Components, Brand).

## What's in `ui_kits/web/`

A TR-branded site UI kit. Course landing page hero, course-card grid, workflow row, footer, and a checkout/enroll moment. Designed at 1280 wide. Built from the same component vocabulary the live Write it Right HTML uses, so dropping these into a real page is a copy-paste.

---

## Reminder

After publishing, set the file type to **Design System** in the Share menu so the rest of the org can view this in the design-system index.
