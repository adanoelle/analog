# Design System

Visual language for the analog learning journal.

## Aesthetic Philosophy

This is an **arthouse journal** - both diary and academic publication, but creative.

### Core Qualities

- **Raw** - Unpolished, capturing learning as it happens
- **Improvisational** - Layouts feel composed in the moment
- **Immediate** - Writing that exists in a specific time
- **Self-referential** - Retrospectives create loops back through time
- **Breathing** - Generous negative space throughout

### What It Is Not

- Not a polished portfolio
- Not a corporate design system
- Not a template-driven blog
- Not optimized for "content"

Every spread is a **composition**, not a **template application**.

## Typography

### Hierarchy

The typographic system creates temporal depth through value (light/dark).

| Element | Value | Purpose |
|---------|-------|---------|
| Original essay | Near-black (`#1a1a1a`) | Primary voice, present when written |
| Reflection body | Medium gray (`#6b6b6b`) | Secondary voice, added later |
| Inline quotes | Dark (`#2d2d2d`) | References to original within reflection |
| Corrections | Muted rose (`#9d6b6b`) | Honest marking of error |
| Code | Monospace, own weight | Distinct from prose |
| Headings | Variable | Per-spread composition choice |

### Rationale

- **Original darker** - The initial thought has primacy. It was bold when written.
- **Reflection lighter** - Recedes like pencil annotation, commentary on the primary.
- **Quotes pull darker** - Creates visual thread, scannable references back.
- **Corrections in rose** - Honest without alarming. Says "I was wrong" without screaming.

### Scale Variation

Not all text is the same size. Within a spread:

- Pull quotes or key phrases can be larger
- Asides or tangents can be smaller
- Code can vary based on importance
- Essays can be set at different scales based on their weight

### Line Weight

Use weight variation to create emphasis and hierarchy:

- Regular weight for body text
- Light weight for reflections (reinforces the receding quality)
- Medium or bold for emphasis, sparingly
- Avoid heavy weights except for display type

### Typeface Direction

Not specified yet, but consider:

- Serif for essays (warmth, intimacy, the diary quality)
- Sans for interface/navigation elements
- Monospace for code (required)
- Possibly a display face for module titles

The combination should feel **literary but not precious**.

## Layout

### Philosophy

The layout is **collage/scrapbook** - elements placed with intention but not snapped
to a rigid grid. Each spread is manually composed.

### Principles

**Off-grid placement**
- Elements can sit at unexpected horizontal and vertical positions
- Not random - composed for balance
- Avoids the "everything aligned to the same left edge" default

**No rotation**
- Elements stay horizontal for readability
- The "randomness" comes from position, not angle

**Scale variation**
- Code blocks can be different sizes
- Images can be large or intimate
- White space is sized deliberately

**Generous negative space**
- The page breathes
- Content exists as islands in white space
- Density varies - some spreads sparse, some fuller
- Silence is part of the composition

### Spread Composition

Think of each spread as a **designed artifact**:

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│                                                             │
│        ┌──────────────────┐                                 │
│        │   Mini Essay     │                                 │
│        │   (dark text)    │                                 │
│        └──────────────────┘                                 │
│                                                             │
│                              ┌─────────────────────────┐    │
│                              │                         │    │
│                              │     Code Block          │    │
│                              │                         │    │
│                              └─────────────────────────┘    │
│                                                             │
│   ┌────────────────────────────┐                            │
│   │  Reflection (gray text)    │                            │
│   │  with <quote>darker</quote>│                            │
│   │  inline references         │                            │
│   └────────────────────────────┘                            │
│                                                             │
│                                        ┌──────────┐         │
│                                        │ Fretboard│         │
│                                        │ Diagram  │         │
│                                        └──────────┘         │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

Elements don't align. They exist in relationship to each other and to the white
space.

### Content Proximity

Elements near each other may or may not be related:

- An essay **can** comment on adjacent code
- An essay **can** exist independently, an ephemeral thought
- A diagram **can** illustrate the essay
- A diagram **can** be its own artifact

Proximity suggests relationship but doesn't require it.

## Color

### Palette

Minimal, value-driven:

| Role | Color | Hex |
|------|-------|-----|
| Text (primary) | Near-black | `#1a1a1a` |
| Text (secondary) | Warm dark gray | `#2d2d2d` |
| Text (tertiary) | Medium gray | `#6b6b6b` |
| Correction | Muted rose | `#9d6b6b` |
| Background | Off-white | `#fafafa` |
| Code background | Light warm gray | `#f5f3f0` |

### Accent

No bright accents. The rose for corrections is the only color departure.
Everything else lives in grayscale with warm undertones.

### Dark Mode

Consider inverting the value system while maintaining relationships:

- Original essays remain highest contrast
- Reflections remain lower contrast
- Corrections remain rose-tinted

## Components

### Mini Essay

```css
.mini-essay {
  color: var(--text-primary);
  font-family: var(--font-serif);
  max-width: 32rem;
  /* Position varies per spread */
}
```

### Retrospective

```css
.retrospective {
  color: var(--text-tertiary);
  font-family: var(--font-serif);
  font-weight: 300;
  max-width: 28rem;
}

.retrospective quote {
  color: var(--text-secondary);
}

.retrospective correction {
  color: var(--color-correction);
}
```

### Code Block

```css
.code-block {
  font-family: var(--font-mono);
  background: var(--bg-code);
  padding: 1.5rem;
  /* Size and position vary */
}
```

## Implementation Notes

### Manual Layout

Each spread requires manual composition. This could be implemented as:

- **Per-entry CSS** - Custom positioning rules per entry
- **Layout components** - Predefined compositions that can be selected
- **Visual editor** - Drag-and-drop positioning that generates CSS
- **CSS Grid with named areas** - Define areas per spread

The key constraint: **avoid a single repeating template**.

### Responsive Behavior

On smaller screens, the collage may need to linearize. Consider:

- Maintaining relative scale relationships
- Allowing more vertical stacking
- Preserving negative space even if reduced
- Keeping the typographic hierarchy intact

The small-screen version can be simpler while maintaining the same type system.

## References

Visual inspirations (not to copy, but for tone):

- Artist monographs with generous white space
- Literary journals with considered typography
- Zines with intentional placement
- Scientific notebooks with marginalia
- Commonplace books
