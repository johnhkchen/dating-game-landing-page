# Structure: T-001-01 — Project Scaffold and Hub Page

## Files Created

### `reset.css` (root)
- Minimal CSS reset/normalize (~20 lines)
- Contents: box-sizing border-box, margin/padding zero on body, smooth font rendering
- Referenced by hub page; available for variant pages to use optionally

### `index.html` (root — hub page)
- HTML5 document with viewport meta, charset, title
- `<link>` to `reset.css`
- Inline `<style>` block for hub-specific styling
- Structure:
  - `<header>` — page title ("Dating Game — Brand Explorations")
  - `<main>` — card grid with three `<a>` cards
  - `<footer>` — minimal footer
- Each card contains:
  - Variant name (`<h2>`)
  - One-line description (`<p>`)
  - Visual indicator it's clickable (arrow or "View" text)
- Card links: `href="elf-girlfriend/"`, `href="vampire-boyfriend/"`, `href="merman-prince/"`

### `elf-girlfriend/index.html`
- HTML5 document with viewport meta, charset
- Title: "Elf Girlfriend — Coming Soon"
- Optional `<link>` to `../reset.css`
- Inline minimal styling
- Content: `<h1>` with variant name, `<p>` "Coming soon", `<a href="../">` back to hub

### `vampire-boyfriend/index.html`
- Same structure as elf-girlfriend placeholder
- Title: "Vampire Boyfriend — Coming Soon"

### `merman-prince/index.html`
- Same structure as elf-girlfriend placeholder
- Title: "Merman Prince — Coming Soon"

## Files Modified

None — greenfield project.

## Files Deleted

None.

## Directory Structure After Implementation

```
/
├── reset.css
├── index.html                    # Hub page
├── elf-girlfriend/
│   └── index.html                # Placeholder
├── vampire-boyfriend/
│   └── index.html                # Placeholder
└── merman-prince/
    └── index.html                # Placeholder
```

## Module Boundaries

- **Hub page**: Self-contained except for `reset.css` reference. All styling inline.
- **Variant placeholders**: Self-contained. Reference `../reset.css` but will be fully replaced by variant tickets. Variant teams own everything inside their directory.
- **`reset.css`**: Shared utility. Must remain minimal and stable. Should not contain any design opinions — only normalization.

## Ordering

No ordering constraints — all files are independent and can be created in any order. However, logical creation order is:
1. `reset.css` (shared dependency)
2. `index.html` (hub page)
3. Variant placeholders (any order)

## Responsive Behavior

Hub page CSS grid:
- Desktop (>768px): 3-column card layout
- Tablet/mobile (<=768px): single column, cards stack vertically
- Achieved via `grid-template-columns: repeat(auto-fit, minmax(280px, 1fr))`
