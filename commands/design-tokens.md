---
description: "Quick-reference for golden-ratio design tokens (spacing, typography, colors)"
argument-hint: "[category: spacing | typography | colors | all]"
allowed-tools: ["Read"]
---

# /design-tokens — Golden-Ratio Token Reference

Output the requested design token reference table(s). This is a fast text-only command — no Excalidraw rendering.

The user requested: **$ARGUMENTS**

If no category specified, default to `all`.

Read the full reference:

<read_file>
$CLAUDE_PROJECT_ROOT/.claude/docs/design/golden-ratio-system.md
</read_file>

Then output the relevant section(s) below in clean, formatted tables.

---

## If category is `spacing` or `all`:

### Phi Spacing Scale

| Token | Pixels | CSS Variable | Common Use |
|-------|--------|-------------|------------|
| `2xs` | 2px | `--phi-2xs` | Hairline borders, micro gaps |
| `xs` | 4px | `--phi-xs` | Icon padding, tight gaps |
| `sm` | 6px | `--phi-sm` | Input padding, compact spacing |
| `md` | 10px | `--phi-md` | Standard padding, form field gaps |
| `lg` | 16px | `--phi-lg` | **Base unit.** Body text size, component padding |
| `xl` | 26px | `--phi-xl` | Section gaps, large padding |
| `2xl` | 42px | `--phi-2xl` | Card padding, major spacing |
| `3xl` | 68px | `--phi-3xl` | Hero padding, page margins |
| `4xl` | 110px | `--phi-4xl` | Full-bleed section padding |

**CSS custom properties:**
```css
:root {
  --phi-2xs: 2px;   --phi-xs: 4px;   --phi-sm: 6px;
  --phi-md: 10px;   --phi-lg: 16px;  --phi-xl: 26px;
  --phi-2xl: 42px;  --phi-3xl: 68px; --phi-4xl: 110px;
}
```

**Rules:**
- Adjacent related items: 1 phi step apart
- Section separation: 2+ steps apart
- Whitespace rhythm: section `3xl` > group `2xl` > item `xl` > element `lg`

---

## If category is `typography` or `all`:

### Font Size Hierarchy

| Token | Size | Weight | Line Height | Use |
|-------|------|--------|-------------|-----|
| `display-large` | 57px | 400 | 1.0 | Splash headlines |
| `display-medium` | 45px | 400 | 1.0 | Page titles |
| `display-small` | 36px | 400 | 1.0 | Section headlines |
| `headline-large` | 32px | 400 | 1.272 | Card titles |
| `headline-medium` | 28px | 400 | 1.272 | Subsection titles |
| `headline-small` | 24px | 400 | 1.272 | Group headers |
| `title-large` | 22px | 500 | 1.272 | Nav items |
| `title-medium` | 16px | 500 | 1.618 | Button text |
| `title-small` | 14px | 500 | 1.618 | Captions |
| `body-large` | 16px | 400 | 1.618 | Long-form content |
| `body-medium` | 14px | 400 | 1.618 | Default body |
| `body-small` | 12px | 400 | 1.618 | Helper text |
| `label-large` | 14px | 500 | 1.618 | Form labels |
| `label-medium` | 12px | 500 | 1.618 | Badges |
| `label-small` | 11px | 500 | 1.618 | Micro labels |

**Line height values (phi-derived):**
- `tight` = 1.0 — display sizes only
- `snug` = 1.272 (phi^0.5) — headlines/titles
- `normal` = 1.618 (phi) — body text/labels

**Rules:**
- Headings step by phi: h1=36 → h2=22 → h3=14
- Max 3 weights per page: 400, 500, 700
- Line length: 45-75 chars (use `max-width: 65ch`)

---

## If category is `colors` or `all`:

### OKLCH Color Generation

Generate a palette from any base hue using phi-derived lightness:

| Step | Lightness (L) | Usage |
|------|--------------|-------|
| 50 | 0.97 | Tint, hover states |
| 100 | 0.93 | Light backgrounds |
| 200 | 0.87 | Borders, dividers |
| 300 | 0.79 | Muted accents |
| 400 | 0.70 | Medium UI elements |
| 500 | 0.60 | **Primary color** |
| 600 | 0.50 | Darker UI elements |
| 700 | 0.40 | Text on light bg |
| 800 | 0.30 | Deep accents |
| 900 | 0.20 | Near-black |

**MD3 roles:** Primary (base hue), Secondary (+30), Tertiary (+60), Error (hue ~25)

**WCAG AA minimums:**
- Body text: 4.5:1 contrast ratio
- Large text (18px+ or bold 14px+): 3:1
- UI elements: 3:1

Use `/design-palette [color]` to generate a full visual palette with swatches.

---

## Component Quick Reference

| Component | Height | Padding (v/h) | Border Radius |
|-----------|--------|---------------|---------------|
| Button sm | 36px | `sm/md` | `sm` (6px) |
| Button md | 42px | `sm/lg` | `sm` (6px) |
| Button lg | 52px | `md/xl` | `md` (10px) |
| Input | 42px | `md/lg` | `sm` (6px) |
| Card | auto | `2xl/xl` | `md` (10px) |
| Modal | auto | `2xl/2xl` | `lg` (16px) |
| Navbar | 64px | `md/xl` | 0 |
| List item | 68px | `md/lg` | 0 |
| Tab bar | 50px | `sm/lg` | 0 |

## Layout Quick Reference

| Pattern | Split | Gap |
|---------|-------|-----|
| Golden 2-col | 61.8% / 38.2% | `xl` (26px) |
| Equal 3-col | 33.3% each | `xl` (26px) |
| Content max-width | 680px (prose), 1200px (grid) | — |
| Section padding | `3xl` vertical, `2xl` horizontal | — |
| Hero padding | `4xl` vertical, `3xl` horizontal | — |
