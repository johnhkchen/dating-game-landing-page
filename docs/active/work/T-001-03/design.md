# Design — T-001-03: vampire-boyfriend-landing-page

## Design Goal

Create a dark, gothic, seductive landing page that feels like an invitation into a vampire romance. The page should evoke mood through color, typography, and atmosphere — no images, no JS.

## Approach Options

### Option A: Minimal Dark Elegance
- Black background, single accent color (crimson)
- Large serif typography, generous whitespace
- Subtle CSS gradients for depth
- Clean sections with simple dividers
- **Pro**: Easy to execute, clean, professional
- **Con**: Might feel too corporate, not enough "gothic romance" energy

### Option B: Atmospheric Gothic Romance (CHOSEN)
- Deep black-to-dark-red gradient backgrounds
- Dramatic serif headings (Playfair Display) paired with elegant body text (Cormorant Garant)
- CSS-created atmospheric effects: radial gradient "moonlight", subtle text-shadow glows
- Blood-red accent color with gold secondary accent for luxury feel
- Decorative dividers using CSS/unicode
- Card-like feature blocks with dark glass-morphism effect
- **Pro**: Strong brand identity, immersive, memorable
- **Con**: More CSS to write, needs careful restraint to avoid kitsch

### Option C: Maximalist Gothic
- Heavy textures via CSS patterns, multiple overlapping gradients
- Animated blood drip effects, pulsing elements
- Multiple decorative borders and ornamental CSS
- **Pro**: Very dramatic, attention-grabbing
- **Con**: Likely crosses into tacky territory, heavy on mobile, harder to maintain

## Decision: Option B — Atmospheric Gothic Romance

Option B strikes the right balance between immersive atmosphere and tasteful restraint. It delivers the "dark/gothic/seductive" brief without veering into Halloween costume territory. The typography choices (Playfair Display + Cormorant Garant) bring genuine elegance, and CSS gradients can create surprising depth without images.

## Color Palette

| Role        | Color                  | Hex       |
|-------------|------------------------|-----------|
| Background  | Near-black             | `#0a0a0a` |
| Surface     | Dark charcoal          | `#1a1015` |
| Primary     | Blood crimson          | `#8b0000` |
| Accent      | Rich crimson           | `#c41e3a` |
| Gold accent | Antique gold           | `#c9a84c` |
| Text        | Pale bone              | `#e8e0d8` |
| Muted text  | Dusty rose grey        | `#9a8a8a` |

## Typography

- **Headings**: Playfair Display (Google Fonts) — dramatic serif with high contrast strokes
- **Body/subheadings**: Cormorant Garant (Google Fonts) — elegant, refined serif
- **Fallbacks**: Georgia, Times New Roman, serif

## Layout Structure

```
┌─────────────────────────────────────────┐
│  Nav bar: back link (left), title hint  │
├─────────────────────────────────────────┤
│                                         │
│            HERO SECTION                 │
│   Atmospheric gradient background       │
│   Large dramatic headline               │
│   Seductive tagline                     │
│   Decorative divider                    │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│         FEATURES SECTION                │
│   3 selling-point cards in a row        │
│   (stack on mobile)                     │
│   Dark glass-morphism card style        │
│                                         │
├─────────────────────────────────────────┤
│                                         │
│           CTA SECTION                   │
│   Compelling text + mock CTA button     │
│   Button: crimson with gold border      │
│   Hover: glow effect                    │
│                                         │
├─────────────────────────────────────────┤
│  Footer: back link + attribution        │
└─────────────────────────────────────────┘
```

## Atmospheric CSS Effects

1. **Hero background**: Radial gradient creating a moonlight/spotlight effect from above, layered over dark-to-crimson linear gradient
2. **Text glow**: Subtle crimson text-shadow on the main heading
3. **Feature cards**: `backdrop-filter: blur` with semi-transparent dark backgrounds (graceful degradation if not supported)
4. **CTA button**: Crimson background, gold border, box-shadow glow on hover
5. **Decorative dividers**: Unicode characters (⸻ or ✦) styled with gold color
6. **Subtle pulse**: CSS `@keyframes` on CTA button for gentle glow pulse (CSS animation, not JS)

## Responsive Strategy

- Desktop: 3-column feature grid, generous padding, large type
- Tablet: 2-column or flexible grid
- Mobile: Single column, reduced font sizes, tighter padding
- Breakpoint: single `@media (max-width: 768px)` block

## Rejected Alternatives

- **JS-based particle effects**: Violates no-JS constraint
- **External images**: Not needed, would complicate deployment and slow loading
- **CSS custom properties**: Would be cleaner but adds complexity for a single-page scope; inline values are fine here
- **Separate CSS file**: Breaks the established pattern of inline `<style>` per variant

## Content Direction

- Hero tagline: Something like "Surrender to the Night" or "Some Loves Are Eternal"
- Features: Romance-themed selling points (e.g., "Midnight Encounters", "Forbidden Romance", "Eternal Devotion")
- CTA: "Begin Your Dark Romance" or similar
- Tone: Seductive, mysterious, slightly dramatic — not campy
