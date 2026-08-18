# User Guide

## Understanding the Twelve-Tone Matrix

The **Twelve-Tone Matrix** (also called the **Babbitt Square**) is a mathematical tool for **twelve-tone serial composition**, developed from Arnold Schoenberg's method of composing with twelve tones.

### Musical Theory Background

In twelve-tone technique:
- The 12 pitch classes (C, C#, D, D#, E, F, F#, G, G#, A, A#, B) are ordered into a **tone row**
- This row can be transformed in four ways:
  - **Prime (P)**: Original row, transposed to 12 pitch levels
  - **Inversion (I)**: Intervals reversed (up becomes down)
  - **Retrograde (R)**: Row played backwards
  - **Retrograde Inversion (RI)**: Inversion played backwards

The matrix displays all 48 forms (12 transpositions × 4 transformations) in a 12×12 grid.

## Default Tone Row

The built-in row (P₀):
```
D, C#, A, A#, F, D#, E, C, G#, G, F#, B
```

Pitch class mapping (C=0, C#=1, ..., B=11):
```
2, 1, 9, 10, 5, 3, 4, 0, 8, 7, 6, 11
```

## Reading the Output

### Pitch Class Matrix (Numbers 0–11)
Each row = transposition of Prime form (P₀–P₁₁)
Each column = transposition of Inversion form (I₀–I₁₁)

```
Row 0 (P₀):  2 1 9 10 5 3 4 0 8 7 6 11
Row 1 (P₁):  10 11 7 8 3 1 2 10 6 5 4 9
...
```

### Pitch Notes Matrix (Musical Notation)
Same matrix translated to note names:
```
Row 0: D C# A A# F D# E C G# G F# B
Row 1: A# B F# G C A A# F# D# D C# G
...
```

## Matrix Forms Reference

| Form | Notation | Matrix Location | Direction |
|------|----------|-----------------|-----------|
| **Prime** | P₀–P₁₁ | Rows 0–11 | Left → Right |
| **Inversion** | I₀–I₁₁ | Columns 0–11 | Top → Bottom |
| **Retrograde** | R₀–R₁₁ | Rows 0–11 | Right → Left |
| **Retrograde Inversion** | RI₀–RI₁₁ | Columns 0–11 | Bottom → Top |

## Customizing the Tone Row

### Method 1: Edit Source Code (Permanent)
Edit `TwelveToneMatrix.java` line 13:
```java
// Example: Alban Berg's Lyric Suite row
public Object originalRow[] = {"F","E","C","A","G","D","B","A#","D#","C#","G#","F#"};

// Example: Webern's Symphony Op. 21 row
public Object originalRow[] = {"C","D","F","A#","G#","A","E","G","F#","C#","D#","B"};
```
Then recompile: `javac TwelveToneMatrix.java && java TwelveToneMatrix`

### Method 2: Programmatic (Flexible)
```java
TwelveToneMatrix matrix = new TwelveToneMatrix();
matrix.originalRow = new Object[]{"C", "D", "E", "F#", "G#", "A#", "B", "A", "G", "F", "D#", "C#"};
Object[] pc = matrix.getPichClassOriginalRow(matrix.chromaticPitches, matrix.originalRow);
Object[][] m = matrix.getTwelveToneMatrix(pc);
matrix.displayPitchClassMatrix(m);
matrix.displayPitchNotesMatrix(m);
```

## Famous Tone Rows to Try

| Composer | Work | Tone Row (copy into Java) |
|----------|------|---------------------------|
| **Schoenberg** | Suite for Piano, Op. 25 | `{"E","F","G","D#","F#","C#","G#","A","C","B","D","A#"}` |
| **Webern** | Symphony, Op. 21 | `{"C","D","F","A#","G#","A","E","G","F#","C#","D#","B"}` |
| **Berg** | Violin Concerto | `{"G","B","D","F","A","C","E","G#","B","C#","D#","F#"}` |
| **Berg** | Lyric Suite | `{"F","E","C","A","G","D","B","A#","D#","C#","G#","F#"}` |
| **Stravinsky** | In Memoriam Dylan Thomas | `{"C","D#","E","G","A","B","C#","D","F","F#","G#","A#"}` |

**Requirements**: Exactly 12 notes, all from `chromaticPitches` (sharp notation only), no duplicates.

## Algorithm Overview

1. **Pitch Class Conversion**: Note names → integers 0–11
2. **Prime Row (Row 0)**: Direct mapping of input row
3. **Inversion Column (Column 0)**: `12 - Row[0][i] (mod 12)`
4. **Matrix Completion**: `M[i][j] = (M[i][0] + M[0][j]) mod 12`

**Property**: Each row and column contains all 12 pitch classes exactly once (Latin square).

## Limitations

- Sharp notation only (no flats: use C# not Db)
- No input validation (invalid notes produce null/errors)
- Console output only (no file export)
- Single hardcoded row per run

See [Technical Reference](Technical-Reference) for API details.