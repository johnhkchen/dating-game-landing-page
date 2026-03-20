# Research — T-001-03: vampire-boyfriend-landing-page

## Codebase Overview

This project is a static HTML/CSS site deployed to Cloudflare Pages. No build step, no JavaScript. Each brand variant lives in its own directory with a self-contained `index.html`.

## Existing Files

### Root
- `index.html` — Hub page with card grid linking to all three variants (elf-girlfriend, vampire-boyfriend, merman-prince). Uses system font stack, light grey background, minimal card design.
- `reset.css` — Shared reset: box-sizing border-box, zero margin/padding, 100vh min-height, line-height 1.5, antialiased text, responsive images.

### vampire-boyfriend/
- `index.html` — **Placeholder only.** 33 lines. Shows "Vampire Boyfriend / Coming soon / Back to hub". Uses system fonts, centered flexbox layout, light background. No brand identity applied yet.

### Sibling Variants (for pattern reference)
- `elf-girlfriend/index.html` — Also placeholder, identical structure to vampire-boyfriend placeholder.
- `merman-prince/index.html` — Also placeholder, identical structure.

## Patterns and Conventions

1. **Self-contained variants**: Each variant directory has its own `index.html` with all CSS inlined in a `<style>` tag. No external CSS files per variant.
2. **Shared reset**: All pages link to `../reset.css` from subdirectories.
3. **Back link**: Each variant includes `<a href="../">← Back to hub</a>`.
4. **No JavaScript**: Acceptance criteria explicitly forbid JS. CSS-only hover states are allowed.
5. **Responsive**: Must look reasonable on both mobile and desktop.
6. **Google Fonts**: Not currently used by any page, but available via `<link>` tag since there's no CSP restriction visible.

## Required Sections (from Acceptance Criteria)

1. **Hero section** with tagline
2. **Features/selling points section**
3. **Mock CTA button**
4. **Back-to-hub link**

## Brand Direction (from ticket + hub description)

- Dark/gothic/seductive
- Deep reds and blacks
- Dramatic typography
- Moody atmosphere
- Cohesive and intentional palette + type + layout

## Constraints

- Pure HTML + CSS, no JS
- Single `index.html` file (following existing pattern of inline styles)
- Must reference `../reset.css`
- No build tools, no frameworks
- No external images required (CSS gradients, shapes, and unicode/HTML entities can create atmosphere)
- The page replaces the current placeholder entirely

## Assumptions

- Google Fonts can be loaded via `<link>` tag (no CSP or build restrictions observed)
- CSS animations and transitions are acceptable (they're not JS)
- The page should feel like a real landing page, not a wireframe — this is a brand exploration
- No actual game functionality or real links needed — CTA is mock only

## Dependencies

- T-001-01 is listed as a dependency (likely the hub page setup), which appears complete since `index.html` hub and directory structure exist
- `reset.css` must remain unchanged

## Risks

- Without images, the gothic atmosphere relies entirely on color, typography, gradients, and CSS effects. This puts more weight on the CSS craft.
- Overly heavy CSS animations could hurt mobile performance, should keep them subtle.
