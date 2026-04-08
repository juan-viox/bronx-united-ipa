# Bronx United IPA — Design System (DESIGN-FINAL.md)

## Vibe Archetype: Soft Structuralism
White backgrounds, bold sans-serif, diffused ambient shadows. Clean, trustworthy, institutional authority with human warmth.

## Design Controls
- DESIGN_VARIANCE: 5/10 (balanced — not experimental, not boring)
- MOTION_INTENSITY: 5/10 (scroll-triggered reveals, subtle hover states)
- VISUAL_DENSITY: 4/10 (spacious, breathable — conveys trust and clarity)

---

## Color Tokens

| Token | Hex | Usage |
|-------|-----|-------|
| --primary | #1a5276 | Deep medical blue — CTAs, nav active, headings |
| --primary-light | #2980b9 | Links, hover accents |
| --accent | #c9963b | Warm gold — highlights, badges, stat numbers |
| --dark | #111827 | Rich black text (NOT #000000) |
| --dark-surface | #1a1a2e | Nav scrolled, footer background |
| --light | #faf9f6 | Warm white page background |
| --light-alt | #f0eeeb | Alternating section background |
| --muted | #6b7280 | Secondary text, captions |

### Color Rules
- NO pure black (#000000) — use --dark (#111827)
- NO neon/purple/AI aesthetic — this is healthcare
- Accent gold used sparingly: stat numbers, badges, dividers
- Maximum ONE accent color (gold) with saturation below 80%

---

## Typography

### Fonts (Premium Only)
- **Display/Headings:** Outfit (600-800 weight)
- **Body:** Outfit (400 weight)
- **Accent/Stats:** Jost (500 weight, tabular numerals)

### Scale
- Hero headline: clamp(2.5rem, 5vw, 4rem), weight 700, letter-spacing -0.03em
- Section headings: clamp(1.75rem, 3vw, 2.5rem), weight 600, letter-spacing -0.02em
- Sub-headings: 1.25rem, weight 600
- Body: 1.125rem (18px), line-height 1.7, weight 400
- Small/caption: 0.875rem, line-height 1.5

### Typography Rules
- BANNED: Inter, Roboto, Arial, Open Sans, Helvetica
- text-wrap: balance on headings
- Line length: 45-75 characters max
- font-display: swap on all @font-face

---

## Layout

### Grid System
- CSS Grid primary (not Flexbox calc hacks)
- Content max-width: 1200px
- Section padding: py-24 to py-32 (generous medical whitespace)
- Breakpoints: 1200px, 768px, 480px

### Layout Rules
- Asymmetric bento grids for benefits/services
- Editorial splits for about section (60/40 or 55/45)
- Full-height hero: min-h-[100dvh]
- 44px minimum tap targets
- Mobile single-column at 768px
- NO symmetrical 3-column equal grids without whitespace variation

---

## Motion

### Spring Physics
- Stiffness: 100, Damping: 20
- Custom bezier: cubic-bezier(0.25, 0.46, 0.45, 0.94)
- ONLY animate via transform and opacity
- Staggered cascades: 60ms between items

### Motion Choreography
- Entrance: fade-up with spring (translateY(30px) → 0, opacity 0→1)
- Hover: magnetic pull on CTAs, scale(1.02) on cards
- Nav: transparent → solid with backdrop-filter blur transition
- Stats: odometer count-up on scroll intersection
- Marquee: scroll-velocity reactive

### Motion Rules
- NO linear transitions
- NO ease-in-out defaults
- NO animating top/left/width/height
- prefers-reduced-motion: disable non-essential animations

---

## Component Patterns

### Double-Bezel Cards
```css
.card-outer {
  padding: 2px;
  border-radius: 16px;
  background: linear-gradient(135deg, rgba(26,82,118,0.1), rgba(26,82,118,0.02));
}
.card-inner {
  border-radius: 14px;
  background: var(--light);
  padding: 2rem;
}
```

### Glass-Morphism CTAs
```css
.cta-glass {
  backdrop-filter: blur(10px);
  background: rgba(26,82,118,0.85);
  border: 1px solid rgba(255,255,255,0.1);
}
```

### Diffused Shadows (NO harsh drop shadows)
```css
box-shadow: 0 8px 32px rgba(0,0,0,0.06);
```

---

## Photography Direction
- Bright, clean, naturally lit medical environments
- Diverse physicians collaborating
- Warm human moments in clinical settings
- Studio-lit, minimal backgrounds for portraits
- NO stock photo cliches (stethoscope-on-white-coat alone)

---

## Anti-Patterns (NEVER)
- Emojis in UI
- Generic placeholder names
- Broken image links or gradient placeholders
- Thick-stroked icons (use ultra-light precision lines)
- Generic gray borders
- Linear/default transitions
- AI cliches: "Seamless", "Unleash", "Elevate", "Cutting-edge"
- Text overlapping images
- Sticky nav without scroll-aware transitions
- Pure black anywhere
- Banned fonts anywhere
