# Plan — T-001-04: Merman Prince Landing Page

## Implementation Steps

### Step 1: Write the complete merman-prince/index.html
Replace the placeholder with the full landing page. This is a single atomic step since it's one file.

**Contents:**
1. HTML `<head>` with meta tags, title, Google Fonts links (Marcellus + Raleway), reset.css link
2. Embedded `<style>` block with:
   - CSS custom properties for the oceanic theme
   - Body styles with layered radial gradients (deep cyan light pools)
   - Nav styles (absolute positioned back link)
   - Hero section (full viewport, flex centered, h1 with clamp + cyan text-shadow, italic tagline, decorative divider)
   - Features section (heading, 3-column grid, cards with glassmorphism + cyan border glow on hover)
   - CTA section (heading + button with pulse-glow animation)
   - Footer (border-top, back link, brand text)
   - Keyframes for pulse-glow animation
   - Mobile responsive breakpoint at 768px
3. HTML body with:
   - `<nav>` with back link
   - Hero: "Merman Prince" title, tagline, wave divider
   - Features: 3 cards (ocean-themed romance features)
   - CTA: "Dive Deeper" button
   - Footer: back link + brand

### Step 2: Verify against acceptance criteria
Walk through each criterion:
- [x] `merman-prince/index.html` is complete and self-contained
- [x] Visual identity is oceanic/mysterious (deep navy, bioluminescent cyan, water motifs)
- [x] Hero with tagline, features section, mock CTA button
- [x] Typography + color palette + layout are cohesive
- [x] Responsive (mobile/desktop via 768px breakpoint)
- [x] Pure HTML/CSS only
- [x] Back link to hub works (`../`)

## Testing Strategy
- **Visual verification:** Open in browser, check desktop and mobile (resize or dev tools)
- **Link check:** Confirm `../` back link navigates to hub
- **Responsiveness:** Verify layout at <768px and >768px breakpoints
- **No JS:** Confirm no `<script>` tags or JS event handlers
- **Cross-reference:** Compare structure against elf-girlfriend and vampire-boyfriend for consistency
- **Google Fonts:** Confirm fonts load (requires network access)

## Risks
- **Font loading:** If Google Fonts CDN is unavailable, fallback fonts (serif/sans-serif) will display. This is acceptable — same risk as the other two variants.
- **Backdrop-filter support:** Not supported in all browsers. Graceful degradation — cards still display with solid background.

## Commit Plan
Single commit after the file is written: "Add merman prince landing page with oceanic/bioluminescent brand identity"
