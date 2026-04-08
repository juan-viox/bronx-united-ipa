# Bronx United IPA — Portable Design System
> Stitch-compatible export for client handoff and future page designs.

## Brand Identity
- **Client:** Bronx United IPA, Inc.
- **Type:** Independent Practice Association (Health)
- **Vibe Archetype:** Soft Structuralism
- **Tagline:** Representing Physicians in Private Practice

## Color Tokens
```css
:root {
  --primary: #1a5276;        /* Deep Medical Blue — CTAs, headings, nav */
  --primary-light: #2980b9;  /* Links, hover states */
  --accent: #c9963b;         /* Warm Gold — highlights, badges, stats */
  --dark: #111827;            /* Rich Black — body text */
  --dark-surface: #1a1a2e;   /* Nav scrolled, footer, dark sections */
  --light: #faf9f6;           /* Warm White — page background */
  --light-alt: #f0eeeb;       /* Alt section background */
  --muted: #6b7280;           /* Secondary text, captions */
}
```

## Typography
| Role | Font | Weight | Size | Spacing |
|------|------|--------|------|---------|
| Display | Outfit | 700-800 | clamp(2.5rem, 5vw, 4rem) | -0.03em |
| Heading | Outfit | 600 | clamp(1.75rem, 3vw, 2.5rem) | -0.02em |
| Sub-heading | Outfit | 600 | 1.25rem | normal |
| Body | Outfit | 400 | 1.125rem (18px) | normal |
| Stats/Numbers | Jost | 500-600 | 2.25-3.5rem | normal |
| Small/Caption | Outfit | 400 | 0.875rem | normal |

Google Fonts import:
```
Outfit:wght@300;400;500;600;700;800
Jost:wght@400;500;600
```

## Spacing Scale
| Token | Value | Usage |
|-------|-------|-------|
| section-y | 6rem (96px) | Section vertical padding |
| section-y-sm | 4rem (64px) | Compact sections |
| gap-xl | 4rem | Grid gaps between major elements |
| gap-lg | 3rem | Card grid gaps |
| gap-md | 1.25rem | Card-to-card gaps |
| gap-sm | 0.75rem | Inline element gaps |
| radius | 16px | Cards, images |
| radius-sm | 10px | Inputs, small elements |
| radius-pill | 50px | Buttons, badges |

## Component Patterns

### Double-Bezel Card
```css
.card-outer { padding: 2px; border-radius: 16px; background: linear-gradient(135deg, rgba(26,82,118,0.1), rgba(26,82,118,0.02)); }
.card-inner { border-radius: 14px; background: var(--light); padding: 2rem; }
```

### Glass CTA Button
```css
.btn-glass { backdrop-filter: blur(10px); background: rgba(255,255,255,0.1); border: 1px solid rgba(255,255,255,0.2); border-radius: 50px; padding: 0.9rem 2rem; }
```

### Diffused Shadow
```css
box-shadow: 0 8px 32px rgba(0,0,0,0.06);    /* default */
box-shadow: 0 16px 48px rgba(0,0,0,0.1);     /* elevated/hover */
```

## Motion Presets
| Preset | CSS | Usage |
|--------|-----|-------|
| Spring | cubic-bezier(0.25, 0.46, 0.45, 0.94) | Default transitions |
| Spring Bounce | cubic-bezier(0.34, 1.56, 0.64, 1) | Playful interactions |
| Enter | translateY(30px) → 0, opacity 0→1, 0.8s | Scroll reveals |
| Stagger | 60ms between items | List/grid reveals |
| Hover Scale | scale(1.02), 0.3s | Card hover |
| Magnetic | ±15% cursor offset, elastic.out return | CTA hover |

## Breakpoints
| Name | Width | Behavior |
|------|-------|----------|
| Desktop | 1200px+ | Full grid layouts |
| Tablet | 768px-1199px | Reduced columns |
| Mobile | <768px | Single column |
| Small | <480px | Compact spacing |

## Icon Style
- Ultra-light stroke (1.5px)
- 24x24 viewBox
- `stroke="currentColor"`, no fill
- Rounded caps and joins

## Photography Direction
- Bright, clean, naturally lit
- Warm skin tones, authentic moments
- Studio-lit for portraits
- No stock cliches
- Soft Structuralism: minimal backgrounds, clean compositions

## Banned Elements
- Fonts: Inter, Roboto, Arial, Open Sans, Helvetica
- Colors: Pure black (#000000), neon, purple AI aesthetic
- Layout: Symmetrical 3-column equal grids, centered hero for high-variance
- Motion: Linear transitions, ease-in-out defaults, animating layout properties
- Content: Emojis, lorem ipsum, AI cliches
