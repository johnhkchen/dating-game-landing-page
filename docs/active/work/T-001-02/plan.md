# Plan — T-001-02: Elf Girlfriend Landing Page

## Implementation Steps

### Step 1: Replace elf-girlfriend/index.html with complete landing page

This is a single atomic change — replace the placeholder file with the full landing page containing all sections, styles, and responsive layout.

**What to write:**
1. HTML `<head>` with Google Fonts link, reset.css link, and full `<style>` block
2. Hero section with heading, tagline, CTA button
3. Features section with three feature cards
4. Footer with back link
5. All CSS including custom properties, animations, hover states, responsive breakpoint

**Verification:**
- Open `elf-girlfriend/index.html` in a browser
- Confirm hero section fills viewport with dark green background and gold text
- Confirm CTA button has pulse glow animation
- Confirm features section shows three cards
- Resize to mobile width — cards should stack, text should scale down
- Click "Back to all concepts" link — should navigate to hub
- View page source — confirm no `<script>` tags
- Validate: no broken links, no missing fonts, no layout overflow

### Step 2: Commit

Stage and commit `elf-girlfriend/index.html` with a descriptive message.

## Testing Strategy

Since this is a static HTML/CSS page with no build step or test framework:

### Visual verification (manual)
- [ ] Page loads without errors (no 404s in network tab)
- [ ] Google Fonts load correctly (Cinzel and Cormorant Garamond render)
- [ ] Hero section: dark background, gold heading, tagline visible, CTA button with glow
- [ ] Features section: three cards, readable text, hover glow effect
- [ ] Footer: back link works, navigates to `../`
- [ ] Mobile responsive: stack layout below 768px, readable text sizes
- [ ] Desktop: three-column feature grid, larger heading

### Structural verification (automated via grep/read)
- [ ] No `<script>` tags in the file
- [ ] File contains `href="../"` (back link)
- [ ] File contains `href="../reset.css"` (reset stylesheet)
- [ ] File contains all three feature cards
- [ ] File contains CTA link/button
- [ ] File is valid HTML (doctype, html, head, body tags present)

### Acceptance criteria mapping
| Criterion | How to verify |
|---|---|
| Self-contained index.html | Single file, only external dep is reset.css and Google Fonts CDN |
| Fantasy/ethereal identity | Dark forest palette, gold accents, serif fonts, glow effects |
| Hero + tagline | `<header class="hero">` with h1 and .tagline |
| Features section | `<section class="features">` with 3 cards |
| Mock CTA | `<a class="cta">` styled as button |
| Cohesive typography/color | CSS custom properties enforce consistency |
| Responsive | Media query at 768px, mobile-first layout |
| No JavaScript | No `<script>` tags |
| Back link | `<a href="../">` in footer |

## Risk Assessment

- **Low risk**: Single file change, no dependencies on other variants, hub already links correctly
- **Google Fonts CDN**: External dependency. If CDN is down, page falls back to generic serif. Acceptable for a brand exploration.
- **No images**: All visuals are CSS-only. This limits the "wow factor" but satisfies the constraint. CSS gradients and glows are well-supported across browsers.
