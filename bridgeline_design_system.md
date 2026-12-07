---
name: "Bridgeline — Collegiate Editorial"
description: "Distinguished collegiate editorial design system pairing deep Navy Blue, Metallic Gold, and warm off-white surfaces with high-contrast serif headlines."
---

## Overview

Bridgeline's visual identity is built for ambitious undergraduates (18–22), accomplished alumni hosts, and university career partners. It avoids generic campus-app clichés in favor of a **distinguished editorial** aesthetic: generous whitespace, crisp hairline gold rules, subtle navy-to-black gradients in hero moments, and a geometric route-line / bridge motif connecting cities across the United States.

## Colors

The palette anchors on deep **Navy Blue** (`#0B1F3A`) for hero moments and primary navigation, **Ink Black** (`#111317`) for body text and the global footer, and **Metallic Gold** (`#C59B27`) used sparingly for primary CTAs, hairline dividers, active indicators, and highlighted metrics. Content areas rest on warm off-white (`#FAF9F5`) and crisp white (`#FFFFFF`) surfaces.

- **Navy (`#0B1F3A`) & Deep Navy (`#061121`):** Hero backgrounds, secondary outline buttons, and structural anchors.
- **Metallic Gold (`#C59B27`) & Gold Hover (`#D4AC38`):** Primary "Pre-Order" CTAs, thin 1px rules, progress fills, and key data accents. Paired with `#111317` text for >7:1 WCAG AA/AAA contrast.
- **Gold Text (`#775A00`):** Accessible dark-gold tone for text labels and small icons on light `#FAF9F5` surfaces (>5.8:1 contrast).
- **Ink Black (`#111317`):** Footer background and primary headings/body text.

```yaml
colors:
  navy: "#0B1F3A"
  navy-deep: "#061121"
  gold: "#C59B27"
  gold-hover: "#D4AC38"
  gold-text: "#775A00"
  gold-tint: "#FFEFD2"
  ink-black: "#111317"
  success: "#1B6B46"
  error: "#BA1A1A"
  light:
    primary: "#0B1F3A"
    on-primary: "#FFFFFF"
    primary-container: "#1F314D"
    on-primary-container: "#D6E3FF"
    secondary: "#775A00"
    on-secondary: "#FFFFFF"
    secondary-container: "#FFEFD2"
    on-secondary-container: "#3E2E00"
    surface: "#FAF9F5"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F4F4F0"
    surface-container: "#EFEEEA"
    surface-container-high: "#E9E8E4"
    on-surface: "#111317"
    on-surface-variant: "#44474D"
    outline: "#75777E"
    outline-variant: "#D5D4CE"
  dark:
    primary: "#B5C7EA"
    on-primary: "#0B1F3A"
    primary-container: "#1F314D"
    on-primary-container: "#D6E3FF"
    secondary: "#EEC14B"
    on-secondary: "#251A00"
    secondary-container: "#5A4300"
    on-secondary-container: "#FFEFD2"
    surface: "#111317"
    surface-container-lowest: "#0A0C0F"
    surface-container-low: "#191C21"
    surface-container: "#21252C"
    surface-container-high: "#2C313A"
    on-surface: "#F2F1ED"
    on-surface-variant: "#C4C6CE"
    outline: "#8E9098"
    outline-variant: "#363A42"
```

## Typography

An editorial pairing: **Newsreader** (a tight, optical-size serif, set with negative tracking and gold italics for accent words) gives headlines weight and confidence, **Inter** provides clean, highly scannable sans-serif legibility for body copy and controls, and **Spline Sans Mono** handles tabular numbers, video runtimes, and route codes.

```yaml
typography:
  display-lg:
    fontFamily: "Newsreader"
    fontSize: 60px
    fontWeight: 600
    lineHeight: 66px
    letterSpacing: -0.75px
  display-lg-mobile:
    fontFamily: "Newsreader"
    fontSize: 32px
    fontWeight: 600
    lineHeight: 38px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Newsreader"
    fontSize: 40px
    fontWeight: 600
    lineHeight: 46px
    letterSpacing: -0.5px
  headline-lg-mobile:
    fontFamily: "Newsreader"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Newsreader"
    fontSize: 28px
    fontWeight: 600
    lineHeight: 34px
    letterSpacing: -0.2px
  title-lg:
    fontFamily: "Inter"
    fontSize: 20px
    fontWeight: 700
    lineHeight: 28px
    letterSpacing: 0px
  title-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 700
    lineHeight: 24px
    letterSpacing: 0.1px
  body-lg:
    fontFamily: "Inter"
    fontSize: 18px
    fontWeight: 400
    lineHeight: 28px
    letterSpacing: 0px
  body-md:
    fontFamily: "Inter"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Inter"
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Inter"
    fontSize: 15px
    fontWeight: 700
    lineHeight: 20px
    letterSpacing: 0.25px
  label-sm:
    fontFamily: "Inter"
    fontSize: 12px
    fontWeight: 700
    lineHeight: 16px
    letterSpacing: 0.6px
  mono-sm:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0.2px
```

## Layout & Spacing

Desktop layouts (`1440px`) use a **12-column max-width grid (`max-w-7xl`, 1248px)** with generous vertical section breathing room (`64px`–`96px`). Mobile layouts (`390px`) collapse to a single fluid column with `20px`–`24px` horizontal padding. All spacing follows a strict `4px` / `8px` base rhythm.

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

Hierarchy is established primarily through **tonal surface contrast** (`#FAF9F5` page ground vs. `#FFFFFF` cards vs. `#0B1F3A` hero) and **1px hairline borders** (`outline-variant` or subtle gold rules) rather than heavy drop shadows. Interactive elements gain a soft ambient shadow only on hover/focus (`0 8px 24px -4px rgba(11, 31, 58, 0.14)`), and gold primary CTAs gain a subtle warm gold glow (`0 8px 24px -4px rgba(197, 155, 39, 0.35)`).

## Shapes

Corners are crisp and architectural—never bubbly. Cards and containers use `8px` (`DEFAULT`) or `12px` (`md`), buttons and form inputs use `6px` (`sm`), and filter chips or status badges use `9999px` (`full`).

```yaml
rounded:
  none: 0px
  sm: 6px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  full: 9999px
```

## Motion & Micro-interaction

Motion is crisp, smooth, and non-bouncy (`200ms`, `ease-out`). All buttons lift and pop up on hover (`scale(1.05) translateY(-2px)`), gaining a soft shadow; primary gold buttons brighten slightly (`#D4AC38`) with a soft gold glow, while secondary navy outline buttons fill with `#0B1F3A` and switch text to `#FFFFFF`. Keyboard `:focus-visible` mirrors the hover lift plus a 2px `#C59B27` focus ring. Touch devices use a subtle pressed scale-down (`scale(0.98)`).

```yaml
motion:
  button-hover:
    duration: 200ms
    delay: 0ms
    timingFunction: ease-out
  filter-update:
    duration: 150ms
    delay: 0ms
    timingFunction: ease-out
  accordion-toggle:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
```

## Voice & Content Strategy

- **Tone:** Confident, warm, and aspirational—professional without sounding stiff or corporate. Speak directly to undergraduates ("you", "your next role") and alumni ("host", "mentor").
- **Headlines:** Under 10 words, sentence case or refined title case, no buzzwords ("reimagine", "elevate", "seamlessly").
- **CTAs:** Clear verb phrases (`Pre-Order Now`, `Host a Visit`, `Apply for Trip`, `Reserve Seat`).
- **Sample Data:** Realistic US cities, universities, companies, and student/alumni names; all placeholder data is explicitly labeled as placeholder where requested.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
