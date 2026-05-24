# Handoff: Blog Post — "A Week in Room 204"

## Overview

A single-page editorial blog post (devlog format) about a small interactive web game called *A Week in Room 204* — a 15-minute game that teaches K-12 teachers how to build, ship, and iterate on AI tools for their classroom. The post walks the reader through the game's five-day arc, embedding screenshots of each scene and ending with a CTA back to the game itself.

This handoff is for the **blog post page**, not the game. The post lives at `/blog/index.html` in the design and is expected to live at a URL like `/blog/a-week-in-room-204` (or similar) in the production codebase.

## About the Design Files

The files in this bundle are **design references created in HTML** — a static prototype showing intended typography, layout, color, and the placement of figures and call-outs. They are not production code to copy verbatim.

The task is to **recreate this blog post in the target codebase's existing environment** (Next.js / Astro / Gatsby / Hugo / WordPress / Ghost / whatever blog platform is in use), using its established patterns for content, typography, and image handling.

If no blog environment exists yet, pick what fits the rest of the stack — Astro and Next.js (with MDX) are both good fits for an editorial blog with custom inline components like the day-row, pull-quote, takeaways box, and CTA card.

The body copy should be moved into the codebase's content format (Markdown / MDX / CMS entry / etc.); the custom block components (hero, day-row, title-card illustration, takeaways box, CTA) should be implemented as reusable components.

## Fidelity

**High-fidelity (hifi).** Final colors, typography, spacing, illustrations, and screenshots. Implement pixel-perfectly. The visual language is intentionally cartoon-meets-editorial — magazine serif body type sitting on a cream paper background, accented with hard-offset shadows, handwritten margin notes, and red-bordered pull-quotes that echo the game's own design system.

## Screens / Views

This is a **single page** with one continuous layout. Sections from top to bottom:

### 1. Topbar
- Position: pinned to the top of the page, max-width 880px, centered, 22px top padding and 40px horizontal
- Layout: flex row, `justify-content: space-between`
- Left: a small red "204" mark (32x32px, rotated -4°, hard 2px ink shadow) + "Room 204 · **Notes**" wordmark
- Right: publication date + read-time, both in uppercase tracked-out sans
- Type: 13px Albert Sans uppercase, letter-spacing 0.04em, color `--ink-3` (`#6f6450`)

### 2. Hero
- Max-width 880px, padding 56px top / 40px horizontal / 24px bottom
- **Kicker:** "DEVLOG · EDUCATION + AI" — 13px sans uppercase, color `--red-deep` (`#c92b3f`), `letter-spacing: 0.16em`, prefixed with a yellow star (`★`)
- **Title:** `clamp(38px, 5.2vw, 56px)` Source Serif 4 (Bold), `line-height: 1.22`, `letter-spacing: -0.02em`. Contains an `<em>` with `color: --red` and `font-weight: 600` for the word "Friday"
- **Dek:** 22px Source Serif 4, `line-height: 1.45`, `color: --ink-2`, `max-width: 680px`
- **Byline:** flex row with 40px circular blue "M" avatar (`--blue` bg, 2px ink border, Lilita One letter) + name + role + filed-under tag. Separated from the dek by a 1px ink-12% top border, 18px top padding

### 3. Article body
- Max-width 720px, padding 32px top / 40px horizontal / 80px bottom
- **Body paragraphs:** 19px Source Serif 4, `line-height: 1.65`, color `--ink`
- **Lead paragraph (`.lead`):** 22px, `line-height: 1.55`, color `--ink-2`. First letter is a drop-cap: Lilita One, 64px, `line-height: 0.85`, floated left, color `--red`, with 6px top / 10px right margin
- **Section headings (`h2`):** 32px Source Serif 4 Bold, `line-height: 1.15`, `letter-spacing: -0.01em`. Each `h2` has a small Lilita One ".num" label above it (14px, color `--red`, uppercase, `letter-spacing: 0.1em`) saying which weekday the section is about: "Monday" / "Monday evening" / "Tuesday" / "Wednesday" / "Thursday" / "Friday"
- **Sub-headings (`h3`):** 22px Source Serif 4 SemiBold (600)
- **Links:** `color: --red-deep`, underline with `text-decoration-thickness: 1.5px` and `text-underline-offset: 3px`

### 4. Day Row (custom component)
- Five-column CSS grid, `gap: 10px`
- Each cell: cream paper card with 2px ink border, 10px border-radius, 3px hard ink shadow, 10px/8px padding, text-align center
- Inside each cell: small Lilita One 3-letter day code ("MON" etc., 12px, tracked 0.1em, color `--ink-3`), then a 15px sans bold day name ("Spark" / "Build" / "Class" / "Iterate" / "Ship"), then a 14px Patrick Hand task description ("notice the gap" etc.)

### 5. Figures (screenshots)
- Eight screenshot figures interspersed through the body, one per major scene
- Margin: `32px -120px` (negative side margins to break out of the 720px column into the 880px hero width). Collapses to `-40px` at ≤1080px viewport, and `0` at ≤760px
- **Frame:** cream paper background, 2.5px ink border, 14px border-radius, 7px hard ink shadow, `overflow: hidden`
- **Image:** full-bleed, `display: block`, `width: 100%`
- **Figcaption:** flex baseline row, 14px Albert Sans, color `--ink-3`, `line-height: 1.45`, 14px top margin
  - Caption starts with a small Lilita One **label pill** in one of four color variants:
    - `red` (`--red` bg, paper text)
    - `blue` (`--blue` bg, paper text)
    - `yellow` (`--yellow` bg, ink text)
    - `green` (`--green` bg, paper text)
    - default (ink bg, paper text)
  - Label: 11px, `letter-spacing: 0.1em`, 3px/9px padding, 4px border-radius
  - Caption text follows the label, separated by a 12px gap

### 6. Title-card illustration (custom hero figure)
This is the FIRST figure in the post — used in place of a screenshot of the game's title screen because it captures the game's vibe more cleanly. Reimplement as a custom component or static SVG.
- Two-column grid (1.1fr / 0.9fr), `gap: 32px`, padding 44px/48px, same paper-card chrome as figure frames
- Left column: handwritten "A small, friendly game about" tagline (22px Patrick Hand, `--ink-3`), then large Lilita One "A Week in Room 204" (`clamp(40px, 6vw, 64px)`, `line-height: 1.1`) where "Room 204" has a yellow underline pseudo-element (skewed -6deg, 13px tall, radius 99px, behind the text), then a 17px serif description paragraph
- Right column: a green chalkboard panel (`#2a3a35` bg, 2.5px ink border, 18px radius, hard 5px shadow, rotated -1deg) with yellow Patrick Hand text reading "How does AI / help my class?" and a dashed yellow underline below. Top-right of the chalkboard: a red sticker pill rotated 8° saying "5 DAYS · 1 TOOL"

### 7. Pull-quote
- 32px / -10px margin (slightly negative side margins for emphasis)
- 22px/28px padding
- 4px solid `--red` left border
- `rgba(238,62,84,0.05)` background tint
- 22px italic serif, `line-height: 1.4`, color `--ink-2`
- Border-radius `0 12px 12px 0` (rounded only on the right side)
- `<cite>`: 13px Albert Sans uppercase, color `--ink-3`, no italic, 10px top margin

### 8. Margin note (inline annotation)
Used once in the Monday section — see `<span class="margin-note">` in the source. Patrick Hand, 20px, yellow background pill rotated -1.5°, 2/12/4 padding, 6px radius. Inline element that sits in line with the body text.

### 9. Takeaways box
- Cream paper card with the same 2.5px ink border / 14px radius / 5px hard ink shadow chrome as figures
- 28px/32px padding, 40px vertical margin
- Has a `::before` pseudo-element badge anchored to top-left (-14px top, 24px left): yellow Lilita One pill reading "WHAT IT GETS RIGHT", 2px ink border, rotated -3°
- Inside: unordered list with 22px left indent, 12px between items, `line-height: 1.45`. List markers (`::marker`) are colored `--red` in Lilita One

### 10. Bottom CTA card
- Centered, 36px padding, 56px top margin
- **Ink background** (`--ink`, `#1a1a1a`), paper text
- 18px border-radius with a 2.5px ink border AND a 6px offset shadow in `--red`
- **Title:** 36px Lilita One, `letter-spacing: 0.01em`
- **Body:** 17px serif, `rgba(255, 250, 238, 0.85)` color
- **Button:** inline-block `--red` pill with paper text and a 2.5px paper border (creates an outlined look against the dark bg), 999px border-radius, 16px Lilita One, 12px/24px padding, `white-space: nowrap`, hover lifts -2px

### 11. Footer
- 720px max-width, 32px top margin, padding 32px/40px/64px, 1px ink-12% top border
- 13px Albert Sans, color `--ink-3`
- Flex row, `justify-content: space-between`, with two text snippets

## Interactions & Behavior

This is a **mostly static editorial page** — no JS required beyond what the host framework provides for routing.

- **Links:** Standard anchor underlines. The CTA button has a `transform: translateY(-2px)` hover with `transition: transform 0.12s ease`
- **No animations** beyond the CTA button hover
- **Responsive:** at ≤720px the hero/article/footer side padding collapses to 24px, the hero title shrinks to 38px, and the body steps down from 19px to 18px. The title-card illustration collapses to a single column at ≤720px

## State Management

None. Static page.

## Design Tokens

Colors (exact hex):
```
--cream:      #faf2dc   (page background)
--cream-deep: #f3e4b5
--paper:      #fffaee   (card surfaces)
--ink:        #1a1a1a   (body text, outlines, shadows)
--ink-2:      #3a3329   (dek, lead body, blockquote)
--ink-3:      #6f6450   (captions, metadata)
--ink-4:      #aea38a   (dividers, dots)

--red:        #ee3e54   (accent, drop-cap, CTA bg, em in title)
--red-deep:   #c92b3f   (kicker, links, CTA outer shadow)
--blue:       #3a8dde   (avatar, blue label pill)
--yellow:     #fbc02d   (margin notes, takeaways badge, underline-y, star bullet)
--green:      #62b146
--green-deep: #4a8a35
```

Typography:
```
--serif:   "Source Serif 4", "Iowan Old Style", Georgia, serif
--display: "Lilita One", "Bangers", system-ui, sans-serif
--hand:    "Patrick Hand", "Caveat", cursive
--sans:    "Albert Sans", "Inter", system-ui, sans-serif
```

Body type-scale:
- Body: 19px / 1.65
- Lead: 22px / 1.55
- h2: 32px / 1.15
- h3: 22px / 1.4
- Hero title: clamp(38px, 5.2vw, 56px) / 1.22
- Dek: 22px / 1.45
- Caption / metadata: 13–14px Albert Sans

Spacing scale (the values actually used):
- Card padding: 28–32px, 36px for CTA, 44/48px for title-card
- Section margin-top: 48px (h2), 32px (h3, figures, takeaways)
- Paragraph margin-bottom: 22px
- Grid gap: 10–32px

Border-radius:
- Small chips/pills: 4px, 10px
- Cards: 14px, 18px (CTA)
- Title-card chalkboard: 18px
- Round pills/buttons: 999px

Shadows (hard offset, no blur — copied from the game's design system):
- Small: `3px 3px 0 var(--ink)`
- Medium: `5px 5px 0 var(--ink)`
- Large: `7px 7px 0 var(--ink)` (figures, title-card)
- CTA: `6px 6px 0 var(--red)` (note: red, not ink, for emphasis)

Borders: always `2.5px solid var(--ink)` on framed cards, `2px solid var(--ink)` on day-row cells

Page background: solid `--cream` with a subtle two-layer halftone dot pattern (radial gradients at 25%/30% in `rgba(238,62,84,0.04)` and at 75%/70% in `rgba(58,141,222,0.04)`, both 30px × 30px tile, offset by 15px between layers)

## Assets

All assets are in `blog/screens/`:

- `02-monday.png` — Monday scene with English/ELA selected
- `03-archetype.png` — Two-archetype picker
- `04-tuesday.png` — Tuesday prompt builder
- `05-wednesday.png` — Wednesday transcripts (classroom row + two transcript cards)
- `06-thursday.png` — Thursday iterate flow (failure cards + live prompt)
- `07-friday-demo.png` — Friday live chat demo
- `08-friday-prompt.png` — Friday final prompt tab (dark code block)
- `09-finale.png` — Finale badge screen with takeaways

All screenshots are 1280px wide PNGs. Heights vary (some are 900px full-viewport, some have been cropped to 675–680px to remove a font-loading-induced layout artifact in the source game's `<h1>`). Use them at their native aspect ratio inside the figure frames.

The **title-card illustration** in the hero is built in HTML+CSS (no PNG); see the `.title-card` block in the source file.

## Files

- `blog/index.html` — the complete blog post (HTML + inline CSS, ~700 lines)
- `blog/screens/*.png` — eight screenshots referenced by `<figure>` elements

The HTML uses inline `<style>` for simplicity. When porting, extract these into the codebase's stylesheet system (CSS modules, Tailwind, styled-components, etc.) and convert the inline `<style>` block to component-scoped styles or design tokens. The cartoon/editorial style is heavily dependent on the **hard offset shadows** and **specific Google Fonts** (Source Serif 4, Lilita One, Patrick Hand, Albert Sans) — don't substitute these casually.

## Notes for Production

1. **Body copy** is currently inline HTML. Move it into the host's content system (Markdown frontmatter + body, MDX, or CMS) and treat the custom components (`.day-row`, `.title-card`, `blockquote`, `.takeaways`, `.cta`, `.margin-note`, figure with labeled caption) as MDX shortcodes or block-level components.

2. **Figures** should respect the breakout grid: at wide viewports they extend beyond the 720px reading column out to 880px. This needs to be handled by the host's prose layout — most don't do this out of the box and will need a custom `figure` wrapper.

3. **Fonts** are loaded from Google Fonts in the `<head>`. The host project likely has a font-loading strategy (preload, self-host, `next/font`, etc.) — wire these into that.

4. The link in the CTA card currently points to `../index.html` (the game). In production this should be the live URL of the game.

5. **Accessibility:** all images have descriptive `alt` text already. Headings are properly nested (`h1` → `h2` → `h3`). The kicker is currently a `<div>` — consider promoting to an aria-labelled element if the host's editorial style requires it.
