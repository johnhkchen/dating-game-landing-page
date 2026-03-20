# Structure — T-001-04: Merman Prince Landing Page

## Files Changed

| File | Action | Description |
|------|--------|-------------|
| `merman-prince/index.html` | **Replace** | Replace placeholder with full landing page |

No new files created. No other files modified. The existing placeholder is overwritten in place.

## HTML Structure

```
<!DOCTYPE html>
<html lang="en">
<head>
  - charset, viewport meta
  - <title>Merman Prince — Dating Game</title>
  - Google Fonts: Marcellus (display) + Raleway (body)
  - ../reset.css
  - Embedded <style> block
</head>
<body>
  <nav>
    - Back link to ../
  </nav>
  <main>
    <section class="hero">
      - h1: "Merman Prince" (split with <br>)
      - p.tagline: evocative tagline
      - span.divider: decorative Unicode symbols
    </section>
    <section class="features">
      - div.features-heading: h2 + decorative accent
      - div.features-grid: 3x .feature-card
        Each card: span.icon + h3 + p
    </section>
    <section class="cta">
      - h2: CTA heading
      - button.cta-button: "Dive Deeper"
    </section>
  </main>
  <footer>
    - Back link
    - Brand text
  </footer>
</body>
</html>
```

## CSS Architecture

### Custom Properties (:root)
```
--bg-deep:      #060d15
--bg-mid:       #0a1628
--cyan:         #00e5cc
--cyan-hover:   #33ffe6
--cyan-glow:    rgba(0, 229, 204, 0.3)
--pearl:        #d4e4ed
--sea-mist:     #7a9bb5
--card-bg:      rgba(10, 22, 40, 0.7)
--font-display: 'Marcellus', serif
--font-body:    'Raleway', sans-serif
```

### Sections (top to bottom in CSS)

1. **body** — font-family, background color + layered radial gradients, text color
2. **nav** — absolute positioned, back link styling with hover
3. **hero** — min-height: 100vh, flex centering, h1 with clamp() sizing + text-shadow, tagline, divider
4. **features** — max-width container, heading with accent line, grid (auto-fit, 280px min), cards with backdrop-filter + border + hover effects
5. **cta** — centered, radial gradient background, button with pulse animation
6. **footer** — top border, centered, links + brand text
7. **@keyframes** — `pulse-glow` for CTA button (cyan version)
8. **@media (max-width: 768px)** — reduced padding, adjusted spacing

### Key Differences from Siblings
- Sans-serif body font (Raleway) instead of all-serif
- Cool cyan/navy palette instead of warm gold/green or red/black
- Uses `clamp()` for fluid typography (following vampire pattern)
- Decorative wave-themed Unicode (≋) instead of star symbols (✦)

## Module Boundaries
- Self-contained: all CSS is in the embedded `<style>` tag
- Only external dependency: `../reset.css` and Google Fonts CDN
- No shared CSS with other variants
- No interaction with hub page (hub already links to `merman-prince/`)

## Ordering
Single file replacement — no ordering concerns. The entire index.html is written in one step.
