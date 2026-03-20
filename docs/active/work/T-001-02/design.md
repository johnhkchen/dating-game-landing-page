# Design — T-001-02: Elf Girlfriend Landing Page

## Design Goal

Create a landing page that immediately communicates "fantasy elf romance" through color, typography, and CSS-driven visual effects. The page must feel distinctly different from the hub's neutral aesthetic while remaining cohesive internally.

## Option A: Enchanted Forest Theme (Chosen)

Deep greens and golds on a dark forest background with elegant serif typography. CSS gradients and glows simulate magical lighting. Warm and inviting, leaning romantic rather than high-fantasy.

- **Background**: Dark forest green (#0a1a0f) with radial gradient "light clearings"
- **Primary accent**: Gold/amber (#d4a847) for headings, CTA, and decorative elements
- **Secondary**: Soft sage (#8fbc8f) for body text highlights, feature icons
- **Text**: Ivory/cream (#f5f0e8) for readability on dark background
- **Typography**: Cinzel (display/headings) + Cormorant Garamond (body) from Google Fonts — both are free, elegant serifs that evoke classical fantasy
- **Effects**: CSS box-shadow glows in gold, subtle text-shadow on headings, radial gradient "light beams"

### Why this works
- Dark backgrounds with warm light accents create instant atmosphere without images
- Serif fonts read as "fantasy/historical" vs the hub's modern sans-serif
- Gold + green is a strong, recognizable fantasy palette (elvish, nature, magic)
- All achievable with CSS gradients, shadows, and pseudo-elements

## Option B: Ethereal Light Theme (Rejected)

Light lavender/cream background with pastel greens and floral accents. Airy, soft, and delicate.

### Why rejected
- Too subtle — could read as a wellness/spa site rather than a dating game
- Less visual contrast with the hub page's light gray aesthetic
- Harder to create "wow factor" without images on a light background
- The dark-to-light transition when navigating from hub creates a more dramatic reveal

## Option C: Illustrated Border Theme (Rejected)

Use CSS art (pseudo-elements, clip-paths) to create vine/leaf borders framing the content on a neutral background.

### Why rejected
- CSS art is brittle and hard to make responsive
- Heavy use of pseudo-elements and absolute positioning creates maintenance burden
- Risk of looking crude without careful tuning — diminishing returns on CSS-only illustrations
- Better to invest CSS complexity in lighting/glow effects that scale well

## Page Sections

### 1. Hero Section
- Full viewport height, centered content
- Large decorative heading: "Find Your Elf Girlfriend"
- Tagline beneath: "Where enchantment meets romance"
- Gold CTA button: "Begin Your Quest"
- Subtle CSS glow animation on the CTA (pulse)
- Decorative separator (CSS-drawn leaf/diamond motif)

### 2. Features Section
- Three feature cards in a row (stacks on mobile)
- Each card: unicode icon/emoji, heading, short description
- Cards have subtle border glow on hover
- Features themed around the fantasy dating concept:
  - "Enchanted Connections" — magical matchmaking
  - "Moonlit Adventures" — fantasy date scenarios
  - "Eternal Bonds" — relationship depth

### 3. Footer
- Simple text footer with back-to-hub link
- Muted colors, minimal

## Typography Scale

- Hero heading: Cinzel, 3rem desktop / 2rem mobile, gold, letter-spacing 0.08em
- Tagline: Cormorant Garamond, 1.25rem, italic, cream
- Section headings: Cinzel, 1.5rem, gold
- Body/card text: Cormorant Garamond, 1.1rem, cream
- CTA button: Cinzel, 1rem, uppercase, letter-spacing 0.15em

## Color Palette (Final)

| Role | Color | Hex |
|---|---|---|
| Background (deep) | Dark forest | #0a1a0f |
| Background (lighter) | Forest mid | #0f2818 |
| Primary accent | Warm gold | #d4a847 |
| Gold hover | Bright gold | #e8c36a |
| Text primary | Warm ivory | #f5f0e8 |
| Text muted | Sage | #8fbc8f |
| Card background | Dark translucent | rgba(15,40,24,0.6) |
| Glow color | Gold glow | rgba(212,168,71,0.3) |

## Responsive Strategy

- Mobile-first CSS with a single breakpoint at 768px
- Hero: reduce heading size, increase padding
- Features: single column stack below 768px, three columns above
- CTA button: full width on mobile, auto width on desktop

## CSS Techniques

- `radial-gradient` on body for ambient light effect
- `box-shadow` with gold rgba for glow effects
- `text-shadow` on headings for subtle luminance
- `@keyframes` for CTA pulse animation (CSS only, no JS)
- `::before` / `::after` pseudo-elements for decorative separators
- Google Fonts loaded via `<link>` in `<head>`
