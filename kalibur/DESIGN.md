# Kalibur: design system

A performance-agency look modelled closely on wpromote.com's layout language, with Kalibur's own copy, mark and graphics. No logos, text, photos or artwork from that site are used.

## Colour
| Token | Value | Use |
|---|---|---|
| black / white | `#000` / `#fff` | Hero, nav, stats panel, step cards / page ground |
| grey | `#f0f0f0` (dark: `#161616`) | Content sections |
| grad | `#e6007e → #f15a29` | Primary buttons, nav underline, table header |
| uline | `#009245 → #00aeef` | 3px underline on text links |
| cyan | `#00aeef` | Announcement bar, focus ring |
| dot pairs | plum/pink, navy/cyan, leaf/green | Icons for three-up columns |
| panels | green `#0a4d3a → #06743a`, magenta `#6e0040 → #c1007a` | Offset feature panels and booking panel |

## Type
- Headings: **Rubik** 700, uppercase, negative tracking. h1 `clamp(50px, 8vw, 116px)`, h2 `clamp(30px, 3.2vw, 40px)`.
- Body: **Barlow** 400, 17px / 1.6. Big statistics use Barlow 300.
- Section labels: Rubik 700, 14px, uppercase, no extra tracking.

## Components
- Gradient button with a chevron; white button on coloured panels; outlined button.
- Text link with a green-to-blue underline and a chevron.
- Offset feature: full-bleed gradient panel from the left edge, with a card (call log or audit form) overlapping its top-right corner.
- Arrow tiles: two-tone diagonal arrow icon, bold title with chevron, short description.
- Inset black stats panel: light-weight numerals with a coloured plus mark.
- Black step cards with flat geometric colour blocks at the foot.
- White footer with large bold links and chevrons.

## Rules
- The free audit is the main action on every page; the booking panel and form sit at the foot of every page.
- Results and clients come only from the content data; nothing invented.
- Square corners. Nothing animates on its own. Targets ≥ 44px, inputs 17px, visible focus, no sideways scroll from 360px, reduced motion respected, light and dark modes.
