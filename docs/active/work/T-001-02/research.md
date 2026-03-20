# Research — T-001-02: Elf Girlfriend Landing Page

## Project Overview

This is a static HTML/CSS landing page project deployed to Cloudflare Pages. No build step, no JavaScript. Each brand variant lives in its own directory with a self-contained `index.html`.

## Existing Codebase Structure

```
index.html                  # Hub page — links to all 3 variants
reset.css                   # Shared CSS reset (box-sizing, margin/padding, img)
elf-girlfriend/index.html   # Placeholder ("Coming soon")
vampire-boyfriend/index.html # Placeholder ("Coming soon")
merman-prince/index.html    # Placeholder ("Coming soon")
```

## Hub Page (index.html)

- Uses system font stack (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`)
- Card-based grid layout linking to each variant
- Elf Girlfriend card description: "Fantasy and ethereal — enchanted forests, soft glowing light, elvish elegance"
- Light gray background (#f0f0f0), minimal aesthetic
- CSS-only hover states on cards (shadow lift)
- All styles are inline `<style>` blocks — no external CSS per variant

## Current Elf Girlfriend Page (elf-girlfriend/index.html)

- Bare placeholder: heading, "Coming soon" text, back link
- References `../reset.css`
- Inline styles only
- No brand identity, no sections, no content
- Back link uses `../` relative path

## Shared Reset (reset.css)

- Standard box-sizing reset
- Body min-height: 100vh, line-height: 1.5, font smoothing
- Image/SVG responsive defaults
- 26 lines — minimal and non-opinionated

## Patterns and Conventions

1. **Self-contained variants**: Each variant directory owns its HTML and styles. No shared component library.
2. **Inline styles**: All pages use `<style>` blocks in `<head>`, not external CSS files per page.
3. **Shared reset only**: The only cross-variant dependency is `../reset.css`.
4. **No JS**: Acceptance criteria explicitly forbids JavaScript.
5. **Relative linking**: Back links use `../` to return to hub.
6. **System fonts**: Hub uses system font stack; variants are free to diverge.

## Acceptance Criteria Analysis

| Criterion | Constraint |
|---|---|
| Self-contained `elf-girlfriend/index.html` | Single file, inline styles, only `../reset.css` external |
| Fantasy/ethereal visual identity | Color palette, typography, imagery via CSS (gradients, shadows, shapes) |
| Hero section with tagline | Top fold, prominent heading + subtext |
| Features/selling points section | 3-4 feature cards or list items |
| Mock CTA button | Styled `<a>` or `<button>`, no JS behavior needed |
| Cohesive typography and color | Consistent use of chosen palette throughout |
| Responsive (mobile + desktop) | Media queries or fluid layout |
| Pure HTML/CSS | No `<script>` tags |
| Back link to hub | `<a href="../">` pattern |

## Constraints and Boundaries

- **No images/assets**: No image pipeline exists. All visuals must come from CSS (gradients, box-shadows, pseudo-elements, unicode/emoji decorations).
- **No Google Fonts link**: Could use Google Fonts via `<link>` — this is HTML, not JS. The hub uses system fonts, but variants can diverge. Google Fonts is a reasonable choice for a fantasy serif.
- **No build tooling**: No Sass, PostCSS, or bundler. Raw CSS only.
- **File scope**: Only `elf-girlfriend/index.html` should be created/modified. The hub page already links to it correctly.

## Fantasy/Ethereal Design Research

Key visual attributes for fantasy elf aesthetics:
- **Colors**: Deep forest greens, gold/amber accents, soft lavender/lilac, warm ivory/cream backgrounds
- **Typography**: Elegant serifs or decorative display fonts (e.g., Cinzel, Cormorant Garamond, Playfair Display)
- **Textures**: Soft glows, subtle gradients, light ray effects via CSS
- **Shapes**: Organic curves, leaf/vine motifs achievable with CSS borders and pseudo-elements
- **Atmosphere**: Warm, inviting, mystical — not dark fantasy

## Dependencies

- T-001-01 (hub page) is listed as a dependency and is complete — the hub page exists and already links to `elf-girlfriend/`.
- No other tickets depend on or conflict with this work.
