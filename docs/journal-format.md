# Journal Format

Structure for learning journal entries.

## Entry Frontmatter

```yaml
---
date: 2024-01-15
week: 3
title: "Intervals on the Fretboard"
concepts:
  - minor thirds
  - major thirds
  - interval shapes
recordings:
  - intervals-practice.mp3
strudel:
  - thirds-pattern.txt
---
```

## Required Fields

| Field   | Type   | Description             |
| ------- | ------ | ----------------------- |
| `date`  | date   | Entry date (YYYY-MM-DD) |
| `week`  | number | Curriculum week (1-12)  |
| `title` | string | Descriptive title       |

## Optional Fields

| Field          | Type     | Description                  |
| -------------- | -------- | ---------------------------- |
| `concepts`     | string[] | Theory concepts covered      |
| `recordings`   | string[] | Audio file references        |
| `strudel`      | string[] | Code snippet references      |
| `guitar-focus` | string   | Specific technique practiced |
| `breakthrough` | boolean  | Mark significant insights    |

## Entry Sections

### Theory Learned

What concepts were studied. Keep it concrete:

```markdown
## Theory

Today: minor and major thirds.

- Minor third = 3 semitones (C to Eb)
- Major third = 4 semitones (C to E)
- On guitar: minor third is 3 frets, major third is 4 frets on same string
```

### Guitar Practice

What was physically practiced:

```markdown
## Guitar

Practiced finding thirds from any note on strings 5 and 6.

Starting note → minor third (3 frets up) → major third (4 frets up)

<fretboard-diagram scale="thirds-from-A" position="5"></fretboard-diagram>

Struggled with: quickly identifying whether a third is major or minor by ear.
```

### Algorithmic Exploration

Code experiments:

```markdown
## Strudel

Explored thirds in Strudel:

<strudel-embed>
note("c3 [eb3 e3]").s("piano")
</strudel-embed>

The `[eb3 e3]` plays minor then major third in sequence - makes the color difference
obvious.
```

### Connections

How the three pillars connected today:

```markdown
## Connections

Hearing thirds in Strudel with different timbres helped me recognize them on guitar.
The piano sound makes the "sad/happy" quality of minor/major very clear. Now I can
hear it in my acoustic playing too.

Next: use Strudel to generate random interval quizzes, then identify them on guitar.
```

## Multimedia Guidelines

### Audio Embeds

```markdown
<audio-player src="./recordings/2024-01-15-thirds.mp3">
  Practice recording: identifying thirds
</audio-player>
```

### Code Snippets

For runnable Strudel:

```markdown
<strudel-embed>
// code here
</strudel-embed>
```

For reference only:

```markdown
<strudel-embed readonly>
// code here
</strudel-embed>
```

### Diagrams

```markdown
<fretboard-diagram
  scale="major"
  root="G"
  position="3"
  highlight="3,5,7"> </fretboard-diagram>
```

## File Organization

```
entries/
├── week-01/
│   ├── 2024-01-01-getting-started.md
│   ├── 2024-01-03-first-patterns.md
│   └── recordings/
│       └── open-chords.mp3
├── week-02/
│   └── ...
```

Keep recordings with their entries for easy reference.
