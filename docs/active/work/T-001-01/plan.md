# Plan: T-001-01 — Project Scaffold and Hub Page

## Implementation Steps

### Step 1: Create `reset.css`
- Create `/reset.css` with minimal CSS normalization
- Contents: box-sizing, margin/padding reset, font rendering, line-height
- ~15-20 lines

**Verify**: File exists, valid CSS syntax.

### Step 2: Create hub page `index.html`
- Create `/index.html` with full hub page
- HTML5 boilerplate: doctype, charset, viewport, title
- Link to `reset.css`
- Inline `<style>` with:
  - System font stack on body
  - Neutral color palette (white cards, light gray background)
  - CSS Grid for card layout with auto-fit responsive behavior
  - Card hover states for interactivity feedback
  - Header and footer styling
- Semantic HTML structure: header, main (card grid), footer
- Three card links to variant directories

**Verify**: Open in browser, cards display in grid, links point to correct paths, responsive behavior works.

### Step 3: Create variant directories and placeholders
- Create directories: `elf-girlfriend/`, `vampire-boyfriend/`, `merman-prince/`
- Create `index.html` in each with:
  - HTML5 boilerplate
  - Link to `../reset.css`
  - Variant name heading, "Coming soon" text, back link to `../`
  - Minimal inline styling

**Verify**: Each placeholder loads, back-link returns to hub, hub links reach each placeholder.

### Step 4: End-to-end navigation test
- Serve with `npx serve .` and verify:
  - Hub page loads at `/`
  - Each card links to the correct variant
  - Each variant's "back" link returns to hub
  - Responsive layout works at mobile and desktop widths
  - No broken links or 404s

## Testing Strategy

This is a static HTML/CSS project with no build step and no JavaScript. Testing is manual/visual:

1. **Link verification**: All 6 navigation paths work (hub→variant × 3, variant→hub × 3)
2. **Visual check**: Hub cards render in a grid, neutral styling, no brand bias
3. **Responsive check**: Layout stacks on narrow viewport
4. **Valid HTML**: No unclosed tags, proper doctype, charset, viewport meta

No unit tests or integration tests apply — this is static markup. Verification is via serving and inspecting.

## Commit Strategy

Single atomic commit containing all 5 files (`reset.css`, `index.html`, and 3 placeholder pages). The changes are small and interdependent — there's no value in splitting them.
