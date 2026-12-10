---
name: "Expensa"
description: "Crisp, tactile Android expense-tracking system built around instant SMS capture and calm local ledger clarity."
---

## Overview

Expensa is a private, 100% offline personal expense tracker for Android. Its visual language pairs the clarity of a personal paper ledger with the immediacy of Android Material 3 surfaces: crisp off-white paper grounds, deep forest-green primary actions, and warm amber highlights for active capture states and alerts. The interface avoids noisy fintech gradients and decorative chrome, keeping every screen focused on fast one-tap categorization and scannable rupee totals.

## Colors

The palette anchors on a deep forest green (`#003B1B` / `#14532D`) for trust and financial calm, paired with a warm amber accent (`#D97706`) for active capture timers, uncategorized items, and permission attention states. Surfaces step subtly across warm neutral-green tones so cards and overlays separate cleanly without heavy shadows.

- **Primary:** Deep forest green for primary CTAs (`Save`, `+ Add Expense`), active navigation states, and key totals.
- **Accent & Semantic:** Warm amber (`#D97706`) for the 18-second auto-dismiss countdown and uncategorized badges; semantic green (`#15803D`) for granted permissions and verified SMS listeners; semantic error (`#BA1A1A`) for missing permissions or delete actions.

```yaml
colors:
  accent: "#D97706"
  on-accent: "#2A2A2A"
  accent-container: "#FEF3C7"
  on-accent-container: "#78350F"
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  light:
    primary: "#003B1B"
    on-primary: "#FFFFFF"
    primary-container: "#14532D"
    on-primary-container: "#FFFFFF"
    secondary: "#4D6451"
    on-secondary: "#FFFFFF"
    secondary-container: "#CCE7CE"
    on-secondary-container: "#1F3525"
    tertiary: "#591D28"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#75333E"
    on-tertiary-container: "#FFFFFF"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#F8FAF4"
    on-background: "#191C19"
    surface: "#F8FAF4"
    surface-dim: "#D8DBD5"
    surface-bright: "#F8FAF4"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F2F4EE"
    surface-container: "#ECEFE9"
    surface-container-high: "#E7E9E3"
    surface-container-highest: "#E1E3DD"
    on-surface: "#191C19"
    surface-variant: "#DCE5DA"
    on-surface-variant: "#404941"
    outline: "#717970"
    outline-variant: "#C0C9BE"
    inverse-surface: "#2E312D"
    inverse-on-surface: "#EFF2EB"
    inverse-primary: "#96D5A3"
  dark:
    primary: "#27845B"
    on-primary: "#FFFFFF"
    primary-pressed: "#1F704C"
    primary-container: "#193D2D"
    on-primary-container: "#A8E0BD"
    secondary: "#A9B5AD"
    on-secondary: "#101113"
    secondary-container: "#193D2D"
    on-secondary-container: "#A8E0BD"
    tertiary: "#8B94A3"
    on-tertiary: "#101113"
    tertiary-container: "#222725"
    on-tertiary-container: "#A9B5AD"
    attention: "#FCD34D"
    on-attention: "#101113"
    attention-container: "#2D2412"
    on-attention-container: "#FCD34D"
    success: "#4ADE80"
    on-success: "#101113"
    success-container: "#122B1E"
    on-success-container: "#4ADE80"
    error: "#F87171"
    on-error: "#101113"
    error-container: "#3B181C"
    on-error-container: "#F87171"
    background: "#101113"
    on-background: "#F3F4F6"
    surface: "#191C1B"
    surface-dim: "#101113"
    surface-bright: "#222725"
    surface-container-lowest: "#101113"
    surface-container-low: "#191C1B"
    surface-container: "#222725"
    surface-container-high: "#222725"
    surface-container-highest: "#2A313B"
    on-surface: "#F3F4F6"
    surface-variant: "#222725"
    on-surface-variant: "#A9B5AD"
    outline: "#8B94A3"
    outline-variant: "#2A313B"
    inverse-surface: "#F3F4F6"
    inverse-on-surface: "#101113"
    inverse-primary: "#A8E0BD"
```

## Typography

**Space Grotesk** gives rupee totals and screen titles crisp geometric authority. **Instrument Sans** handles all UI labels, category chips, and notes with high legibility at small mobile sizes. **Space Mono** renders raw CBoI SMS strings, account numbers (`XX5319`), and tabular timestamps.

```yaml
typography:
  display-lg:
    fontFamily: "Space Grotesk"
    fontSize: 40px
    fontWeight: 700
    lineHeight: 48px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Space Grotesk"
    fontSize: 32px
    fontWeight: 700
    lineHeight: 38px
    letterSpacing: -0.5px
  headline-lg:
    fontFamily: "Space Grotesk"
    fontSize: 24px
    fontWeight: 600
    lineHeight: 30px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Space Grotesk"
    fontSize: 20px
    fontWeight: 600
    lineHeight: 26px
    letterSpacing: -0.15px
  title-md:
    fontFamily: "Space Grotesk"
    fontSize: 16px
    fontWeight: 600
    lineHeight: 22px
    letterSpacing: 0px
  body-lg:
    fontFamily: "Instrument Sans"
    fontSize: 16px
    fontWeight: 400
    lineHeight: 24px
    letterSpacing: 0px
  body-md:
    fontFamily: "Instrument Sans"
    fontWeight: 400
    fontSize: 14px
    lineHeight: 20px
    letterSpacing: 0px
  body-sm:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0.1px
  label-lg:
    fontFamily: "Instrument Sans"
    fontSize: 14px
    fontWeight: 600
    lineHeight: 20px
    letterSpacing: 0.1px
  label-md:
    fontFamily: "Instrument Sans"
    fontSize: 12px
    fontWeight: 600
    lineHeight: 16px
    letterSpacing: 0.2px
  label-sm:
    fontFamily: "Instrument Sans"
    fontSize: 11px
    fontWeight: 600
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Space Mono"
    fontSize: 13px
    fontWeight: 400
    lineHeight: 18px
    letterSpacing: 0px
  mono-sm:
    fontFamily: "Space Mono"
    fontSize: 11px
    fontWeight: 400
    lineHeight: 16px
    letterSpacing: 0px
```

## Layout & Spacing

Mobile-first **Fluid Grid** targeting `390px` Android viewports with `16px` horizontal page margins and a strict `4px` / `8px` spacing scale. Cards use `16px` internal padding and `12px` vertical gaps so transaction rows and summary metrics scan cleanly without crowding.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 12px
  gutter-lg: 16px
  gutter-xl: 24px
  section: 32px
  page-margin: 16px
```

## Elevation & Depth

Tonal surface layering (`surface` -> `surface-container-low` -> `surface-container-lowest`) paired with crisp `1px` `outline-variant` hairline borders for in-app cards. The floating SMS Quick-Log Overlay uses a elevated `surface-container-lowest` card with a soft ambient drop shadow and `scrim` backdrop so it unmistakably reads as a system-level `TYPE_APPLICATION_OVERLAY` window floating above the active phone screen.

## Shapes

Soft Android Material 3 geometry: `16px` (`lg`) on cards and the floating overlay container, `12px` (`md`) on text inputs and primary buttons, and `9999px` (`full`) pill radii on quick-tap category chips and status badges.

```yaml
rounded:
  sm: 6px
  DEFAULT: 12px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Snappy, low-latency feedback tailored for one-handed mobile capture. Category chip taps respond in `100ms` so the user can tap a category and hit `Save` in under two seconds. Overlay windows slide and fade in over `220ms`.

```yaml
motion:
  chip-tap:
    duration: 100ms
    delay: 0ms
    timingFunction: ease-out
  overlay-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  overlay-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone:** Direct, calm, and practical—never chatty or promotional.
- **Capitalisation:** Sentence case for headings, labels, and buttons (`Save Expense`, `Add New`, `Open Settings`).
- **Terminology:** Use `Rs.` or `₹` consistently for Indian Rupee amounts with `tabular-nums`, two decimal places for paisa (`₹31.00`, `₹10,000.00`), and concise relative or clock timestamps (`Today, 2:14 PM`).
- **Action labels:** Verb-led and specific (`Save Expense`, `Add Cash Expense`, `Grant SMS Access`).

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Chip** → `@components/chip.html` — `chip-action`, `chip-input`, `chip-with-icon`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Typography** → `@components/typography.html` — `typography-display`, `typography-body`, `typography-label`
