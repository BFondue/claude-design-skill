# Golden Ratio Design System Reference

> This document encodes LiftKit's mathematical design principles for use by Claude when generating UI designs, wireframes, and mockups. All values derive from phi (1.618033988749895).

## Phi Scale — 11 Spacing Steps

Every spacing, sizing, and layout value maps to one of these steps. The base is `lg = 16px`, and each step multiplies or divides by phi.

| Token | Formula | Pixels | Rounded | Use Cases |
|-------|---------|--------|---------|-----------|
| `2xs` | phi^-4 | 2.347 | 2px | Hairline borders, micro gaps |
| `xs` | phi^-3 | 3.796 | 4px | Icon padding, tight gaps |
| `sm` | phi^-2 | 6.141 | 6px | Input padding, compact spacing |
| `md` | phi^-1 | 9.889 | 10px | Standard padding, gap between related items |
| `lg` | phi^0 | 16.000 | 16px | **Base unit.** Default body text size, standard component padding |
| `xl` | phi^1 | 25.888 | 26px | Section gaps, large padding |
| `2xl` | phi^2 | 41.888 | 42px | Card padding, major section spacing |
| `3xl` | phi^3 | 67.773 | 68px | Hero padding, page-level margins |
| `4xl` | phi^4 | 109.657 | 110px | Full-bleed section padding, splash spacing |

### Quick Reference — CSS Custom Properties

```css
--phi-2xs: 2px;    --phi-xs: 4px;    --phi-sm: 6px;
--phi-md: 10px;    --phi-lg: 16px;   --phi-xl: 26px;
--phi-2xl: 42px;   --phi-3xl: 68px;  --phi-4xl: 110px;
```

### Spacing Rules

- **Adjacent related items**: Use 1 step apart (e.g., icon-to-label = `sm`, label-to-description = `md`)
- **Grouped sections**: Separate by 2+ steps (e.g., cards = `xl` gap, sections = `2xl` gap)
- **Nested padding**: Outer container uses the larger step, inner uses 1-2 steps smaller
- **Never mix**: Avoid non-phi values like 5px, 12px, 15px, 20px, 30px, 50px

---

## Typography System

### Font Size Hierarchy

Uses phi-scaled sizes anchored at `body-medium = 16px`:

| Token | Size | Weight | Line Height | Use |
|-------|------|--------|-------------|-----|
| `display-large` | 57px | 400 | 1.0 (57px) | Splash headlines |
| `display-medium` | 45px | 400 | 1.0 (45px) | Page titles |
| `display-small` | 36px | 400 | 1.0 (36px) | Section headlines |
| `headline-large` | 32px | 400 | 1.272 (41px) | Card titles, modal headers |
| `headline-medium` | 28px | 400 | 1.272 (36px) | Subsection titles |
| `headline-small` | 24px | 400 | 1.272 (31px) | Group headers |
| `title-large` | 22px | 500 | 1.272 (28px) | Nav items, prominent labels |
| `title-medium` | 16px | 500 | 1.618 (26px) | Button text, tab labels |
| `title-small` | 14px | 500 | 1.618 (23px) | Captions, metadata |
| `body-large` | 16px | 400 | 1.618 (26px) | Long-form content |
| `body-medium` | 14px | 400 | 1.618 (23px) | Default body text |
| `body-small` | 12px | 400 | 1.618 (19px) | Helper text, footnotes |
| `label-large` | 14px | 500 | 1.618 (23px) | Form labels, chip text |
| `label-medium` | 12px | 500 | 1.618 (19px) | Badges, tags |
| `label-small` | 11px | 500 | 1.618 (18px) | Micro labels |

### Line Height Values (phi-derived)

| Ratio | Value | When to Use |
|-------|-------|-------------|
| `tight` | 1.0 | Display sizes only (57px+). Large text needs less leading. |
| `snug` | 1.272 (phi^0.5) | Headlines and titles. Medium text, moderate leading. |
| `normal` | 1.618 (phi) | Body text, labels. Small text needs more leading for readability. |

### Typography Rules

- **Heading hierarchy must step by phi**: If `h1 = 36px`, then `h2 ~ 22px` (36/phi), `h3 ~ 14px` (22/phi)
- **Maximum 3 font weights per page**: 400 (regular), 500 (medium), 700 (bold)
- **Line length**: 45-75 characters per line (optimal: 66). Use `max-width: 65ch` for paragraphs.
- **Letter spacing**: Tighten for display sizes (-0.02em), loosen for all-caps labels (+0.05em)

---

## OKLCH Color System

### How to Generate a Phi-Derived Palette

OKLCH has three channels: L (lightness 0-1), C (chroma 0-0.4), H (hue 0-360).

**Lightness ramp** — 10 steps using `phi^(-0.35)` decay from white:

| Step | Lightness | Formula | Hex Approx (blue hue) |
|------|-----------|---------|----------------------|
| 50 | 0.97 | Near white | Very light tint |
| 100 | 0.93 | Gentle tint | Light pastel |
| 200 | 0.87 | phi^(-0.35*1) | Soft fill |
| 300 | 0.79 | phi^(-0.35*2) | Muted accent |
| 400 | 0.70 | phi^(-0.35*3) | Medium tone |
| 500 | 0.60 | phi^(-0.35*4) | **Primary** |
| 600 | 0.50 | phi^(-0.35*5) | Darker accent |
| 700 | 0.40 | phi^(-0.35*6) | Text on light bg |
| 800 | 0.30 | phi^(-0.35*7) | Deep tone |
| 900 | 0.20 | phi^(-0.35*8) | Near black |

**Chroma curve**: Peak at 500 (C=0.15-0.25), taper at extremes (50/900 near 0.02).

### MD3 Token Naming

| Role | Hue Relationship | Example |
|------|-----------------|---------|
| Primary | Base hue | oklch(0.60 0.20 240) — blue |
| Secondary | +30 hue | oklch(0.60 0.15 270) — purple |
| Tertiary | +60 hue | oklch(0.60 0.12 300) — pink |
| Error | Fixed ~25 | oklch(0.55 0.20 25) — red |
| Surface | Neutral (C<0.02) | oklch(0.98 0.01 240) — near white |
| On-Primary | Contrast pair | oklch(1.0 0 0) — white on dark primary |
| On-Surface | Contrast pair | oklch(0.20 0.02 240) — near black |

### Contrast Requirements (WCAG AA)

| Element | Min Ratio | How to Check |
|---------|-----------|-------------|
| Body text on background | 4.5:1 | Primary 700+ on Surface 50-100 |
| Large text (18px+/bold 14px+) | 3:1 | Primary 600+ on Surface 50-200 |
| UI components (borders, icons) | 3:1 | Against adjacent color |
| Focus indicators | 3:1 | Against both element and background |

### Dark Mode Inversion

- Surface: flip to 900-level (oklch 0.15-0.20)
- On-Surface: flip to 100-level (oklch 0.90-0.95)
- Primary: brighten to 200-300 level for visibility
- Keep chroma the same (OKLCH advantage: lightness-independent hue)

---

## Optical Corrections

These compensate for human visual perception quirks:

### 1. Button Icon Shift

Icons inside buttons appear visually lower than text due to font metrics. Shift icon up by 1-2px, or reduce icon top-padding.

```css
.button-icon { transform: translateY(-1px); }
```

### 2. Card Padding Asymmetry

Uniform padding looks bottom-heavy due to line-height whitespace at the top. Adjust:

```
top padding = base * 0.92
bottom padding = base * 1.08
```

Example: If base padding is `2xl (42px)`, use `top: 39px, bottom: 45px`.

### 3. Circular Shape Scaling

Circles appear ~8% smaller than equal-dimension squares. When a circle must match a square visually:

```
circle diameter = square side * 1.08
```

### 4. Border Radius Nesting

When a rounded element is inside another rounded element, the inner radius must be reduced:

```
inner radius = outer radius - gap between them
```

If the gap is larger than the outer radius, use `0` (sharp corners).

### 5. Center Alignment Nudge

Visually centered content should be ~2-4% above mathematical center. For a 500px tall hero:

```
actual center = 250px
visual center = 240px (shifted up 10px, ~2%)
```

---

## Material Presets

Three surface treatments for cards, modals, and containers:

### Glass (Frosted Glassmorphism)

```css
background: oklch(0.98 0.01 240 / 0.6);  /* 60% opacity tint */
backdrop-filter: blur(16px);               /* phi-lg blur */
border: 1px solid oklch(1.0 0 0 / 0.2);   /* subtle edge */
box-shadow: 0 4px 16px oklch(0 0 0 / 0.1);
```

Best on: overlays, floating panels, nav bars over content.

### Flat (Solid Material)

```css
background: oklch(0.98 0.01 240);         /* solid surface */
border: 1px solid oklch(0.85 0.02 240);   /* visible boundary */
box-shadow: none;
```

Best on: cards, form containers, content blocks.

### Rubber (Elevated Soft)

```css
background: linear-gradient(
  135deg,
  oklch(0.96 0.02 240),
  oklch(0.93 0.02 240)
);
box-shadow:
  0 2px 4px oklch(0 0 0 / 0.06),
  inset 0 1px 0 oklch(1.0 0 0 / 0.3);   /* inner highlight */
border: none;
```

Best on: buttons (especially CTAs), interactive elements, toggles.

---

## Layout Grid

### Golden-Ratio Split

For asymmetric 2-column layouts:

```
Main content: 61.8% width
Sidebar: 38.2% width
```

For 3 columns, nest: `[61.8% [61.8% | 38.2%]] | 38.2%]` or use equal thirds.

### Responsive Breakpoints

| Name | Width | Columns | Gutter (phi) |
|------|-------|---------|--------------|
| Mobile | < 640px | 4 | `md` (10px) |
| Tablet | 640-1024px | 8 | `lg` (16px) |
| Desktop | 1024-1440px | 12 | `xl` (26px) |
| Wide | > 1440px | 12 | `2xl` (42px) |

### Section Padding

| Section Type | Vertical Padding | Horizontal Padding |
|-------------|-----------------|-------------------|
| Hero | `4xl` (110px) | `3xl` (68px) |
| Content section | `3xl` (68px) | `2xl` (42px) |
| Card | `2xl` (42px) | `xl` (26px) |
| Form field | `md` (10px) | `lg` (16px) |
| Button | `sm` (6px) | `lg` (16px) |

### Max Width Conventions

| Content Type | Max Width |
|-------------|-----------|
| Prose / article | 680px (~65ch) |
| Form | 480px |
| Card grid | 1200px |
| Full-bleed | 1440px |
| Dashboard | 1600px |

---

## Do / Don't Pairs

### 1. Spacing Consistency

- **Do**: Use `gap: var(--phi-xl)` between cards, `gap: var(--phi-md)` between form fields
- **Don't**: Mix `gap: 20px` and `gap: 24px` and `gap: 32px` arbitrarily

### 2. Typography Hierarchy

- **Do**: Step heading sizes by phi: `h1: 36px → h2: 22px → h3: 14px`
- **Don't**: Use arbitrary sizes: `h1: 32px → h2: 24px → h3: 18px`

### 3. Color Contrast

- **Do**: Text at 700+ lightness level on 50-100 surfaces (ratio > 4.5:1)
- **Don't**: Primary 500 text on Primary 100 surface (likely < 3:1)

### 4. Card Padding

- **Do**: Apply asymmetric correction: `padding: 39px 42px 45px` (top reduced, bottom increased)
- **Don't**: Use uniform `padding: 42px` (visually bottom-heavy)

### 5. Button Sizing

- **Do**: Height follows phi scale: small=`2xl (42px)`, medium=`3xl (68px)`, padding `sm/lg`
- **Don't**: Button heights at random values: 36px, 40px, 48px

### 6. Golden Split Layout

- **Do**: Main content 61.8%, sidebar 38.2% of container
- **Don't**: Eyeball it at "roughly 60/40" or use 50/50 for asymmetric content

### 7. Border Radius

- **Do**: Use phi steps — `sm (6px)` for buttons, `md (10px)` for cards, `lg (16px)` for modals
- **Don't**: Mix `4px`, `8px`, `12px`, `16px`, `24px` without system

### 8. Whitespace Rhythm

- **Do**: Section gap `3xl (68px)` → Group gap `2xl (42px)` → Item gap `xl (26px)` → Element gap `lg (16px)`
- **Don't**: All gaps the same size, or random decreasing: 60px → 40px → 35px → 24px
