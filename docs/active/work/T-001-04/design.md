# Design — T-001-04: Merman Prince Landing Page

## Brand Identity: Oceanic, Mysterious, Alluring

The merman prince evokes deep-ocean mystery — bioluminescent creatures in the abyss, ancient underwater kingdoms, the pull of tides. The aesthetic should feel submerged: dark, cool, luminous.

## Color Palette Decision

### Chosen Palette
| Role | Color | Hex |
|------|-------|-----|
| Background (deep) | Near-black ocean | `#060d15` |
| Background (mid) | Dark navy | `#0a1628` |
| Primary accent | Bioluminescent cyan | `#00e5cc` |
| Primary hover | Brighter cyan | `#33ffe6` |
| Primary glow | Cyan glow | `rgba(0, 229, 204, 0.3)` |
| Secondary accent | Pearl/shell white | `#d4e4ed` |
| Muted text | Sea mist | `#7a9bb5` |
| Card bg | Deep translucent blue | `rgba(10, 22, 40, 0.7)` |
| Card border | Subtle cyan | `rgba(0, 229, 204, 0.15)` |

**Rationale:** Cyan/teal bioluminescence against deep navy creates immediate oceanic identity. Distinct from elf (gold/green) and vampire (red/black). The cool tones feel subaquatic without being generic "blue website."

### Rejected: Teal + Gold
Too close to the elf variant's gold accent. Would blur brand distinction.

### Rejected: Purple + Cyan
Purple would read more "space" or "magical" than oceanic. Keeping to blues/cyans/teals stays in the underwater lane.

## Typography Decision

### Chosen Fonts
- **Display:** Marcellus — clean, elegant serif with an ancient/classical feel. Evokes carved marble, temple inscriptions, underwater royalty. Available on Google Fonts.
- **Body:** Raleway (light weight) — clean, modern sans-serif with a flowing quality. The thinner weight feels ethereal and water-like. Good contrast with the serif display font.

**Rationale:** Mixing serif display (for royal/ancient gravitas) with light sans-serif body text creates hierarchy and a refined feel. The sans body font differentiates from elf and vampire (both use serif body fonts), giving merman its own identity.

### Rejected: All-serif approach
Elf and vampire both use serif body fonts. Using sans-serif for body text gives merman a distinctly modern, fluid feel.

### Rejected: Lobster / decorative scripts
Too playful for "mysterious prince" energy. Needs more restraint and gravitas.

## Layout Decision

### Chosen: Follow established section pattern
Hero → Features → CTA → Footer. Same structure as siblings.

**Differentiation through effects, not structure:**
- Hero: subtle CSS wave-like decorative border at bottom (using `clip-path` or a wavy `border-radius` trick)
- Features: 3-card grid with bioluminescent glow hover effects
- CTA: separate section (vampire pattern, not elf pattern) with pulsing cyan glow
- Decorative elements: wave-themed Unicode symbols (🌊 ≋ ∿) and CSS-based flowing accents

### Rejected: Horizontal scroll / unconventional layout
Breaks the consistency across variants. The brief says visual-only brand exploration — the layout shouldn't fight the content.

## Effects and Atmosphere

### Chosen Effects
1. **Background:** Layered radial gradients — deep cyan pools of light in darkness, like light filtering through deep water
2. **Glow animation:** Cyan pulse on CTA button (matches sibling pattern)
3. **Card hover:** Cyan border glow + subtle lift (translateY)
4. **Hero heading:** Text-shadow with cyan glow
5. **Wave decoration:** CSS decorative element between hero and features using a wavy/curved divider (pure CSS, `clip-path` on a pseudo-element or SVG path as inline data URI)

### Rejected: Particle/bubble animations
Would require JS or extremely heavy CSS. Violates the no-JS constraint and risks performance issues.

## Content Direction

- **Hero title:** "Merman Prince" (broken across two lines for drama, like vampire)
- **Tagline:** Mysterious/alluring — something about depths, tides, the pull of the ocean
- **Features:** 3 cards themed around ocean romance (deep connection / hidden kingdom / eternal tides)
- **CTA:** "Dive Deeper" or similar ocean-themed call-to-action
- **Decorative symbols:** ≋ (water/wave), 🌊, ◆ for dividers

## Summary

The merman prince page will use a deep navy/cyan bioluminescent palette, Marcellus + Raleway typography, the established 4-section layout, and CSS glow/gradient effects to create an underwater atmosphere. It follows the structural pattern of its siblings while carving a distinct visual identity through its color temperature (cool vs. warm) and font pairing (serif + sans vs. all-serif).
