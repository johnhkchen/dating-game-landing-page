# Research — T-001-04: Merman Prince Landing Page

## Current State

### Repository Structure
```
index.html              # Hub page — card grid linking to 3 variants
reset.css               # Shared CSS reset (box-sizing, margin, line-height)
elf-girlfriend/
  index.html            # Complete landing page (~268 lines, inline CSS)
vampire-boyfriend/
  index.html            # Complete landing page (~300 lines, inline CSS)
merman-prince/
  index.html            # Placeholder — "Coming Soon" (~32 lines)
```

### Tech Constraints
- Pure HTML + CSS, no JavaScript, no build step
- Deployed to Cloudflare Pages from repo root
- Each variant is self-contained: single `index.html` with embedded `<style>`
- Shared `../reset.css` referenced via relative path
- Google Fonts loaded via `<link>` in `<head>`

### Established Patterns (from elf-girlfriend and vampire-boyfriend)

#### Page Sections
Both variants follow the same section order:
1. **Nav/Back link** — link to hub (`../`)
2. **Hero** — full viewport height, centered text, tagline, decorative dividers
3. **Features** — heading + 3-card grid with icon/title/description
4. **CTA** — call-to-action section with button (elf puts CTA in hero instead)
5. **Footer** — back link + brand text, top border

#### CSS Architecture
- CSS custom properties (`:root` vars) for theming
- Google Fonts: 2 families each (display + body)
- Layered radial gradients on body/hero for atmosphere
- Glassmorphism on cards (backdrop-filter, semi-transparent bg, border)
- Pulsing glow keyframe animation on CTA button
- Hover: border-color change, translateY lift, shadow increase
- Responsive: mobile-first or desktop-first with 768px breakpoint
- `clamp()` for fluid typography (vampire uses this; elf uses media queries)
- Decorative Unicode symbols (✦, ◆, ✧) as section dividers

#### Typography Pattern
- Display font: serif, used for h1/h2/h3 and CTA buttons
- Body font: serif, used for paragraph text and navigation
- Letter-spacing on headings (0.03em–0.06em)
- Text-shadow with theme-color glow on main headings

#### Color Pattern
- Dark background (near-black base)
- Light text color for contrast
- Primary accent color (gold for elf, deep-red for vampire)
- Secondary muted color for body text / secondary elements
- Accent used for: headings, borders, glows, CTA, icons, dividers

### Hub Page Reference
The hub already describes Merman Prince as: "Oceanic and mysterious — deep blues and teals, bioluminescent accents, flowing water."

### Existing Merman Placeholder
`merman-prince/index.html` is a minimal placeholder (32 lines). It will be completely replaced.

## Boundaries and Constraints

- Must stay pure HTML/CSS — no JS allowed
- Responsive required (mobile + desktop)
- Must include: hero with tagline, features section, mock CTA button
- Must link back to hub
- No images or external assets beyond Google Fonts and reset.css
- Design must feel distinct from elf (gold/green forest) and vampire (red/black gothic)

## Key Assumptions
- The merman-prince directory already exists; we replace index.html in place
- No additional files needed beyond the single index.html
- Bioluminescent aesthetic can be achieved with CSS glow effects and gradients
- The page should follow the same structural pattern as siblings for consistency
- Unicode symbols or CSS-only decorative elements replace imagery
