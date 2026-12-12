---
name: FRC Team 5171
colors:
  surface: '#f6f6f6'
  surface-dim: '#dedede'
  surface-bright: '#ffffff'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#efefef'
  surface-container: '#eaeaea'
  surface-container-high: '#e4e4e4'
  surface-container-highest: '#dddddd'
  on-surface: '#1a1c19'
  on-surface-variant: '#424942'
  inverse-surface: '#2f312e'
  inverse-on-surface: '#f0f1ec'
  outline: '#727971'
  outline-variant: '#c2c8bf'
  surface-tint: '#2a844a'
  primary: '#2a844a'
  on-primary: '#ffffff'
  primary-container: '#a8f5bc'
  on-primary-container: '#00210d'
  inverse-primary: '#8cd8a1'
  secondary: '#506352'
  on-secondary: '#ffffff'
  secondary-container: '#d3e8d3'
  on-secondary-container: '#0e1f12'
  tertiary: '#3a6470'
  on-tertiary: '#ffffff'
  tertiary-container: '#beeaf7'
  on-tertiary-container: '#001f27'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#410002'
  background: '#f6f6f6'
  on-background: '#1a1c19'
  surface-variant: '#e4e4e4'
typography:
  display-lg:
    fontFamily: Space Grotesk
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Space Grotesk
    fontSize: 22px
    fontWeight: '700'
    lineHeight: 28px
    letterSpacing: -0.015em
  title-md:
    fontFamily: Space Grotesk
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 22px
    letterSpacing: -0.01em
  body-md:
    fontFamily: Inter
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 21px
    letterSpacing: 0em
  label-sm:
    fontFamily: Inter
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
  mono-md:
    fontFamily: Roboto Mono
    fontSize: 13px
    fontWeight: '600'
    lineHeight: 18px
    letterSpacing: 0.02em
spacing:
  unit: 8px
rounded:
  DEFAULT: 12px
  md: 16px
  lg: 22px
  full: 9999px
---
<!--IMPORTANT: This is a copy from team5171/files. For the most up to date, see https://github.com/team5171/files/blob/main/design/DESIGN.md  -->
# Design System: FRC Team 5171

The unified design language for all **FRC Team 5171** software, spanning web apps, pit utilities, scouting tools, Team 5171 Accounts/SSO, and native Android/iPhone apps.

## 1. Visual Theme & Atmosphere

Team 5171's design language is **industrial, pit-ready Material Design 3** — built for fast-paced robotics competitions, dimly lit pits, and shared team devices where data must be scanned and acted on in seconds. The interface prioritizes clarity over decoration: crisp neutral surfaces (`#f6f6f6` in light mode, auto-adapting to dark mode via Material Dynamic Colors) keep the canvas calm so metrics, statuses, and primary actions stand out immediately.

Rather than ornamental gradients or heavy drop shadows, visual hierarchy comes from tonal surface-container stepping, hairline borders, and disciplined accent color. Pairing **Space Grotesk** for sharp, geometric headings with **Inter** for clean UI copy and **Roboto Mono** for IDs, match numbers, and telemetry gives every Team 5171 product a cohesive engineering-tool identity across web and mobile.

## 2. Color Palette & Roles

### Primary Foundation
- **Pit Neutral Surface** (`#f6f6f6`) — Default light-mode page canvas (`surface` / `background`).
- **Elevated Card Surface** (`#efefef` / `#e4e4e4`) — Tonal container stepping (`surface-container-low` and `surface-container-high`) for panels, drawers, sheets, and dialogs.
- **Hairline Sage Outline** (`#c2c8bf`) — Dividers, card borders, and resting input outlines (`outline-variant`).
- **Structural Slate Outline** (`#727971`) — Focused input borders and higher-contrast separators (`outline`).

### Accent & Interactive
- **Salem Green** (`#2a844a`) — Default primary accent for primary CTAs, active navigation states, and positive/ready indicators.
- **Mint Charge Container** (`#a8f5bc`) with **Deep Forest Ink** (`#00210d`) — Tonal primary containers, active chips, and highlights.
- **Approved Team 5171 Accent Seeds** (for dynamic theming / per-app accenting):
  - **Salem Green** (`#2a844a`) — Default
  - **Team 5171 Crimson** (`#b3261e`) — Team heritage red
  - **Pit Cobalt** (`#00639b`) — Diagnostic / analytics blue
  - **Voltage Amber** (`#9a5b13`) — Caution / staging accent

### Typography & Text Hierarchy
- **Charcoal Ink** (`#1a1c19`) — Primary headings, key values, and body copy (`on-surface`).
- **Muted Moss Slate** (`#424942`) — Secondary labels, metadata, timestamps, and helper text (`on-surface-variant`).
- **Pure White** (`#ffffff`) — Text and icons on primary or error fills (`on-primary`, `on-error`).

### Functional States
- **Ready / Success** — Salem Green (`#2a844a`) on Mint Charge Container (`#a8f5bc`).
- **Warning / In Progress** — Voltage Amber (`#9a5b13`) or Secondary Sage (`#506352`) on tonal container (`#d3e8d3`).
- **Critical / Error** — Alert Crimson (`#ba1a1a`) on Soft Coral Container (`#ffdad6`) with Deep Maroon Ink (`#410002`).
- **Info / Telemetry** — Pit Teal (`#3a6470`) on Ice Cyan Container (`#beeaf7`).

## 3. Typography Rules

### Hierarchy & Weights
- **Display & Headings (`h1`–`h6`)**: **Space Grotesk** (`400`–`700`, primarily `600` SemiBold and `700` Bold). Geometric, technical character with tight negative tracking (`-0.015em` to `-0.02em`) for app titles, section headers, and KPI callouts.
- **Body & UI Controls**: **Inter** (`400`–`700`). Clean, high-legibility sans-serif for navigation, form labels, descriptions, and logs.
- **IDs, Codes & Telemetry (`.mono`)**: **Roboto Mono** (`400`–`700`). Fixed-width precision for team numbers (`5171`), match numbers (`Q42`), asset/serial IDs, voltages, scores, and timestamps.
- **Icons**: **Material Symbols Outlined** (`opsz 20–48`, `wght 400`).

### Spacing Principles
- Tight line-height (`1.15`–`1.25`) on Space Grotesk headings to keep layouts compact and scannable.
- Relaxed line-height (`1.5`) on Inter body copy and multi-line notes.
- Slight positive letter-spacing (`0.02em`) on small uppercase labels and monospace identifiers.

## 4. Component Stylings

### Buttons
- **Corner Radius**: `12px` (`0.75rem`) for standard buttons, `16px` (`1rem`) for medium/prominent actions, `22px` (`1.375rem`) for hero CTAs.
- **Primary**: Solid primary fill (`#2a844a`) with `#ffffff` text and optional leading Material Symbol icon.
- **Secondary / Tonal**: `surface-container-high` fill with `1px` hairline `outline-variant` border.
- **Text / Ghost**: Transparent background with primary or error text and subtle tonal hover fill.

### Cards & Containers
- Rounded M3 surfaces (`12px`–`16px` radius) using `surface-container-low` (`#efefef`) or `surface-container-high` (`#e4e4e4`) with `1px` `outline-variant` borders.
- Internal padding: `1.5rem` (`24px`) for primary panels; `0.75rem 1rem` (`12px 16px`) for dense list rows.
- Flat, elevation-via-tone design — avoid heavy drop shadows.

### Navigation
- **Desktop**: Persistent left navigation drawer with app title, Team 5171 account summary card, primary view links, and utility actions (`Guide`, `Sign Out`).
- **Mobile**: Responsive bottom navigation bar with clear icons and short labels.

### Inputs & Forms
- Outlined Material 3 fields with `12px` radius, `outline-variant` resting border, and `primary` focus ring.
- Minimum `44px` touch target height for reliable use on tablets, phones, and pit laptops.

### Shared Team 5171 Patterns
- **Data / Telemetry Rows**: Monospace primary identifier on the left, muted metadata line underneath, and a semantic pill status chip on the right.
- **Status Chips**: Full-pill (`9999px`) tonal badges pairing semantic color with concise text — never rely on color alone.
- **Auth / SSO Cards**: Centered `max-width: 28rem` elevated card with Team 5171 Accounts sign-in action.

## 5. Layout Principles

### Grid & Structure
- **Base Unit**: `8px` spacing scale (`0.5rem` item gap, `1rem` section/grid gap, `1.5rem` card padding).
- **Max Width**: `1120px` centered container for standalone/auth views; fluid responsive workspace alongside the left drawer for authenticated apps.
- **Dialogs & Sheets**: `surface-container-high` containers capped at `90dvh` with internal scrolling.

### Responsive Behavior & Touch
- Mobile-first and pit-tablet friendly: generous tap targets, single-column collapse on narrow screens, and automatic light/dark mode support.
- Print stylesheets should hide navigation and chrome (`no-print`) for clean label or report printing.

## 6. Design System Notes for UI Generation

### Language to Use
Describe interfaces as **clean, industrial Material Design 3 engineering tools for FRC Team 5171** using **Space Grotesk** geometric headings, **Inter** body text, and **Roboto Mono** for IDs, match numbers, and telemetry. Emphasize tonal surface layering, crisp `1px` hairline borders, `12px`–`16px` rounded corners, and high-contrast status pills rather than gradients or heavy shadows.

### Color References
- Surface canvas: Pit Neutral Surface (`#f6f6f6`)
- Cards & panels: Elevated Card Surface (`#efefef` / `#e4e4e4`)
- Primary accent: Salem Green (`#2a844a`) with Mint Charge Container (`#a8f5bc`)
- Alternate approved accents: Team 5171 Crimson (`#b3261e`), Pit Cobalt (`#00639b`), Voltage Amber (`#9a5b13`)
- Text: Charcoal Ink (`#1a1c19`) and Muted Moss Slate (`#424942`)
- Error / Alert: Alert Crimson (`#ba1a1a`) on Soft Coral Container (`#ffdad6`)

### Component Prompts
- *"Create an FRC Team 5171 dashboard using Material Design 3 tonal surfaces (#f6f6f6 canvas, #efefef cards), Space Grotesk bold headings, Inter body copy, and Roboto Mono for IDs and metrics. Include Salem Green (#2a844a) primary buttons, a left navigation drawer with a Team 5171 user card, and semantic pill status chips."*
- *"Design a Team 5171 detail modal or bottom sheet with a Space Grotesk title, monospace metadata badges, an activity timeline using Material Symbols Outlined icons, and a clean outlined form with 12px rounded inputs."*

### Incremental Iteration
Preserve the `8px` spacing rhythm, keep button and input corners at `12px`, use Material Symbols Outlined consistently, and ensure every status indicator pairs semantic color with readable text for dim competition pits.
