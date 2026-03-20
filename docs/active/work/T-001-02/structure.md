# Structure — T-001-02: Elf Girlfriend Landing Page

## Files Changed

### Modified: `elf-girlfriend/index.html`
Replace the current placeholder with the full landing page. This is the only file that changes.

No new files created. No files deleted. The hub page (`index.html`) already links to this path correctly.

## HTML Structure

```
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Elf Girlfriend — Fantasy Dating</title>
  <link rel="stylesheet" href="../reset.css">
  <link href="[Google Fonts: Cinzel + Cormorant Garamond]" rel="stylesheet">
  <style>
    /* All styles inline, organized by section */
  </style>
</head>
<body>
  <header class="hero">
    <!-- Decorative element (pseudo-element via CSS) -->
    <h1>Find Your Elf Girlfriend</h1>
    <p class="tagline">Where enchantment meets romance</p>
    <a href="#features" class="cta">Begin Your Quest</a>
  </header>

  <main>
    <section id="features" class="features">
      <h2 class="section-title">Why Choose Enchantment?</h2>
      <div class="feature-grid">
        <div class="feature-card">
          <span class="feature-icon">icon</span>
          <h3>Enchanted Connections</h3>
          <p>description</p>
        </div>
        <!-- 2 more feature cards -->
      </div>
    </section>
  </main>

  <footer>
    <a href="../">&larr; Back to all concepts</a>
    <p>Dating Game — Elf Girlfriend Concept</p>
  </footer>
</body>
</html>
```

## CSS Organization (within `<style>` block)

Order of CSS rules within the single `<style>` block:

1. **Custom properties** — `:root` block defining all colors, fonts, spacing
2. **Base styles** — body background, default typography
3. **Keyframe animations** — CTA glow pulse
4. **Hero section** — full-height layout, heading, tagline, CTA button
5. **Decorative separator** — `::after` pseudo-element between hero and features
6. **Features section** — grid layout, card styles, hover states
7. **Footer** — back link, muted text
8. **Media query (768px+)** — desktop overrides for hero sizing, feature grid columns

## Component Boundaries

### Hero (`<header class="hero">`)
- Covers full viewport height (`min-height: 100vh`)
- Centered flexbox layout
- Contains: h1, tagline paragraph, CTA link
- Background: body-level radial gradient (no separate hero background needed)
- CTA is an `<a>` tag styled as a button (no form, no JS)

### Features (`<section class="features">`)
- Three cards in a CSS grid
- Each card: icon (unicode/emoji in a `<span>`), `<h3>` heading, `<p>` description
- Cards have translucent dark background with gold border glow on hover
- Grid: 1 column mobile, 3 columns desktop

### Footer (`<footer>`)
- Back link to hub (`../`)
- Copyright/concept text
- Minimal, stays out of the way

## CSS Custom Properties

```css
:root {
  --bg-deep: #0a1a0f;
  --bg-mid: #0f2818;
  --gold: #d4a847;
  --gold-hover: #e8c36a;
  --gold-glow: rgba(212, 168, 71, 0.3);
  --ivory: #f5f0e8;
  --sage: #8fbc8f;
  --card-bg: rgba(15, 40, 24, 0.6);
  --font-display: 'Cinzel', serif;
  --font-body: 'Cormorant Garamond', serif;
}
```

## Responsive Breakpoints

Single breakpoint: `@media (min-width: 768px)`

| Element | Mobile (<768px) | Desktop (768px+) |
|---|---|---|
| Hero h1 | 2rem | 3.5rem |
| Hero tagline | 1.1rem | 1.35rem |
| Feature grid | 1 column | 3 columns |
| CTA button | full width (max-width: 320px) | auto width, min-width: 240px |
| Section padding | 1.5rem | 3rem |

## Ordering

This is a single-file change. No ordering concerns. The placeholder content is fully replaced.

## Dependencies

- `../reset.css` — already exists, no changes needed
- Google Fonts CDN — loaded via `<link>` tag, no local files needed
- Hub page link — already points to `elf-girlfriend/`, no changes needed
