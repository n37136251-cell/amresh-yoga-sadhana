---
name: "Amresh Yoga Sadhana"
description: "Editorial wellness design system uniting Vedic wisdom, modern wellness clarity, and calm, disciplined typography across English and Hindi."
---

## Overview

Amresh Yoga Sadhana embodies authentic, knowledgeable, disciplined, and calm personal mentorship. The visual language pairs deep midnight navy and indigo surfaces for contemplative and premium mentorship sections with warm ivory and crisp white surfaces for educational reading and daily practice frameworks. Muted gold appears strictly as a refined highlight—never as loud decoration. Generous whitespace, editorial serif headings, clean sans-serif body copy, and legible Devanagari typography create an unhurried, trustworthy experience for busy professionals and curious beginners alike.

## Colors

The palette preserves the six core brand colors—Deep Navy (`#10162D`), Royal Purple (`#39246C`), Deep Indigo (`#29245C`), Muted Gold (`#D6B77A`), Warm Ivory (`#F5F1E9`), and White (`#FFFFFF`)—paired with contrast-verified text and container roles from the tonal spread.

- **Deep Navy & Deep Indigo:** Anchor the hero, philosophy statement, and premium mentorship sections, conveying depth, stillness, and authority.
- **Warm Ivory & White:** Ground educational sections, the AMRESH Method, and the Knowledge Hub for comfortable long-form reading.
- **Royal Purple & Muted Gold:** Provide restrained brand accents, subtle borders, and primary highlight moments without visual noise.

```yaml
colors:
  deep-navy: "#10162D"
  on-deep-navy: "#FFFFFF"
  royal-purple: "#39246C"
  on-royal-purple: "#FFFFFF"
  deep-indigo: "#29245C"
  on-deep-indigo: "#FFFFFF"
  muted-gold: "#D6B77A"
  on-muted-gold: "#10162D"
  warm-ivory: "#F5F1E9"
  on-warm-ivory: "#10162D"
  gold-text: "#735B27"
  gold-soft: "#FFEFD5"
  primary: "#10162D"
  on-primary: "#FFFFFF"
  secondary: "#39246C"
  on-secondary: "#FFFFFF"
  tertiary: "#29245C"
  on-tertiary: "#FFFFFF"
  surface: "#FFFFFF"
  on-surface: "#10162D"
  surface-container: "#F5F1E9"
  on-surface-container: "#10162D"
  surface-muted: "#E6E2DA"
  on-surface-muted: "#484741"
  outline: "#AEABA4"
  outline-subtle: "#E6E2DA"
```

## Typography

A tri-script editorial hierarchy pairs **Playfair** for English display and section headings with **Poppins** for clean, modern English body copy and **Noto Sans Devanagari** for crisp, readable Hindi headings and prose. Every display and headline level above `32px` includes a `-mobile` counterpart.

```yaml
typography:
  display-lg:
    fontFamily: "Playfair"
    fontSize: 56px
    fontWeight: 600
    lineHeight: 64px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Playfair"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 40px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Playfair"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 48px
    letterSpacing: -0.25px
  headline-lg-mobile:
    fontFamily: "Playfair"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: -0.15px
  headline-md:
    fontFamily: "Playfair"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 36px
    letterSpacing: 0px
  title-lg:
    fontFamily: "Playfair"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: 0px
  title-md:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Poppins"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Poppins"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 26px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 22px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Poppins"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.5px
  label-sm:
    fontFamily: "Poppins"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.8px
  devanagari-lg:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: 0px
  devanagari-md:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 17px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  devanagari-sm:
    fontFamily: "Noto Sans Devanagari"
    fontSize: 14px
    fontWeight: 500
    lineHeight: 22px
    letterSpacing: 0px
```

## Layout & Spacing

The homepage uses a fluid mobile layout that expands to a centered 1200px max-width 12-column editorial grid on desktop (`1280px+`) with generous vertical breathing room between sections (`64px`–`96px`) and an `8px` base spacing rhythm.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section-sm: 48px
  section-lg: 80px
  page-margin: 24px
```

## Elevation & Depth

Depth is communicated primarily through alternating tonal bands (Deep Navy, Warm Ivory, White, Deep Indigo) and subtle `1px` hairline borders (`outline-subtle`) paired with soft, diffused ambient shadows on elevated cards. Avoid heavy drop shadows, neon glows, or busy multi-stop gradients.

## Shapes

Cards and containers use moderately rounded corners (`12px`–`16px`) for a warm, approachable editorial feel, while primary action buttons and category chips use clean pill or soft-rounded radii (`8px` or `9999px`).

```yaml
rounded:
  sm: 6px
  DEFAULT: 10px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are calm, unhurried, and respectful of `prefers-reduced-motion`. Hover states on cards and buttons animate only `transform`, `opacity`, and `color` over `200ms`–`300ms` with smooth deceleration.

```yaml
motion:
  state-change:
    duration: 200ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-enter:
    duration: 350ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

Copy is calm, grounded, evidence-aware, and free of exaggerated promises or sales urgency. Bilingual English and Hindi content sits harmoniously side-by-side or toggles cleanly via the header language switcher. Disclaimers are stated plainly and honestly.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
