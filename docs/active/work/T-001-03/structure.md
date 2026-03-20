# Structure — T-001-03: vampire-boyfriend-landing-page

## Files Modified

### `vampire-boyfriend/index.html` (REPLACE)
The existing placeholder is completely replaced with the full landing page. No new files are created — the entire page (HTML + CSS) lives in this single file, following the established variant pattern.

## No Files Created or Deleted
- No new CSS files (inline `<style>` per convention)
- No new directories
- No changes to `reset.css`, `index.html` hub, or sibling variants

## HTML Document Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <!-- Meta: charset, viewport -->
  <!-- Title: "Vampire Boyfriend — Dating Game" -->
  <!-- Google Fonts: Playfair Display (700,900), Cormorant Garant (400,500,600) -->
  <!-- Stylesheet: ../reset.css -->
  <!-- Inline <style>: all page CSS -->
</head>
<body>
  <nav>             <!-- Back-to-hub link, minimal top bar -->
  <main>
    <section.hero>     <!-- Hero: headline, tagline, decorative divider -->
    <section.features> <!-- 3 feature cards in a grid -->
    <section.cta>      <!-- CTA text + mock button -->
  </main>
  <footer>          <!-- Back link + brand text -->
</body>
</html>
```

## CSS Architecture (all in single `<style>` block)

### Base Styles (~15 lines)
- `body`: background color, font-family (Cormorant Garant), color (pale bone)
- Link defaults

### Nav (~10 lines)
- Fixed or static top bar, transparent background
- Back-to-hub link styled in muted text, hover brightens

### Hero Section (~35 lines)
- Full viewport height (`100vh`), flexbox centered
- Layered background: radial gradient (moonlight spot) over linear gradient (black to dark crimson)
- `h1`: Playfair Display, `clamp(2.5rem, 6vw, 5rem)`, letter-spacing, crimson text-shadow
- Tagline `p`: Cormorant Garant, larger size, muted color
- Decorative divider: styled `<span>` or `<hr>` with gold color

### Features Section (~40 lines)
- Max-width container, centered
- CSS Grid: `repeat(auto-fit, minmax(280px, 1fr))`
- Section heading: Playfair Display, centered, gold decorative elements
- Feature cards:
  - Background: `rgba(26, 16, 21, 0.7)` with `backdrop-filter: blur(10px)`
  - Border: thin, semi-transparent crimson
  - Border-radius: `8px`
  - Padding: `2rem`
  - Hover: border brightens, subtle translateY lift
  - Each card has: icon/symbol (unicode), title (`h3`), description (`p`)

### CTA Section (~25 lines)
- Centered text block
- Heading: Playfair Display
- Button:
  - Background: blood crimson `#8b0000`
  - Border: 1px gold
  - Color: pale bone
  - Padding: `1rem 2.5rem`
  - Letter-spacing: `0.1em`, text-transform: uppercase
  - Hover: box-shadow crimson glow, background brightens
  - CSS animation: subtle pulsing glow (`@keyframes`)
  - `cursor: pointer` (it's a mock button, not an actual link)

### Footer (~10 lines)
- Centered, muted text
- Back-to-hub link repeated
- Border-top: thin crimson divider

### Responsive (~20 lines)
- `@media (max-width: 768px)`:
  - Hero heading: smaller clamp range
  - Features: single column
  - CTA padding reduced
  - General padding adjustments

### Keyframes (~8 lines)
- `@keyframes pulse-glow`: subtle box-shadow animation for CTA button

## Content Inventory

### Hero
- Headline: "Vampire Boyfriend"
- Tagline: "Some loves are eternal. Are you ready to surrender to the night?"
- Divider: ✦ character in gold

### Features (3 cards)
1. **Midnight Encounters** — "Stolen glances across candlelit ballrooms. Every encounter pulls you deeper into his world."
2. **Forbidden Romance** — "A love that defies the living and the undead. The danger only makes the passion burn brighter."
3. **Eternal Devotion** — "When he says forever, he means it. Centuries of devotion, and every moment is yours."

### CTA
- Heading: "Your Dark Romance Awaits"
- Button text: "Begin the Night"

### Footer
- "← Back to all explorations"
- "Vampire Boyfriend — A Dating Game Experience"

## Ordering

Single atomic change: replace the entire contents of `vampire-boyfriend/index.html`. No sequential dependencies since it's one file.
