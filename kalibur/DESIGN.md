# Kalibur: design system

Neo-brutalist agency site. Inspired by black, poster-sized heroes (Wpromote, Seer), flat full-bleed colour bands (Bald), and big type bands (Fox, Digitas). No reference site's assets, logos or copy are used.

## Colour
| Token | Value | Use |
|---|---|---|
| ink / bg | `#000` / `#fff` (swap in dark mode) | Text, borders, surfaces |
| pink | `#ff2a7a` | Primary CTA, capability band, closing band, offset shadow on the form. **Always black text on pink.** |
| cobalt | `#1f44ff` | Services band, Business audit header, call-log header. White text on cobalt. In dark mode, cobalt text becomes pink for contrast. |
| muted | `#4a4a4a` light / `#b8b8b8` dark, `#ccc` on black bands | Secondary copy |
| soft | `#f2f2f2` / `#161616` | Answer panels, hover |

Pure black and white only: no tinted near-blacks, no gradients.

## Type
- Display: **Barlow Condensed** 800, uppercase, line-height 0.86–0.92. h1 `clamp(56px, 9vw, 144px)`.
- Body: **Barlow** 400–700, 18px / 1.55.
- Labels, nav, buttons: Barlow Condensed 700–800 uppercase, 18–22px. No letter-spaced caps eyebrows.

## Shape
- Square corners everywhere.
- Borders: 4px structural, 2px inner dividers. Inside coloured bands the border colour follows that band's ink.
- Hard offset shadows (6px buttons, 10–12px cards and the form). Buttons press into their shadow on hover and active.
- 8px spacing rhythm; section padding `clamp(64px, 9vw, 128px)`.

## Rules
- Every page leads to the free audit: the form sits in the home hero and at the foot of every other page.
- Results, clients and figures come only from the content file; nothing invented.
- Nothing scrolls or animates on its own. Hover and focus states are instant.
- Targets ≥ 44px, inputs 17px, 4px pink focus ring, no horizontal scroll from 360px up, reduced-motion respected.
