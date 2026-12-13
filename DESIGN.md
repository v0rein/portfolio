---
name: Dionisius Marcell Portfolio
description: Dark studio / spec-sheet portfolio for a Data Engineer & DevSecOps — shipped proof over claims.
colors:
  primary: "#c9f24d"
  neutral-bg: "#0c0b09"
  neutral-ink: "#f2efe9"
  neutral-ink-dim: "#b8b2a5"
  neutral-ink-faint: "#857f72"
  hairline: "rgba(242, 239, 233, 0.14)"
  accent-ink: "#1a1c06"
typography:
  display:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(2.6rem, 5vw, 4.5rem)"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  display-mobile:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "2.25rem"
    fontWeight: 800
    lineHeight: 1.02
    letterSpacing: "-0.04em"
  headline:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(1.5rem, 4vw, 2.6rem)"
    fontWeight: 700
    lineHeight: 1.1
    letterSpacing: "-0.03em"
  title:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(1.4rem, 3vw, 2rem)"
    fontWeight: 700
    lineHeight: 1.55
    letterSpacing: "-0.03em"
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
    lineHeight: 1.55
  hero-body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "1.05rem"
    fontWeight: 400
    lineHeight: 1.55
  preview-label:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "0.875rem"
    fontWeight: 400
    lineHeight: 1.55
  contact-display:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(2rem, 6vw, 4rem)"
    fontWeight: 800
    lineHeight: 1.55
    letterSpacing: "-0.04em"
  cta:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(1.1rem, 3vw, 1.5rem)"
    fontWeight: 700
    lineHeight: 1.55
  label:
    fontFamily: "JetBrains Mono, ui-monospace, monospace"
    fontSize: "0.75rem"
    fontWeight: 400
    lineHeight: 1.55
    letterSpacing: "0.08em"
rounded:
  sm: "1px"
  md: "4px"
spacing:
  gutter: "clamp(1.25rem, 4vw, 4rem)"
  row-y: "1.5rem"
  section-y: "4rem"
  container-max: "76rem"
  control-min: "2.75rem"
components:
  email-cta:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.accent-ink}"
    typography: "{typography.cta}"
    rounded: "{rounded.md}"
    padding: "0.65rem 1.1rem"
  navigation-link:
    textColor: "{colors.neutral-ink-dim}"
    typography: "{typography.label}"
    padding: "0.5rem 0"
  preview-summary:
    textColor: "{colors.neutral-ink-dim}"
    typography: "{typography.preview-label}"
    padding: "0.7rem 0"
---

# Design System: Dionisius Marcell Portfolio

## Overview

**Creative North Star: "The Specimen Dossier"**

A dark studio / spec-sheet system for an engineering portfolio. Warm near-black gives the work a quiet backdrop; off-white typography and fine rules establish hierarchy without cards or decorative panels.

The surface uses Experience mode. Project artifacts lead, with restrained chrome and readable supporting evidence. Keep the existing Archivo and JetBrains Mono pairing, one lime accent, flat structure, and native interactions.

**Key Characteristics:**
- Warm dark canvas and off-white text.
- Editorial project rows with hairline separation.
- Archivo display type and compact mono metadata.
- Visible product evidence, native disclosures, and deliberate keyboard focus.

## Colors

Warm neutrals carry the interface. The single lime accent marks action and focus; project imagery retains its own colors.

### Primary
- **Lime** (`primary`, #c9f24d): email CTA, keyboard focus, availability dot, and selection.
- **Accent ink** (`accent-ink`, #1a1c06): readable text over lime.

### Neutral
- **Warm canvas** (`neutral-bg`, #0c0b09): page background.
- **Warm ink** (`neutral-ink`, #f2efe9): primary text and link hover.
- **Dim ink** (`neutral-ink-dim`, #b8b2a5): body copy, role line, navigation, and secondary links.
- **Faint ink** (`neutral-ink-faint`, #857f72): metadata, captions, and scrollbar thumb.
- **Hairline** (`hairline`, rgba(242, 239, 233, 0.14)): row and section dividers, quiet inline underlines.

**The One Volt Rule.** Lime is reserved for the email CTA, visible keyboard focus (including the focused skip link), availability dot, and text selection.

The fixed dark theme is intentional. No raised surface color is used. Reference tonal ramps in the sidecar support panel inspection; they are not additional runtime palette tokens.

## Typography

**Display and body:** Archivo, system-ui, sans-serif. **Metadata:** JetBrains Mono, ui-monospace, monospace. Both are self-hosted WOFF2 variable fonts with `font-display: swap` and Latin/Latin Extended subsets.

### Hierarchy
- **Display:** hero name uses `display`; switch to `display-mobile` at 640px and below. The role line shares its size, line-height and tracking, with weight 400 and dim ink. Maximum measure: 20ch; balance and allow long words to wrap.
- **Headline:** `headline` is the project title role, not the section heading. Project names wrap without forcing horizontal scroll.
- **Title:** `title` is the section-heading role. Its line-height inherits the actual 1.55 base; it is not 1.2.
- **Body / hero body:** use `body` for prose and `hero-body` for the opening promise. Measures: 52ch for hero copy, 60ch for project descriptions, 65ch for About.
- **Preview label:** `preview-label` covers disclosure text and capture captions.
- **Contact display / CTA:** use `contact-display` for the closing heading and `cta` for the email action.
- **Label:** `label` is uppercase, tabular, and tracked metadata. The hero email is an existing weight-600 variation, not a second type family.

## Layout

The shared wrapper is full-width, centered, and capped by `container-max`; inline padding follows `gutter`. Rows use a 3rem index track, a shrinking content track (`minmax(0, 1fr)`), a 1.25rem column gap, and `row-y` vertical padding. Work, About, and Contact use generous section spacing rather than boxes.

Header links and hero availability wrap naturally. The hero has no viewport-based minimum height. Its desktop padding is clamp(2rem, 4vh, 3rem) above and 1rem below; section heads have 1.5rem above and 1rem below.

At **640px and below**, rows become one column, the footer stacks, and availability uses an icon/text grid with the email on the second row. Header padding becomes 1rem with a 0.5rem row gap; hero padding becomes 1.5rem / 0.75rem; availability margin and section-heading top padding become 1rem.

Header links have minimum width and height `control-min`. Hero email, project action links, and disclosure summaries have at least that height. Captures and mockups are fluid up to 47.5rem, with intrinsic dimensions and automatic height. Keep the lead dashboard action visible at 1440 × 900 and 390 × 844; the 320–1440px / 200% text checks are the verified baseline, not a guarantee for every device.

## Elevation & Depth

There are no page shadows, raised panels, floating screenshots, or decorative blur. Depth comes from text contrast, whitespace, and hairline separation.

**Shadow Vocabulary:** none. A visible keyboard-focus outline is not elevation: it is 2px lime, offset 3px, with the small focus corner radius.

**The No-Box Rule.** Structure comes from hairline rules and whitespace. Project rows are not cards or panels; boxes inside captured project imagery belong to the artifact, not the portfolio chrome.

One entrance sequence runs only under `prefers-reduced-motion: no-preference`: a 0.7s rise with cubic-bezier(0.16, 1, 0.3, 1), translating 14px to zero and fading in. The promise and availability are delayed 0.08s and 0.16s. Reduced motion retains the visible default content and native disclosure feedback.

## Shapes

The interface is predominantly square and rule-based. `sm` is the 1px focus corner radius; `md` is the email CTA's 4px radius. The 0.5rem availability dot is circular (50% radius). There is no large-radius token.

Dividers use the hairline color at 1px. Project imagery keeps its original shape; captures and previews are not decorative containers. The favicon is an off-white D on the warm dark canvas.

## Components

### Navigation
Quiet, always visible text anchors. Header brand uses weight 700; nav uses the mono label role. Links have the minimum hit area above, dim ink, and warm-ink hover. Keyboard focus uses the shared outline. The skip link appears on focus and moves focus to `main`.

### Project Row
An editorial article with index, linked title, practical outcome, stack, and action links. Year and solo authorship appear once in the section header. Action links use authored SVG external-link icons, 44px minimum height at the default text size, unique project-specific accessible labels, and a warm underline on hover. Title hover underlines the name.

### Primary CTA
The closing email action uses the `email-cta` tokens. It brightens to 1.06 on hover; focus retains the shared lime outline. Contact links wrap with a 1rem gap. This is a mail link, not a form or asynchronous request: loading, error, and disabled states are not part of this component.

### Mono Label
Compact, uppercase metadata with tabular numerals. Use faint ink for supporting information and dim ink for actions; do not turn prose into a wall of mono text.

### Project Preview
Use native `details` / `summary` for the four optional mockups. The visible label is “Preview · illustrative mockup”; its accessible name is “Preview · illustrative mockup for {project}”, preserving the visible phrase and distinguishing projects. Summaries use the preview-label role, 0.7rem vertical padding and minimum control height. Hover and open state use warm ink; keyboard focus remains visible. Keep native expanded/collapsed behavior and image alt text.

### Dashboard Capture
The lead project displays an actual image directly in its row, outside a disclosure. It uses the same fluid image sizing with a 0.875rem faint-ink caption. Date the capture separately from its underlying data; it is a static capture, not a live embedded dashboard.

### Polish details

- Mode: Experience. Preserve the dark studio / spec-sheet identity and existing project copy.
- The lead project displays an actual dashboard capture directly in its row. The capture comes from https://v0rein.github.io/harga-pangan/, taken 13 Dec 2026 with loaded production data dated 11 Dec 2026. File: `public/shots/harga-pangan-live.webp`, 1280 × 1280. Caption distinguishes capture date from data date; recapture and update both dates when replacing it.
- Other project previews use native `details` / `summary`, available to keyboard and touch without JavaScript. Label those SVG previews as illustrative mockups.
- Hero has no viewport-based minimum height: desktop padding clamp(2rem, 4vh, 3rem) above and 1rem below, mobile 1.5rem above and 0.75rem below. Keep the lead dashboard action visible initially at 1440 × 900 and 390 × 844.
- Header links have a minimum 2.75rem width and height; hero email has a minimum 2.75rem height. Center text within the hit area. On mobile, header padding is 1rem, header row gap 0.5rem, availability top margin 1rem and section-heading top padding 1rem, keeping the lead action visible after expanding touch targets.
- Shared year and solo authorship appear once in the section header. Per-project metadata lists the stack. Descriptions explain practical results before implementation.
- Preview controls use 0.875rem body type, with a 44px minimum target. Project links also have a 44px minimum target.
- Supporting hero copy remains 1.05rem. Contact heading uses clamp(2rem, 6vw, 4rem); the primary CTA uses clamp(1.1rem, 3vw, 1.5rem).
- Header, availability, section metadata and contact links wrap. Long project names and email addresses wrap without horizontal overflow at 200% text size.
- Use warm off-white for link hover underlines. Reserve lime for the primary CTA, focus rings, live dot and selection.

## Do's and Don'ts

### Do:
- **Do** use the documented warm palette and shared font roles.
- **Do** keep metadata mono, uppercase, 0.75rem, with 0.08em tracking.
- **Do** separate rows and sections with the 1px hairline color.
- **Do** retain at least 2.75rem hit-area dimensions on header links and height on the hero email, project links, and preview controls.
- **Do** keep each preview's accessible name project-specific while retaining the complete visible label.
- **Do** gate entrance animation behind prefers-reduced-motion: no-preference.
- **Do** preserve the capture date and data date when replacing a real screenshot.

### Don't:
- **Don't** use pure #000, cool gray replacements, or a second saturated accent in the page chrome.
- **Don't** add cards, panels, skills-logo walls, contact forms, WebGL, or gradient heroes.
- **Don't** use lime beyond the One Volt Rule.
- **Don't** describe illustrative mockups as actual product captures.
- **Don't** restore floating hover-only previews or introduce a fixed viewport-height hero.
