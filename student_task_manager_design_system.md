---
name: "Scholarly Cobalt"
description: "A crisp blue-and-white academic productivity design system built for clarity, focus, and calm task management."
---

## Overview

Scholarly Cobalt is a clean, professional design system crafted for **Student Task Manager**, a web application that helps students organize coursework, deadlines, and priorities without visual clutter. The system pairs crisp white surfaces with deep cobalt blue accents to evoke academic focus, reliability, and calm momentum. Built around a **Corporate / Modern** aesthetic with restrained tonal layering and clear typographic hierarchy, it keeps every metric, filter, and task action scannable across both desktop and mobile viewports.

## Colors

The palette anchors on a deep cobalt blue primary (`#0037B0` / `#1D4ED8`) against pure white (`#FFFFFF`) and cool alabaster (`#FAF8FF`) surfaces. Semantic status colors are reserved strictly for task priority and completion states so color always carries meaning.

- **Primary:** Deep cobalt blue used for primary actions, active filter states, and key brand moments.
- **Surfaces:** Layered cool-white and alabaster containers (`surface-container-lowest` through `surface-container`) separate cards from the page canvas without heavy borders.
- **Status:** Emerald green for completed tasks and low-urgency indicators; amber for medium priority and approaching due dates; crimson error tokens for high-priority tasks and destructive delete confirmations.

```yaml
colors:
  success: "#15803D"
  on-success: "#FFFFFF"
  success-container: "#DCFCE7"
  on-success-container: "#14532D"
  warning: "#B45309"
  on-warning: "#FFFFFF"
  warning-container: "#FEF3C7"
  on-warning-container: "#78350F"
  light:
    primary: "#0037B0"
    on-primary: "#FFFFFF"
    primary-container: "#1D4ED8"
    on-primary-container: "#FFFFFF"
    secondary: "#4D5B94"
    on-secondary: "#FFFFFF"
    secondary-container: "#DCE1FF"
    on-secondary-container: "#1D2C63"
    tertiary: "#7F2500"
    on-tertiary: "#FFFFFF"
    tertiary-container: "#FFDBCF"
    on-tertiary-container: "#5C1900"
    error: "#BA1A1A"
    on-error: "#FFFFFF"
    error-container: "#FFDAD6"
    on-error-container: "#93000A"
    background: "#FAF8FF"
    on-background: "#1A1B23"
    surface: "#FAF8FF"
    surface-dim: "#D9D9E5"
    surface-bright: "#FFFFFF"
    surface-container-lowest: "#FFFFFF"
    surface-container-low: "#F3F2FE"
    surface-container: "#EDEDF9"
    surface-container-high: "#E8E7F3"
    surface-container-highest: "#E2E1ED"
    on-surface: "#1A1B23"
    surface-variant: "#E0E1F4"
    on-surface-variant: "#434655"
    outline: "#747686"
    outline-variant: "#C4C5D7"
    inverse-surface: "#2E3039"
    inverse-on-surface: "#F0F0FB"
    inverse-primary: "#B7C4FF"
  dark:
    primary: "#B7C4FF"
    on-primary: "#002682"
    primary-container: "#1D4ED8"
    on-primary-container: "#FFFFFF"
    secondary: "#B7C4FF"
    on-secondary: "#1D2C63"
    secondary-container: "#35437B"
    on-secondary-container: "#DCE1FF"
    tertiary: "#FFB59C"
    on-tertiary: "#5C1900"
    tertiary-container: "#A73400"
    on-tertiary-container: "#FFDBCF"
    error: "#FFB4AB"
    on-error: "#690005"
    error-container: "#93000A"
    on-error-container: "#FFDAD6"
    background: "#11131B"
    on-background: "#E2E1ED"
    surface: "#11131B"
    surface-dim: "#11131B"
    surface-bright: "#373942"
    surface-container-lowest: "#0C0E16"
    surface-container-low: "#1A1B23"
    surface-container: "#1E1F27"
    surface-container-high: "#282932"
    surface-container-highest: "#33343D"
    on-surface: "#E2E1ED"
    surface-variant: "#434655"
    on-surface-variant: "#C4C5D7"
    outline: "#8E90A0"
    outline-variant: "#434655"
    inverse-surface: "#E2E1ED"
    inverse-on-surface: "#2E3039"
    inverse-primary: "#2151DA"
```

## Typography

**Red Hat Text** anchors display titles and section headings with geometric clarity. **Instrument Sans** handles all task descriptions, form labels, and metadata with high legibility at small sizes. **Spline Sans Mono** is used for tabular task counts and due-date timestamps.

```yaml
typography:
  display-lg:
    fontFamily: "Red Hat Text"
    fontSize: 36px
    fontWeight: 700
    lineHeight: 44px
    letterSpacing: -0.5px
  display-lg-mobile:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-lg:
    fontFamily: "Red Hat Text"
    fontSize: 28px
    fontWeight: 700
    lineHeight: 34px
    letterSpacing: -0.25px
  headline-md:
    fontFamily: "Red Hat Text"
    fontSize: 22px
    fontWeight: 600
    lineHeight: 28px
    letterSpacing: -0.15px
  title-lg:
    fontFamily: "Red Hat Text"
    fontSize: 18px
    fontWeight: 600
    lineHeight: 24px
    letterSpacing: 0px
  title-md:
    fontFamily: "Instrument Sans"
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
    fontSize: 14px
    fontWeight: 400
    lineHeight: 20px
    letterSpacing: 0px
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
    fontWeight: 500
    lineHeight: 14px
    letterSpacing: 0.3px
  mono-md:
    fontFamily: "Spline Sans Mono"
    fontSize: 13px
    fontWeight: 500
    lineHeight: 18px
    letterSpacing: 0px
```

## Layout & Spacing

The dashboard uses a **Fixed-Max-Width Grid** (`max-w-5xl` / `1024px`) centered on desktop with generous side breathing room, collapsing smoothly to a single-column **Fluid Grid** on mobile (`390px`) with `16px` horizontal padding. A strict `4px` / `8px` spacing scale governs all internal card padding and inter-element gaps.

```yaml
spacing:
  gutter-xs: 4px
  gutter-sm: 8px
  gutter-md: 16px
  gutter-lg: 24px
  gutter-xl: 32px
  section: 40px
  page-margin: 24px
```

## Elevation & Depth

Hierarchy is established through **tonal layers** and **low-contrast hairline outlines** (`outline-variant`) rather than heavy drop shadows. Primary cards sit on pure white (`surface-container-lowest`) over the cool alabaster page canvas (`surface`), with subtle `1px` borders. Modals and confirmation dialogs use a soft, cool-tinted ambient shadow (`0 16px 40px -12px rgba(0, 55, 176, 0.14)`) and a clean scrim backdrop.

## Shapes

Corners are crisp and approachable: cards and modal sheets use `12px` (`md`), form inputs and buttons use `8px` (`DEFAULT`), and filter tabs or priority badges use `full` pill radii for quick visual scanning.

```yaml
rounded:
  sm: 4px
  DEFAULT: 8px
  md: 12px
  lg: 16px
  xl: 24px
  full: 9999px
```

## Motion & Micro-interaction

Transitions are crisp and purposeful. Hover states, filter tab switches, and checkbox completions respond in `120ms` (`state-change`), while task editor modals and delete confirmation dialogs enter smoothly over `220ms` (`surface-enter`). Only `transform`, `opacity`, and color properties animate; layout properties never transition.

```yaml
motion:
  state-change:
    duration: 120ms
    delay: 0ms
    timingFunction: ease-out
  surface-enter:
    duration: 220ms
    delay: 0ms
    timingFunction: cubic-bezier(0.2, 0, 0, 1)
  surface-exit:
    duration: 150ms
    delay: 0ms
    timingFunction: cubic-bezier(0.3, 0, 1, 1)
```

## Voice & Content Strategy

- **Tone of voice:** Encouraging, clear, and academic-friendly—never corporate jargon or overly cutesy.
- **Capitalisation:** Sentence case for task descriptions, helper text, and empty states; Title Case for the application name ("Student Task Manager") and concise button labels.
- **Terminology:** Use "Task", "Pending", "Completed", "Due Date", and "Priority" consistently across stats, filters, and modals.
- **Button and action labels:** Verb-led and specific: "Add Task", "Save Changes", "Delete Task", "Mark Complete".
- **Empty & confirmation states:** Empty filtered lists explain what is missing and offer a clear next step (e.g., "No pending tasks—enjoy the clear schedule or add a new task."). Delete confirmations always name the task being removed.
- **Dates & numbers:** Use `MMM D, YYYY` format (e.g., `Dec 8, 2026`) and `tabular-nums` on all counters.

## Components

Component implementations live as individual HTML sticker sheet files in
`components/`. Each file contains the canonical, styled HTML components with
`<!-- COMPONENT: name -->` comment markers. Read each file before use.

- **Badge** → `@components/badge.html` — `badge-numeric`, `badge-dot`
- **Button** → `@components/button.html` — `button-primary`, `button-icon`, `button-with-icon`
- **Card** → `@components/card.html` — `card-elevated`, `card-action`, `card-interactive`, `card-interactive-2`
- **Input Field** → `@components/input-field.html` — `input-field-text`, `input-field-icon`
- **Modal** → `@components/modal.html` — `modal-standard`, `modal-alert`, `modal-drawer`
- **Tabs** → `@components/tabs.html` — `tabs-horizontal`, `tabs-with-icon`
