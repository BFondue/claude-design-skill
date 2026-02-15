# Excalidraw Reusable UI Patterns

> Copy-paste these JSON snippets when building UI wireframes and mockups. Each pattern includes both **wireframe** (gray/outlined) and **mockup** (full-color) variants.
>
> All coordinates are relative — shift x/y to position within your layout. All sizes use the phi scale from golden-ratio-system.md.

## Device Frames

### Phone Frame (375x812 — iPhone standard)

**Wireframe:**
```json
{"type":"rectangle","id":"phone-frame","x":0,"y":0,"width":375,"height":812,"backgroundColor":"transparent","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":2,"roundness":{"type":3}},
{"type":"rectangle","id":"phone-status","x":0,"y":0,"width":375,"height":44,"backgroundColor":"#f0f0f0","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1,"roundness":{"type":3}},
{"type":"text","id":"phone-time","x":20,"y":14,"text":"9:41","fontSize":14,"strokeColor":"#757575"},
{"type":"rectangle","id":"phone-notch","x":127,"y":0,"width":120,"height":28,"backgroundColor":"#e0e0e0","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1,"roundness":{"type":3}}
```

**Dark mockup:**
```json
{"type":"rectangle","id":"phone-frame","x":0,"y":0,"width":375,"height":812,"backgroundColor":"#1a1a2e","fillStyle":"solid","strokeColor":"#333355","strokeWidth":2,"roundness":{"type":3}},
{"type":"rectangle","id":"phone-status","x":0,"y":0,"width":375,"height":44,"backgroundColor":"#16162a","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3}},
{"type":"text","id":"phone-time","x":20,"y":14,"text":"9:41","fontSize":14,"strokeColor":"#e5e5e5"},
{"type":"rectangle","id":"phone-notch","x":127,"y":0,"width":120,"height":28,"backgroundColor":"#111122","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3}}
```

### Desktop Browser Frame (1200x800)

**Wireframe:**
```json
{"type":"rectangle","id":"browser-frame","x":0,"y":0,"width":1200,"height":800,"backgroundColor":"transparent","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":2,"roundness":{"type":3}},
{"type":"rectangle","id":"browser-chrome","x":0,"y":0,"width":1200,"height":42,"backgroundColor":"#f5f5f5","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1},
{"type":"ellipse","id":"browser-close","x":16,"y":14,"width":14,"height":14,"backgroundColor":"#ffc9c9","fillStyle":"solid","strokeColor":"#ef4444","strokeWidth":1},
{"type":"ellipse","id":"browser-min","x":36,"y":14,"width":14,"height":14,"backgroundColor":"#fff3bf","fillStyle":"solid","strokeColor":"#f59e0b","strokeWidth":1},
{"type":"ellipse","id":"browser-max","x":56,"y":14,"width":14,"height":14,"backgroundColor":"#b2f2bb","fillStyle":"solid","strokeColor":"#22c55e","strokeWidth":1},
{"type":"rectangle","id":"browser-url","x":120,"y":10,"width":960,"height":26,"backgroundColor":"#ffffff","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"https://example.com","fontSize":14}}
```

---

## Navigation Components

### Top Navbar (full-width, 64px height — phi 4xl = 110, but navbars commonly use ~4*lg)

**Wireframe:**
```json
{"type":"rectangle","id":"navbar","x":0,"y":0,"width":800,"height":64,"backgroundColor":"#f8f8f8","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1},
{"type":"text","id":"nav-logo","x":26,"y":22,"text":"Logo","fontSize":20,"strokeColor":"#757575"},
{"type":"text","id":"nav-link1","x":580,"y":24,"text":"Features","fontSize":16,"strokeColor":"#757575"},
{"type":"text","id":"nav-link2","x":670,"y":24,"text":"Pricing","fontSize":16,"strokeColor":"#757575"},
{"type":"rectangle","id":"nav-cta","x":740,"y":16,"width":80,"height":36,"backgroundColor":"#d0d0d0","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Sign Up","fontSize":14}}
```

**Mockup (dark):**
```json
{"type":"rectangle","id":"navbar","x":0,"y":0,"width":800,"height":64,"backgroundColor":"#16162a","fillStyle":"solid","strokeColor":"#2a2a4a","strokeWidth":1},
{"type":"text","id":"nav-logo","x":26,"y":22,"text":"Logo","fontSize":20,"strokeColor":"#e5e5e5"},
{"type":"text","id":"nav-link1","x":580,"y":24,"text":"Features","fontSize":16,"strokeColor":"#a0a0a0"},
{"type":"text","id":"nav-link2","x":670,"y":24,"text":"Pricing","fontSize":16,"strokeColor":"#a0a0a0"},
{"type":"rectangle","id":"nav-cta","x":740,"y":16,"width":80,"height":36,"backgroundColor":"#4a9eed","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3},"label":{"text":"Sign Up","fontSize":14,"strokeColor":"#ffffff"}}
```

### Mobile Tab Bar (375px wide, 5 tabs)

**Wireframe:**
```json
{"type":"rectangle","id":"tabbar","x":0,"y":762,"width":375,"height":50,"backgroundColor":"#f8f8f8","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1},
{"type":"text","id":"tab1","x":22,"y":774,"text":"Home","fontSize":14,"strokeColor":"#757575"},
{"type":"text","id":"tab2","x":90,"y":774,"text":"Search","fontSize":14,"strokeColor":"#757575"},
{"type":"text","id":"tab3","x":163,"y":774,"text":"Add","fontSize":14,"strokeColor":"#4a9eed"},
{"type":"text","id":"tab4","x":238,"y":774,"text":"Inbox","fontSize":14,"strokeColor":"#757575"},
{"type":"text","id":"tab5","x":310,"y":774,"text":"Profile","fontSize":14,"strokeColor":"#757575"}
```

---

## Content Components

### Card (280x auto, phi-spaced)

**Wireframe:**
```json
{"type":"rectangle","id":"card","x":0,"y":0,"width":280,"height":200,"backgroundColor":"#fafafa","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3}},
{"type":"rectangle","id":"card-img","x":10,"y":10,"width":260,"height":100,"backgroundColor":"#e8e8e8","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Image","fontSize":16,"strokeColor":"#b0b0b0"}},
{"type":"text","id":"card-title","x":26,"y":124,"text":"Card Title","fontSize":20,"strokeColor":"#333333"},
{"type":"text","id":"card-desc","x":26,"y":152,"text":"Description text goes here...","fontSize":14,"strokeColor":"#757575"}
```

**Mockup (light):**
```json
{"type":"rectangle","id":"card","x":0,"y":0,"width":280,"height":200,"backgroundColor":"#ffffff","fillStyle":"solid","strokeColor":"#e5e5e5","strokeWidth":1,"roundness":{"type":3}},
{"type":"rectangle","id":"card-img","x":10,"y":10,"width":260,"height":100,"backgroundColor":"#dbe4ff","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3},"label":{"text":"Product Image","fontSize":16,"strokeColor":"#4a69a5"}},
{"type":"text","id":"card-title","x":26,"y":124,"text":"Product Name","fontSize":20,"strokeColor":"#1e1e1e"},
{"type":"text","id":"card-desc","x":26,"y":152,"text":"Brief description of the item","fontSize":14,"strokeColor":"#555555"}
```

### List Item (full-width, 68px height = phi 3xl)

**Wireframe:**
```json
{"type":"rectangle","id":"list-item","x":0,"y":0,"width":340,"height":68,"backgroundColor":"transparent","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0},
{"type":"ellipse","id":"list-avatar","x":16,"y":14,"width":40,"height":40,"backgroundColor":"#e0e0e0","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1},
{"type":"text","id":"list-title","x":72,"y":18,"text":"List Item Title","fontSize":16,"strokeColor":"#333333"},
{"type":"text","id":"list-sub","x":72,"y":40,"text":"Secondary description","fontSize":14,"strokeColor":"#757575"},
{"type":"arrow","id":"list-divider","x":16,"y":68,"width":308,"height":0,"points":[[0,0],[308,0]],"strokeColor":"#e0e0e0","strokeWidth":1,"endArrowhead":null}
```

---

## Form Components

### Text Input (full-width, 42px height = phi 2xl)

**Wireframe:**
```json
{"type":"rectangle","id":"input","x":0,"y":0,"width":300,"height":42,"backgroundColor":"#ffffff","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Placeholder text...","fontSize":14,"strokeColor":"#b0b0b0"}},
{"type":"text","id":"input-label","x":0,"y":-22,"text":"Label","fontSize":14,"strokeColor":"#555555"}
```

**Mockup (focused state):**
```json
{"type":"rectangle","id":"input","x":0,"y":0,"width":300,"height":42,"backgroundColor":"#ffffff","fillStyle":"solid","strokeColor":"#4a9eed","strokeWidth":2,"roundness":{"type":3},"label":{"text":"user@example.com","fontSize":14,"strokeColor":"#1e1e1e"}},
{"type":"text","id":"input-label","x":0,"y":-22,"text":"Email","fontSize":14,"strokeColor":"#4a9eed"}
```

### Button (3 sizes: sm/md/lg)

**Small (120x36, phi sm/md padding):**
```json
{"type":"rectangle","id":"btn-sm","x":0,"y":0,"width":120,"height":36,"backgroundColor":"#d0d0d0","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Cancel","fontSize":14}}
```

**Medium (160x42, phi sm/lg padding) — default:**
```json
{"type":"rectangle","id":"btn-md","x":0,"y":0,"width":160,"height":42,"backgroundColor":"#4a9eed","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3},"label":{"text":"Continue","fontSize":16,"strokeColor":"#ffffff"}}
```

**Large (200x52, phi md/xl padding):**
```json
{"type":"rectangle","id":"btn-lg","x":0,"y":0,"width":200,"height":52,"backgroundColor":"#4a9eed","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3},"label":{"text":"Get Started","fontSize":18,"strokeColor":"#ffffff"}}
```

**Outline variant:**
```json
{"type":"rectangle","id":"btn-outline","x":0,"y":0,"width":160,"height":42,"backgroundColor":"transparent","fillStyle":"solid","strokeColor":"#4a9eed","strokeWidth":2,"roundness":{"type":3},"label":{"text":"Learn More","fontSize":16,"strokeColor":"#4a9eed"}}
```

---

## Overlay Components

### Modal Dialog (480x auto, centered)

**Wireframe:**
```json
{"type":"rectangle","id":"modal-overlay","x":0,"y":0,"width":800,"height":600,"backgroundColor":"#000000","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"opacity":30},
{"type":"rectangle","id":"modal","x":160,"y":100,"width":480,"height":360,"backgroundColor":"#ffffff","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3}},
{"type":"text","id":"modal-title","x":202,"y":140,"text":"Modal Title","fontSize":24,"strokeColor":"#333333"},
{"type":"text","id":"modal-body","x":202,"y":180,"text":"Modal content goes here. This is where\nyou put the main message or form.","fontSize":14,"strokeColor":"#555555"},
{"type":"rectangle","id":"modal-cancel","x":340,"y":390,"width":120,"height":42,"backgroundColor":"#f0f0f0","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Cancel","fontSize":16}},
{"type":"rectangle","id":"modal-confirm","x":476,"y":390,"width":120,"height":42,"backgroundColor":"#4a9eed","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0,"roundness":{"type":3},"label":{"text":"Confirm","fontSize":16,"strokeColor":"#ffffff"}}
```

---

## Layout Patterns

### Hero Section (full-width, phi 4xl vertical padding)

**Wireframe:**
```json
{"type":"rectangle","id":"hero","x":0,"y":0,"width":800,"height":400,"backgroundColor":"#f5f5f5","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0},
{"type":"text","id":"hero-title","x":100,"y":110,"text":"Hero Headline Here","fontSize":36,"strokeColor":"#333333"},
{"type":"text","id":"hero-sub","x":100,"y":160,"text":"A compelling subheadline that explains the value\nproposition in one or two lines.","fontSize":16,"strokeColor":"#757575"},
{"type":"rectangle","id":"hero-cta","x":100,"y":220,"width":200,"height":52,"backgroundColor":"#d0d0d0","fillStyle":"solid","strokeColor":"#b0b0b0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Get Started","fontSize":18}}
```

### 2-Column Golden Split (61.8% / 38.2%)

For an 800px container:
- Left column: 0 to 494px (61.8%)
- Gap: `xl` (26px)
- Right column: 520 to 800px (38.2%)

```json
{"type":"rectangle","id":"col-left","x":0,"y":0,"width":494,"height":400,"backgroundColor":"#f0f4ff","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"opacity":40,"label":{"text":"Main Content (61.8%)","fontSize":16,"strokeColor":"#757575"}},
{"type":"rectangle","id":"col-right","x":520,"y":0,"width":280,"height":400,"backgroundColor":"#f0fff4","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"opacity":40,"label":{"text":"Sidebar (38.2%)","fontSize":16,"strokeColor":"#757575"}}
```

### 3-Column Equal Grid (26px gaps)

For an 800px container with `xl` (26px) gaps:
- Column width: (800 - 2*26) / 3 = 249px

```json
{"type":"rectangle","id":"col1","x":0,"y":0,"width":249,"height":300,"backgroundColor":"#fafafa","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Column 1","fontSize":16,"strokeColor":"#757575"}},
{"type":"rectangle","id":"col2","x":275,"y":0,"width":249,"height":300,"backgroundColor":"#fafafa","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Column 2","fontSize":16,"strokeColor":"#757575"}},
{"type":"rectangle","id":"col3","x":550,"y":0,"width":249,"height":300,"backgroundColor":"#fafafa","fillStyle":"solid","strokeColor":"#d0d0d0","strokeWidth":1,"roundness":{"type":3},"label":{"text":"Column 3","fontSize":16,"strokeColor":"#757575"}}
```

---

## Annotation Elements

### Spacing Annotation Arrow (shows phi token value)

```json
{"type":"arrow","id":"spacing-ann","x":0,"y":0,"width":0,"height":42,"points":[[0,0],[0,42]],"strokeColor":"#ef4444","strokeWidth":1,"strokeStyle":"dashed","endArrowhead":"bar","startArrowhead":"bar"},
{"type":"text","id":"spacing-label","x":8,"y":16,"text":"2xl (42px)","fontSize":14,"strokeColor":"#ef4444"}
```

### Horizontal spacing:

```json
{"type":"arrow","id":"h-spacing","x":0,"y":0,"width":26,"height":0,"points":[[0,0],[26,0]],"strokeColor":"#ef4444","strokeWidth":1,"strokeStyle":"dashed","endArrowhead":"bar","startArrowhead":"bar"},
{"type":"text","id":"h-spacing-label","x":4,"y":-18,"text":"xl (26px)","fontSize":14,"strokeColor":"#ef4444"}
```

---

## Background Bases

### Light Mode Base

```json
{"type":"rectangle","id":"lightbg","x":-4000,"y":-3000,"width":10000,"height":7500,"backgroundColor":"#ffffff","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0}
```

### Dark Mode Base

```json
{"type":"rectangle","id":"darkbg","x":-4000,"y":-3000,"width":10000,"height":7500,"backgroundColor":"#1a1a2e","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0}
```

### Warm Light Base

```json
{"type":"rectangle","id":"warmbg","x":-4000,"y":-3000,"width":10000,"height":7500,"backgroundColor":"#fefcf8","fillStyle":"solid","strokeColor":"transparent","strokeWidth":0}
```
