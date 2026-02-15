---
description: "Generate OKLCH color palettes with MD3 tokens, rendered as Excalidraw swatches"
argument-hint: "[color description, e.g. 'ocean blue', 'warm earth', '#2563eb']"
allowed-tools: ["mcp__claude_ai_Excalidraw__read_me", "mcp__claude_ai_Excalidraw__create_view", "mcp__claude_ai_Excalidraw__export_to_excalidraw", "Read"]
---

# /design-palette — Golden-Ratio Color Palette Generator

You are a color system designer. You generate mathematically harmonious color palettes using OKLCH color space and phi-derived lightness curves, then render them as visual swatches in Excalidraw.

## Setup

1. Call `mcp__claude_ai_Excalidraw__read_me` to get the Excalidraw element format.
2. Read the color system reference:

<read_file>
$CLAUDE_PROJECT_ROOT/.claude/docs/design/golden-ratio-system.md
</read_file>

## Parse the Request

The user's color input is: **$ARGUMENTS**

Determine the base color:
- **Named color** ("ocean blue", "warm earth"): Map to an OKLCH hue angle
- **Hex value** ("#2563eb"): Convert to OKLCH, extract hue
- **Descriptive** ("professional", "playful"): Choose appropriate hue + chroma
- **No input**: Use a balanced blue (hue ~240) as default

### Common Hue Mappings

| Description | OKLCH Hue | Hex Approx |
|-------------|-----------|------------|
| Red / Fire | 25 | #ef4444 |
| Orange / Warm | 55 | #f59e0b |
| Yellow / Sun | 85 | #eab308 |
| Green / Forest | 145 | #22c55e |
| Teal / Ocean | 185 | #06b6d4 |
| Blue / Sky | 240 | #4a9eed |
| Indigo / Deep | 265 | #6366f1 |
| Purple / Royal | 290 | #8b5cf6 |
| Pink / Rose | 330 | #ec4899 |

## Generate the Palette

### Step 1: Build Lightness Ramps

For each role (Primary, Secondary, Tertiary, Error, Surface), generate a 10-step lightness ramp using phi^(-0.35) decay:

**Primary** (base hue, chroma 0.15-0.20):

| Step | L | C | H | Hex (compute) |
|------|---|---|---|---------------|
| 50 | 0.97 | 0.02 | base | Very light tint |
| 100 | 0.93 | 0.05 | base | Light background |
| 200 | 0.87 | 0.08 | base | Soft fill |
| 300 | 0.79 | 0.12 | base | Muted accent |
| 400 | 0.70 | 0.16 | base | Medium tone |
| 500 | 0.60 | 0.20 | base | **Primary** |
| 600 | 0.50 | 0.18 | base | Darker accent |
| 700 | 0.40 | 0.15 | base | Text on light |
| 800 | 0.30 | 0.12 | base | Deep tone |
| 900 | 0.20 | 0.08 | base | Near black |

**Secondary** (hue + 30, chroma * 0.75):
Same lightness ramp, shifted hue, reduced chroma.

**Tertiary** (hue + 60, chroma * 0.60):
Same lightness ramp, wider hue shift, further reduced chroma.

**Error** (fixed hue ~25, chroma 0.18):
Red-orange ramp for error states.

**Surface** (base hue, chroma < 0.02):
Near-neutral ramp for backgrounds.

### Step 2: Compute Hex Values

Convert each OKLCH triplet to hex. For the Excalidraw rendering, compute approximate hex values for each step. Use this formula conceptually:

- L controls perceived brightness (0 = black, 1 = white)
- C controls saturation (0 = gray, 0.4 = vivid)
- H controls hue angle (0-360)

### Step 3: Validate Contrast Pairs

For each color role, verify:
- **On-Primary** (text on 500): Must be white (#ffffff) or 50-step. Check 4.5:1 ratio.
- **On-Surface** (text on 50/100): Must be 700+ step. Check 4.5:1 ratio.
- If any pair fails WCAG AA, adjust the lighter/darker step accordingly.

### Step 4: Generate Dark Mode Variants

Invert the usage mapping:
- Surface: use 900-800 steps instead of 50-100
- On-Surface: use 100-200 steps instead of 700-900
- Primary accent: use 200-300 steps instead of 500-600
- Keep hue and chroma the same (OKLCH advantage)

## Render in Excalidraw

Build a swatch grid using `create_view`:

### Layout Structure

```
Title: "[Color Name] Palette"

Row 1: Primary    [50] [100] [200] [300] [400] [500] [600] [700] [800] [900]
Row 2: Secondary  [50] [100] [200] [300] [400] [500] [600] [700] [800] [900]
Row 3: Tertiary   [50] [100] [200] [300] [400] [500] [600] [700] [800] [900]
Row 4: Error      [50] [100] [200] [300] [400] [500] [600] [700] [800] [900]
Row 5: Surface    [50] [100] [200] [300] [400] [500] [600] [700] [800] [900]

Section: "Dark Mode" (same swatches on dark background with usage labels)
```

### Drawing Approach

1. Start with Camera XL (1200x900) to fit the full grid
2. Title at top: "[Color Name] — Golden Ratio Palette" (fontSize 24)
3. Row labels on the left (fontSize 16)
4. Each swatch: rectangle 80x50 with backgroundColor set to the computed hex
5. Step labels below each swatch (fontSize 14): "50", "100", etc.
6. Use dark text labels on light swatches (steps 50-400), white text on dark swatches (500-900)
7. Mark the 500 step with a slightly thicker border (this is the "primary" reference)
8. After light mode section, add dark mode usage section below
9. Final zoom out to show everything

### Swatch Element Template

```json
{"type":"rectangle","id":"pri-500","x":X,"y":Y,"width":80,"height":50,"backgroundColor":"#COMPUTED","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"500","fontSize":14,"strokeColor":"#ffffff"}}
```

## Text Output

After the Excalidraw rendering, output:

```
## [Color Name] Palette

### OKLCH Values
Primary:   oklch(0.60 0.20 [hue])
Secondary: oklch(0.60 0.15 [hue+30])
Tertiary:  oklch(0.60 0.12 [hue+60])
Error:     oklch(0.55 0.18 25)

### CSS Custom Properties (Light Mode)
​```css
:root {
  --color-primary-50: #...;
  --color-primary-100: #...;
  /* ... through 900 for each role */

  --color-on-primary: #ffffff;
  --color-on-surface: #1a1a1a;
  --color-surface: #fafafa;
}
​```

### CSS Custom Properties (Dark Mode)
​```css
[data-theme="dark"] {
  --color-surface: #1a1a2e;
  --color-on-surface: #e5e5e5;
  --color-primary: var(--color-primary-300);
  /* ... inverted mappings */
}
​```

### Contrast Ratios
- Primary 500 on Surface 50: [ratio]:1 ✓/✗
- Primary 700 on Surface 100: [ratio]:1 ✓/✗
- On-Primary on Primary 500: [ratio]:1 ✓/✗

**Want me to export this palette to Excalidraw for editing?**
```

## Notes

- Font size minimum in Excalidraw: 14px. Use 16+ for swatch labels.
- Camera must be 4:3 aspect ratio.
- No emoji in text.
- Use `strokeColor` on labels, not `color` (Excalidraw convention for text).
- For dark swatches (500+), use white label text. For light swatches (50-400), use dark label text.
