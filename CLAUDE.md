# CLAUDE.md

## Project

dating-game-landing-page — Landing page brand explorations for a dating game, built as static HTML/CSS deployed to Cloudflare Pages.

## Tech Stack

- Plain HTML + CSS (no frameworks, no build step)
- Deployed to Cloudflare Pages (static files served from repo root)

## Structure

```
index.html              # Hub page linking to all brand variants
elf-girlfriend/         # Fantasy elf girlfriend variant
vampire-boyfriend/      # Sexy vampire boyfriend variant
merman-prince/          # Mysterious merman prince variant
```

Each variant is a self-contained directory with its own `index.html` and any CSS/assets it needs.

## Commands

- No build step — open HTML files directly or use `npx serve .` for local preview
- Deploy: push to main, Cloudflare Pages serves from repo root

### Directory Conventions

```
docs/active/tickets/    # Ticket files (markdown with YAML frontmatter)
docs/active/stories/    # Story files (same frontmatter pattern)
docs/active/work/       # Work artifacts, one subdirectory per ticket ID
```

---

The RDSPI workflow definition is in docs/knowledge/rdspi-workflow.md and is injected into agent context by lisa automatically.
