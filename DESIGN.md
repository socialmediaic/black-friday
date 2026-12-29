---
name: "Instituto Continental — Black Friday 2026"
description: "Dark obsidian spatial showcase with hairline capsules, Bricolage Grotesque & Onest typography, and surgical 95/5 crimson emphasis."
colors:
  accent: "#e4000b"
  accent-hover: "#c40009"
  ground: "#050507"
  surface: "#0b0b0f"
  elevated: "#121218"
  elevated-glass: "rgba(18, 18, 24, 0.86)"
  border: "#1e1e28"
  border-pill-active: "#2e2e3d"
  border-active: "#343444"
  border-hover: "#363646"
  scrollbar-thumb: "#2a2a36"
  ink: "#f5f5f7"
  cta-ink: "#ffffff"
  muted: "#b8b8c4"
typography:
  display:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "clamp(2.375rem, 4.2vw, 3.375rem)"
    fontWeight: 700
    lineHeight: 1.15
    letterSpacing: "-0.03em"
  headline:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "clamp(1.75rem, 2.8vw, 2.5rem)"
    fontWeight: 700
    lineHeight: 1.18
    letterSpacing: "-0.025em"
  title:
    fontFamily: "Bricolage Grotesque, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "clamp(1.375rem, 1.8vw, 1.5rem)"
    fontWeight: 700
    lineHeight: 1.25
    letterSpacing: "-0.02em"
  body:
    fontFamily: "Onest, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  lead:
    fontFamily: "Onest, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "1.0625rem"
    fontWeight: 400
    lineHeight: 1.55
  label:
    fontFamily: "Onest, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.9375rem"
    fontWeight: 600
    lineHeight: 1.3
  caption:
    fontFamily: "Onest, system-ui, -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.5
rounded:
  compact: "20px"
  panel-mobile: "24px"
  card: "26px"
  panel: "32px"
  pill: "999px"
spacing:
  2xs: "6px"
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
  xl: "40px"
  2xl: "72px"
  3xl: "128px"
components:
  cta-hero:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.cta-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "16px 34px"
  cta-hero-hover:
    backgroundColor: "{colors.accent-hover}"
  cta-nav:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.cta-ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "10px 20px"
  cta-nav-hover:
    backgroundColor: "{colors.accent-hover}"
  header-floating:
    backgroundColor: "{colors.elevated-glass}"
    textColor: "{colors.ink}"
    rounded: "{rounded.pill}"
    padding: "12px 16px 12px 24px"
  filter-bar:
    backgroundColor: "{colors.elevated}"
    rounded: "{rounded.pill}"
    padding: "6px"
  filter-pill:
    textColor: "{colors.muted}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "10px 18px"
  filter-pill-active:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
  modality-card:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "28px 24px 0"
  modality-card-active:
    backgroundColor: "{colors.elevated}"
  card-action-link:
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    padding: "6px 0 16px"
  closing-panel:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink}"
    rounded: "{rounded.panel}"
    padding: "72px 40px"
---

# Design System: Instituto Continental — Black Friday 2026

## Overview

**Creative North Star: "Escenario Keynote Espacial"**

This visual system frames a high-contrast dark presentation stage built on stepped obsidian surfaces, crisp 1px structural hairline borders, and wide spatial breathing room. Inspired by 2026 hardware keynote showcases, the layout isolates typography and graphic focal elements against near-black void tones so every surface step and contour stays optically quiet and deliberate.

A strict 95/5 chromatic discipline governs the entire experience: deep obsidian neutrals hold roughly 95% of visual area while surgical crimson accenting appears only on conversion actions, keyboard focus indicators, and 7px active-state dots. Self-hosted display and body typefaces (`Bricolage Grotesque` and `Onest`) pair sculptural heading authority with clean tabular-numeral legibility, encapsulated inside `#ic-bf26-root` for zero-collision embedding.

Confirmed visual rejections include heavy drop shadows on resting content containers, decorative multi-hue gradients on cards or buttons, eyebrow kickers above headings, sharp square corners (`0px`–`12px`), and system-default display fonts or Unicode icon glyphs.

**Key Characteristics:**
- Stepped obsidian tonal architecture (`#050507` ground, `#0b0b0f` surface, `#121218` elevated) bounded by 1px hairline borders (`#1e1e28`).
- Single-accent 95/5 chromatic restraint isolating `#e4000b` strictly to conversion CTAs, focus rings, carets, and 7px active dots.
- Capsule-first geometry pairing `999px` pill controls and floating header navigation with `26px`–`32px` rounded structural containers.
- Self-hosted `Bricolage Grotesque` bold display headings paired with `Onest` body prose and global `tabular-nums` alignment.
- Optical rack-focus motion (`cubic-bezier(0.22, 1, 0.36, 1)`) with `prefers-reduced-motion` parity and themed browser surfaces.

## Colors

A strictly monochromatic dark obsidian palette anchored by a single high-chroma crimson conversion accent.

### Primary
- **Signal Crimson** (`accent`, `#e4000b`): Reserved exclusively for primary CTA buttons (`cta-hero`, `cta-nav`), keyboard `:focus-visible` outlines (`2px solid`, `4px` offset), text caret color, text selection highlight, and 7px circular active-state dots (`50%` radius) on selected filter pills and active cards.
- **Deep Crimson Hover** (`accent-hover`, `#c40009`): Hover state fill for CTA pill buttons, deepening luminosity while lifting contrast with `#ffffff` to `6.27:1`.

### Neutral
- **Obsidian Ground** (`ground`, `#050507`): Page canvas, body background, section bands, and scrollbar track.
- **Carbon Surface** (`surface`, `#0b0b0f`): Resting container surface for modality cards, active filter pill inset, and closing panel fallback fill.
- **Elevated Capsule** (`elevated`, `#121218`): Recessed filter-bar housing and focused (`data-state="active"`) card surface.
- **Frosted Obsidian Glass** (`elevated-glass`, `rgba(18, 18, 24, 0.86)`): Translucent surface for the fixed floating header combined with `backdrop-filter: blur(20px)`.
- **Slate Hairline Border** (`border`, `#1e1e28`): Structural 1px perimeter border on the floating header, filter bar, cards, closing panel, card media seams, and section/footer dividers. Interactive hover/active borders step subtly across cool slate (`#2e2e3d` active filter pill, `#343444` active card, `#363646` hovered card), and the scrollbar thumb uses `#2a2a36`.
- **Snow Ink** (`ink`, `#f5f5f7`): Primary text color across headings (`18.70:1` on ground, `18.04:1` on surface, `17.14:1` on elevated), active filter labels, card links, and closing body copy.
- **Pure CTA White** (`cta-ink`, `#ffffff`): Dedicated label color inside `#e4000b` CTA buttons (`4.88:1` contrast) and `#c40009` hover states (`6.27:1`).
- **Cool Mist Gray** (`muted`, `#b8b8c4`): Secondary lead copy, section subtitles, card descriptions, default filter buttons, legal disclaimers, and footer metadata (`10.37:1` on ground, `10.00:1` on surface, `9.50:1` on elevated).

### Named Rules
**The 95/5 Surgical Accent Rule.** Obsidian neutrals govern at least 95% of every viewport; `accent` (`#e4000b`) is reserved strictly for primary conversion buttons, keyboard `:focus-visible` rings, text carets, selection backgrounds, and 7px circular active indicators—never for card fills, borders, or decorative blocks.
**The Pure White CTA Contrast Rule.** Interactive labels set on `accent` (`#e4000b`) must use `cta-ink` (`#ffffff`, `4.88:1` WCAG AA contrast) rather than off-white `ink` (`#f5f5f7`, `4.48:1`).

## Typography

**Display Font:** Bricolage Grotesque (self-hosted WOFF2 in `latin` and `latin-ext` subsets; fallback: `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`)
**Body Font:** Onest (self-hosted WOFF2 in `latin` and `latin-ext` subsets; fallback: `system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`)

**Character:** Sculptural high-contrast ink traps and wide apertures in `Bricolage Grotesque` establish an authoritative keynote headline voice, while `Onest` provides crisp geometric clarity, tight UI button balance, and uniform `tabular-nums` alignment across promotional figures and legal dates.

### Hierarchy
- **Display** (`display`, 700, `clamp(2.375rem, 4.2vw, 3.375rem)` / `38px`–`54px`, line-height `1.15`, letter-spacing `-0.03em`): Primary hero `h1` only, constrained to `max-width: 26ch` with `text-wrap: balance`.
- **Headline** (`headline`, 700, `clamp(1.75rem, 2.8vw, 2.5rem)` / `28px`–`40px`, line-height `1.18`, letter-spacing `-0.025em`): Section `h2` headings with `text-wrap: balance`; closing panel caps measure at `max-width: 24ch`.
- **Title** (`title`, 700, `clamp(1.375rem, 1.8vw, 1.5rem)` / `22px`–`24px`, line-height `1.25`, letter-spacing `-0.02em`): Card `h3` headings rendered inline-flex with `10px` gap to host the optional 7px active-state indicator dot.
- **Body** (`body`, 400, `1rem` / `16px` base; `1.0625rem` / `17px` hero lead at `48ch`; `0.9375rem` / `15px` card copy; line-height `1.55`): Supporting paragraphs and section leads (`48ch`–`56ch` max measure, `text-wrap: pretty`, global `font-variant-numeric: tabular-nums`).
- **Label** (`label`, 500–600, `0.9375rem` / `15px` default controls; `1.0625rem` / `17px` hero CTA; `0.875rem` / `14px` mobile nav CTA & mobile filter pills; line-height `1.25`–`1.4`): Action links, filter pills (500 default, 600 active), and pill CTA buttons (600).
- **Caption** (`caption`, 400, `0.875rem` / `14px`, line-height `1.5`): Inline legal disclaimers and footer metadata.

### Named Rules
**The Heading Voice Isolation Rule.** `Bricolage Grotesque` at bold weight (`700`) is locked exclusively to `h1`–`h3` headings with `-0.02em` to `-0.03em` negative tracking and `text-wrap: balance`; all prose, controls, and metadata use `Onest`.
**The Tabular & Balanced Measure Rule.** Root typography enforces `font-variant-numeric: tabular-nums` and restricts measure via `ch` ceilings (`24ch`–`26ch` headlines, `48ch`–`56ch` prose) paired with `text-wrap: pretty` to prevent awkward single-word orphans.

## Layout

All layout rules live inside `#ic-bf26-root` (`width: 100%`, `min-height: 100vh`, `overflow-x: clip`, scoped `box-sizing: border-box`) for WordPress theme isolation. Content aligns inside a centered `.ic-bf-container` (`max-width: 1120px`, `24px` horizontal padding).

- **Vertical Band Cadence:** The opening stage reserves `128px` top padding (`96px` below `680px`) to clear the fixed floating header and `64px` bottom padding (`56px` mobile). The showcase band uses `72px` top / `88px` bottom padding (`64px` top/bottom mobile) separated by a `1px solid #1e1e28` top seam, followed by the closing band (`32px` top / `84px` bottom) and minimal footer (`32px` top / `40px` bottom with a `1px solid #1e1e28` top seam).
- **Showcase Grid & Single-Focus Collapse:** Cards sit in a 3-column CSS Grid (`repeat(3, minmax(0, 1fr))`, `24px` gap) that collapses into a centered single column (`minmax(0, 440px)`, `justify-content: center`) whenever `[data-filtered="single"]` focuses one modality.
- **Responsive Breakpoints:**
  - **Tablet (`<= 960px`):** Card grid transitions to `repeat(2, minmax(0, 1fr))` (while single-filtered mode preserves `minmax(0, 440px)` specificity).
  - **Mobile (`<= 680px`):** Header tightens to `top: 12px`, `width: calc(100% - 24px)`, `padding: 10px 10px 10px 16px`, brand height `22px`, and nav CTA `0.875rem` (`9px 14px`). Hero graphic lockup stacks vertically (`gap: 18px`); filter bar shifts from horizontal pill strip to a 2x2 CSS Grid (`max-width: 342px`, `20px` radius); card grid collapses to `minmax(0, 1fr)`; card media height trims from `310px` to `280px`; closing panel compresses to `padding: 48px 24px`, `24px` radius, and `background-position: 86% 18%`; footer stacks left-aligned.

## Elevation & Depth

This system uses a **tonal-first hybrid model**: all resting page content remains flat, establishing spatial hierarchy through stepped obsidian surface values (`#050507` -> `#0b0b0f` -> `#121218`) bounded by `1px solid #1e1e28` hairline borders rather than drop shadows. Two subtle atmospheric gradients provide depth cues: an achromatic hero radial spotlight (`radial-gradient(920px 440px at 50% 18%, rgba(255, 255, 255, 0.045), transparent 70%)`) and a vertical darkening scrim over the closing panel backdrop (`linear-gradient(180deg, rgba(5, 5, 7, 0.34) 0%, rgba(5, 5, 7, 0.42) 100%)`).

### Shadow Vocabulary
- **Floating Header Shadow** (`box-shadow: 0 12px 32px rgba(0, 0, 0, 0.45)` paired with `backdrop-filter: blur(20px)`): Applied exclusively to the fixed `header-floating` pill capsule (`top: 18px`, `z-index: 900`) so it hovers cleanly above scrolling sections.

### Named Rules
**The Tonal-First Depth Rule.** Content cards, filter bars, and closing panels remain shadow-free; separation is achieved solely via tonal steps (`#050507` / `#0b0b0f` / `#121218`) and `1px` borders, reserving blur and drop shadows strictly for the fixed floating navigation capsule.

## Shapes

The form language relies exclusively on generous capsule radii and full-pill silhouettes, omitting sharp `0px` corners or tight `4px`–`12px` radii across containers and interactive controls:
- **Full Pills (`999px`):** Floating navigation bar, primary CTA buttons (`cta-hero`, `cta-nav`), desktop filter bar, and individual filter pills.
- **Large Structural Capsules (`26px` / `32px`):** Modality cards use `26px` radius with `overflow: hidden` so the lower media pane sits flush against the bottom edge beneath a full-bleed `1px solid #1e1e28` horizontal hairline; the closing panel uses `32px` on desktop (`24px` at `<= 680px`).
- **Compact Multi-Row Housing (`20px`):** Below `680px`, the 2x2 filter bar adapts from `999px` to `20px` so inner `999px` pill buttons remain nested cleanly inside `6px` padding.
- **Circular Status Dots (`50%`):** `7px × 7px` solid `#e4000b` circles mark the active filter button (`::before`) and focused card title (`::after`).

## Components

Every interactive component shares `--ic-ease: cubic-bezier(0.22, 1, 0.36, 1)`, inline `1.75px`-stroke SVG directional arrows (`viewBox="0 0 16 16"`, `stroke-linecap="round"`, `stroke-linejoin="round"`), and keyboard `:focus-visible` outlines (`2px solid #e4000b`, `outline-offset: 4px`). All transitions and keyframe animations disable cleanly under `@media (prefers-reduced-motion: reduce)`.

### Buttons
High-contrast surgical conversion pills built for immediate affordance against obsidian ground.
- **Shape:** Full-pill capsule (`999px` radius), `1px solid transparent` border, `white-space: nowrap`.
- **Hero / Closing CTA (`cta-hero`):** `#e4000b` fill, `#ffffff` label (`1.0625rem` / `17px`, weight `600`, line-height `1.3`), `padding: 16px 34px`, `8px` gap to an `18×18px` inline arrow SVG.
- **Header Nav CTA (`cta-nav`):** `#e4000b` fill, `#ffffff` label (`0.9375rem` / `15px`, weight `600`, line-height `1.25`), `padding: 10px 20px`, `8px` gap to a `16×16px` inline arrow SVG (`0.875rem`, `9px 14px` at `<= 680px`).
- **Hover / Focus:** Transitions `background-color` to `#c40009` and `transform: translateY(-1px)` over `0.26s cubic-bezier(0.22, 1, 0.36, 1)`; keyboard `:focus-visible` renders a `2px solid #e4000b` outline at `4px` offset.
- **Card Action Link (`card-action-link`):** Borderless inline-flex text link (`#f5f5f7`, `0.9375rem`, weight `600`, line-height `1.4`, `padding: 6px 0 16px`) with `8px` gap to a `15×15px` inline arrow SVG, transitioning color over `0.22s`.

### Chips
Segmented pill control (`filter-bar` + `filter-pill`) filtering the 3-card showcase between all views and single-card focus.
- **Style:** Outer housing uses `#121218` (`elevated`), `1px solid #1e1e28` border, `999px` radius (`20px` on `<= 680px` 2x2 grid), `6px` padding and `6px` gap. Unselected pills use transparent fill, `#b8b8c4` text (`0.9375rem`, weight `500`), `padding: 10px 18px` (`0.875rem`, `9px 12px` mobile).
- **State:** Hover shifts text to `#f5f5f7` (`0.24s`); selected (`aria-pressed="true"`) reveals a `#0b0b0f` surface pill with `#2e2e3d` border, `#f5f5f7` weight `600` text, and a leading `7px` `#e4000b` circular dot. Clicking an active filter pill toggles back to the default `"all"` view.

### Cards / Containers
Flat tonal containers separating copy from imagery with hairline geometry and rack-focus active state motion.
- **Modality Card (`modality-card`):**
  - **Corner Style:** `26px` radius, `overflow: hidden`.
  - **Background:** `#0b0b0f` at rest; `#121218` when focused (`data-state="active"`).
  - **Shadow Strategy:** Flat at rest and hover; hover shifts border to `#363646` and lifts `translateY(-2px)` over `0.28s`. Active cards shift border to `#343444`, append a `7px` `#e4000b` dot after `h3`, and play the `icBfFocusEnter` optical rack-focus keyframe (`0.4s cubic-bezier(0.22, 1, 0.36, 1)` from `opacity: 0.72`, `translateY(10px) scale(0.985)`, `filter: blur(4px)` to full clarity).
  - **Border:** `1px solid #1e1e28` perimeter plus a full-width `1px solid #1e1e28` top seam above the `310px`-tall (`280px` mobile) clickable `.ic-bf-card-media` button (`object-fit: contain`, bottom-centered, image scales `1.02` on hover over `0.36s`).
  - **Internal Padding:** `28px 24px 0` on the outer card; `18px 20px 0` inside the media trigger.
- **Closing Endorsement Panel (`closing-panel`):**
  - **Corner Style:** `32px` radius (`24px` at `<= 680px`).
  - **Background:** `#0b0b0f` fallback layered beneath `linear-gradient(180deg, rgba(5, 5, 7, 0.34) 0%, rgba(5, 5, 7, 0.42) 100%)` and dark atmospheric backdrop (`background-size: cover`, `center` desktop / `86% 18%` mobile).
  - **Border & Padding:** `1px solid #1e1e28` perimeter, centered vertical flex stack with `72px 40px` padding (`48px 24px` mobile).

### Navigation
- **Floating Glass Header (`header-floating`):** Fixed full-pill capsule (`top: 18px`, centered `width: min(1120px, calc(100% - 32px))`, `z-index: 900`, `padding: 12px 16px 12px 24px`), styled with `rgba(18, 18, 24, 0.86)`, `backdrop-filter: blur(20px)`, `1px solid #1e1e28` border, and `0 12px 32px rgba(0, 0, 0, 0.45)` shadow. Holds left-aligned brand mark (`28px` height desktop, `22px` mobile) and right-aligned `cta-nav`.
- **Footer:** Flat `#050507` ground band separated by a `1px solid #1e1e28` top border (`32px` top / `40px` bottom padding), arranging the `24px`-high brand logo and `0.875rem` `#b8b8c4` metadata row with `16px 28px` wrap spacing (vertical left stack below `680px`).

## Do's and Don'ts

### Do:
- **Do** encapsulate all selectors, custom properties, and `box-sizing: border-box` resets inside `#ic-bf26-root` with `overflow-x: clip` to prevent WordPress theme leakage or horizontal scroll.
- **Do** maintain the 95/5 chromatic ratio, keeping surfaces in `#050507`/`#0b0b0f`/`#121218` obsidian neutrals and reserving `#e4000b` strictly for conversion CTAs, focus outlines (`2px solid`, `4px` offset), carets, selection, and `7px` active dots.
- **Do** pair `#ffffff` (`cta-ink`) on `#e4000b` buttons (`4.88:1`), `#f5f5f7` (`ink`) on headings and active controls, and `#b8b8c4` (`muted`) on secondary prose and metadata.
- **Do** separate flat content tiers with `1px solid #1e1e28` borders (stepping to `#2e2e3d`–`#363646` on active/hover) and large capsule radii (`26px` cards, `32px` panels, `999px` pills).
- **Do** animate state transitions with `cubic-bezier(0.22, 1, 0.36, 1)` (`0.22s`–`0.4s`) and suppress all transitions and keyframes inside `@media (prefers-reduced-motion: reduce)`.
- **Do** author UI directional icons as inline `1.75px`-stroke SVGs (`15px`–`18px`) inheriting `currentColor`.

### Don't:
- **Don't** apply drop shadows or `backdrop-filter: blur(20px)` to resting cards, filter bars, or closing panels — reserve blurred elevation exclusively for `header-floating`.
- **Don't** introduce secondary or tertiary brand accent colors, neon edge glows, or saturated gradients onto cards or pill controls.
- **Don't** render `Bricolage Grotesque` for body prose, buttons, or legal captions, or substitute `Onest` for `h1`–`h3` display headings.
- **Don't** use tight corner radii (`0px`–`12px`), one-sided accent border bars, eyebrow kickers above headings, or Unicode/emoji glyphs in place of SVG strokes.
- **Don't** leave browser-default focus outlines, scrollbars, or selection colors unthemed — preserve `scrollbar-color: #2a2a36 #050507`, `#e4000b` caret/focus ring, and `tabular-nums`.
