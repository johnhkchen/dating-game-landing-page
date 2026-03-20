# Research: T-001-01 — Project Scaffold and Hub Page

## Current State

The repository is greenfield. No HTML, CSS, or asset files exist yet. The repo contains only:

- `CLAUDE.md` — project instructions defining tech stack and structure conventions
- `.lisa.toml` / `.lisa-layout.kdl` / `.lisa/` — Lisa orchestration config
- `.claude/` — Claude Code config
- `docs/` — tickets, stories, and workflow knowledge

### Key Constraints from CLAUDE.md

- **Tech stack**: Plain HTML + CSS. No frameworks, no build step, no JavaScript.
- **Deployment**: Cloudflare Pages, static files served from repo root.
- **Structure**: `index.html` at root is the hub page. Each variant gets its own directory (`elf-girlfriend/`, `vampire-boyfriend/`, `merman-prince/`) with a self-contained `index.html`.

## Story Context (S-001)

Three brand variant landing pages will be built in parallel (T-001-02, T-001-03, T-001-04) after this scaffold ticket completes. This ticket is the sole dependency for all three. It must:

1. Create the hub page at root `index.html`
2. Create the three variant directories with placeholder pages
3. Optionally provide a shared CSS reset

## Acceptance Criteria Analysis

| Criterion | Implications |
|---|---|
| Hub page links to all three variants | Relative links: `elf-girlfriend/`, `vampire-boyfriend/`, `merman-prince/` |
| Minimal, neutral styling | No strong color palette or brand — hub must not bias any variant |
| Each variant dir has placeholder `index.html` | Minimal content, link back to hub, ready for variant teams to replace |
| Links work as static files | Must use relative paths; trailing-slash behavior handled by directory index |
| Shared CSS reset available | Can be inline in each page or a shared `reset.css` at root |

## Deployment Considerations

Cloudflare Pages serves `index.html` automatically for directory paths. So `/elf-girlfriend/` resolves to `/elf-girlfriend/index.html` without config. Relative links between hub and variants work naturally.

## Downstream Impact

The three variant tickets (T-001-02, T-001-03, T-001-04) depend on this scaffold. Each will:
- Replace its placeholder `index.html` with a full landing page
- Potentially reference a shared reset if provided
- Link back to the hub page via `../` relative path

The hub page itself may be updated later to improve the gallery presentation, but the initial version just needs working links and neutral styling.

## Patterns and Conventions

No existing patterns to follow — this is the first code in the repo. Conventions to establish:
- File naming: `index.html` per directory (already specified)
- CSS approach: inline `<style>` blocks vs external `.css` files
- HTML5 doctype and semantic markup
- Viewport meta tag for responsiveness

## Risks and Assumptions

- **Assumption**: Google Fonts or system fonts are acceptable (no custom font files needed for hub)
- **Assumption**: No images or media assets needed for the hub page — pure CSS visual treatment
- **Assumption**: Placeholder pages need minimal content, just enough to confirm navigation works
- **Risk**: If shared reset is a separate file, variant teams must remember to reference it. Inline reset avoids this coupling but means duplication.
