---
name: Dimas Portfolio
description: Dark studio / spec-sheet portfolio for a Data Engineer & DevSecOps — shipped proof over claims.
colors:
  primary: "#c9f24d"
  neutral-bg: "#0c0b09"
  neutral-bg-raised: "#14120f"
  neutral-ink: "#f2efe9"
  neutral-ink-dim: "#b8b2a5"
  neutral-ink-faint: "#857f72"
  hairline: "rgba(242, 239, 233, 0.14)"
  accent-ink: "#1a1c06"
typography:
  display:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "clamp(2.6rem, 7.5vw, 6rem)"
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
    lineHeight: 1.2
    letterSpacing: "-0.03em"
  body:
    fontFamily: "Archivo, system-ui, sans-serif"
    fontSize: "1rem"
    fontWeight: 400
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
  lg: "6px"
spacing:
  gutter: "clamp(1.25rem, 4vw, 4rem)"
  row-y: "1.5rem"
  section-y: "4rem"
  container-max: "76rem"
components:
  email-cta:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.accent-ink}"
    rounded: "{rounded.md}"
    padding: "0.65rem 1.1rem"
  focus-ring:
    textColor: "{colors.primary}"
---

# Design System: Dimas Portfolio

<!-- impeccable:design-map -->
Name: Dimas Portfolio
Colors: primary: primary #c9f24d; neutral: neutral-bg #0c0b09; neutral: neutral-ink #f2efe9
Fonts: Archivo (display, headline, title, body); JetBrains Mono (label)
Type sizes: display clamp(2.6rem, 7.5vw, 6rem), headline clamp(1.5rem, 4vw, 2.6rem), title clamp(1.4rem, 3vw, 2rem), body 1rem, label 0.75rem
Spacing: gutter clamp(1.25rem, 4vw, 4rem), row-y 1.5rem, section-y 4rem, container-max 76rem
Radius: sm 1px, md 4px, lg 6px
North Star: "The Specimen Dossier"
Rules:
- The One Volt Rule. Lime appears on screen at most as: CTA fill, focus ring, live-dot, selection.
- The No-Box Rule. Structure comes from hairline rules and whitespace.
Don't:
- Don't use pure `#000`, cool grays, or a second saturated accent color.
- Don't put content in cards, panels, or card-grids — rows and rules only.
- Don't add skills-logo walls, contact forms, WebGL, or gradient heroes.
- Don't apply lime to anything beyond the One Volt Rule.
Do:
- Do keep all metadata in mono uppercase 0.75rem with 0.08em tracking.
- Do separate content with 1px hairlines (rgba(242, 239, 233, 0.14)) instead of boxes.
- Do gate every animation behind `prefers-reduced-motion: no-preference`.
- Do cap prose measures (52–65ch) and the display headline at 20ch.
Components (3): Project Row, Primary CTA, Mono Label
Full: .impeccable/design-full.md (read a section when you need its detail)
