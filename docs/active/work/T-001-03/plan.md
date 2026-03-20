# Plan — T-001-03: vampire-boyfriend-landing-page

## Implementation Steps

### Step 1: Replace vampire-boyfriend/index.html

This is a single-file replacement. The entire implementation is one atomic step because:
- All CSS is inline (no separate stylesheet to coordinate)
- No other files are modified
- No dependencies between sections — the whole page ships as one unit

**What to write:**
1. HTML document skeleton with meta tags, Google Fonts link, reset.css link
2. Inline `<style>` block with all CSS (base, nav, hero, features, CTA, footer, responsive, keyframes)
3. `<nav>` with back-to-hub link
4. `<section class="hero">` with headline, tagline, decorative divider
5. `<section class="features">` with section heading and 3 feature cards
6. `<section class="cta">` with heading and mock button
7. `<footer>` with back link and brand text

### Step 2: Visual Verification

Verify by opening the file in a browser or using `npx serve .`:
- [ ] Page loads without errors (check console)
- [ ] Google Fonts load (Playfair Display visible in headings)
- [ ] Hero section fills viewport with gradient background
- [ ] Three feature cards display in a row on desktop
- [ ] Feature cards stack on mobile (resize to <768px)
- [ ] CTA button has hover glow effect
- [ ] Back-to-hub link works (navigates to `../`)
- [ ] No JavaScript in the source
- [ ] Color palette is cohesive: blacks, crimsons, gold accents, bone text
- [ ] Typography hierarchy is clear: Playfair for headings, Cormorant for body

### Step 3: Commit

Single commit with the replaced `vampire-boyfriend/index.html`.

## Testing Strategy

Since this is pure HTML/CSS with no JS and no build step, testing is visual:

1. **Structural validation**: The HTML should be valid (no unclosed tags, proper nesting)
2. **Link verification**: `href="../"` back link resolves to hub page
3. **Responsive check**: Page sections reflow correctly at mobile widths
4. **CSS-only check**: View source confirms no `<script>` tags
5. **Reset.css integration**: `../reset.css` loads without 404
6. **Font loading**: Page is usable even if Google Fonts fail (serif fallbacks defined)

## Verification Criteria (maps to acceptance criteria)

| Acceptance Criterion | How to Verify |
|---------------------|---------------|
| Complete, self-contained landing page | Single HTML file with inline CSS, only external dep is reset.css + fonts |
| Dark/gothic/seductive visual identity | Color palette (blacks, crimsons, gold), serif typography, atmospheric gradients |
| Hero section with tagline | `<section class="hero">` with h1 + tagline p |
| Features/selling points section | `<section class="features">` with 3 cards |
| Mock CTA button | `<button>` element in CTA section, styled but non-functional |
| Cohesive typography + color + layout | Consistent palette, two complementary serif fonts, intentional spacing |
| Responsive | `@media (max-width: 768px)` block adjusts layout |
| Pure HTML/CSS | No `<script>` tags, no JS files |
| Back-to-hub link works | `<a href="../">` present in nav and footer |

## Risk Mitigation

- **Google Fonts unavailable**: Fallback stack `Georgia, "Times New Roman", serif` ensures the page is still readable
- **backdrop-filter unsupported**: Feature cards use solid background color as base, blur is enhancement only
- **Large viewport**: `max-width` on content containers prevents text from stretching too wide
