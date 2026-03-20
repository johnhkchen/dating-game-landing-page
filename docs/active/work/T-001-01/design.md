# Design: T-001-01 — Project Scaffold and Hub Page

## Decision 1: CSS Reset Strategy

### Option A: Shared `reset.css` file at repo root
- Pros: Single source of truth, DRY, easy to update globally
- Cons: Creates coupling — variant pages must include the right `<link>` tag. If a variant team forgets or uses a different path, inconsistency results. Also, hub page has different needs than variant pages.

### Option B: Inline reset in each `index.html`
- Pros: Each page is fully self-contained. Variant teams can modify or replace freely.
- Cons: Duplication across 4 files. Changes require updating each file.

### Option C: Small shared `reset.css` + inline styles per page
- Pros: Reset is shared (box-sizing, margin/padding normalization), page-specific styles stay inline. Good balance.
- Cons: Still requires the `<link>` reference, but the reset is small and stable — unlikely to need frequent changes.

**Decision: Option C** — A minimal shared `reset.css` at root handles universal normalization. Each page uses inline `<style>` for its own styling. The reset is ~20 lines and extremely stable, so the coupling cost is low. Variant teams can choose to use it or not — their pages are self-contained either way. The acceptance criteria says "available", not "required".

## Decision 2: Hub Page Layout

### Option A: Simple centered list of links
- Minimal, fast to build, clearly neutral
- Feels too bare — doesn't communicate this is a brand exploration gallery

### Option B: Card-based gallery grid
- Three cards, one per variant, with title and brief description
- Responsive: 3-column on desktop, stacked on mobile
- Neutral colors (grays, white) so no variant is visually favored
- Communicates purpose without heavy design

### Option C: Full visual showcase with previews
- Over-engineered for a scaffold ticket. Preview images don't exist yet.

**Decision: Option B** — Card grid. Three cards with variant name, a one-line description, and a link. CSS grid for layout. Neutral palette (white cards on light gray background). This gives the hub enough structure to feel intentional while staying minimal and unbiased.

## Decision 3: Placeholder Page Content

### Option A: Completely empty HTML with just doctype and title
- Too bare — can't verify navigation works without visible content

### Option B: Minimal page with variant name, "Coming soon", and link back to hub
- Just enough to verify links work in both directions
- Gives variant teams a working skeleton to build from

### Option C: Detailed template with section stubs
- Over-prescriptive — each variant has different design needs (per their tickets)

**Decision: Option B** — Each placeholder has the variant name as heading, a "Coming soon" note, and a "Back to hub" link. Minimal inline styling. This is enough to verify the navigation chain works end-to-end.

## Decision 4: Typography

**Decision**: System font stack for the hub page. No Google Fonts dependency for the scaffold — keeps it fast, simple, and neutral. Variant teams will choose their own typography.

```css
font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
```

## Design Summary

| Aspect | Decision |
|---|---|
| CSS reset | Shared `reset.css` at root (~20 lines), optional for variants |
| Hub layout | Card grid (CSS Grid), 3 cards, neutral gray palette |
| Placeholders | Variant name + "Coming soon" + back link |
| Typography | System font stack |
| Responsiveness | CSS Grid auto-fit, mobile-friendly by default |
