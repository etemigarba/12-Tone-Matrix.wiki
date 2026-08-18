# Theory & Reference

## Twelve-Tone Theory

### Historical Context
- **1923**: Arnold Schoenberg publishes *Suite for Piano, Op. 25* — first twelve-tone work
- **1920s–30s**: Development by Schoenberg, Berg, Webern (Second Viennese School)
- **1950s**: Milton Babbitt formalizes the matrix (Babbitt Square)
- **Present**: Foundation of serialism and atonal composition

### Core Concepts

#### Pitch Class
- 12 pitch classes: C=0, C#=1, D=2, D#=3, E=4, F=5, F#=6, G=7, G#=8, A=9, A#=10, B=11
- Octave equivalence: C₄ and C₅ are same pitch class (0)
- Notation: Integer 0–11 (modulo 12 arithmetic)

#### Tone Row (Series)
- Ordered sequence of all 12 pitch classes, each exactly once
- Prime form (P₀) = original ordering
- Basis for all transformations

#### Four Transformations
| Form | Symbol | Description |
|------|--------|-------------|
| **Prime** | P | Original row, transposed |
| **Inversion** | I | Intervals mirrored (up↔down) |
| **Retrograde** | R | Row reversed (right→left) |
| **Retrograde Inversion** | RI | Inversion reversed (bottom→top) |

### The Matrix (Babbitt Square)

12×12 grid containing all 48 row forms:
- **Rows 0–11**: Prime forms P₀–P₁₁ (transpositions)
- **Columns 0–11**: Inversion forms I₀–I₁₁ (transpositions)
- **Row i, reversed**: Retrograde Rᵢ
- **Column j, reversed**: Retrograde Inversion RIⱼ

**Construction**:
1. Row 0 = P₀ (prime)
2. Column 0 = I₀ (inversion: 12 - P₀[i] mod 12)
3. Cell[i][j] = (Column 0[i] + Row 0[j]) mod 12

**Property**: Latin square — every row and column is a permutation of 0–11.

### Advanced Concepts

#### Combinatoriality
Hexachords (first/last 6 notes) combine to form aggregates without duplication.

#### Invariance
Segments that remain identical under transformation (e.g., P₀ = RIₖ).

#### All-Interval Rows
Rows containing all 11 intervals (1–11 semitones) exactly once.

## Tone Row Library

### Format for Java
```java
{"Note1","Note2","Note3","Note4","Note5","Note6",
 "Note7","Note8","Note9","Note10","Note11","Note12"}
```

### Famous Rows

| Composer | Work | Row |
|----------|------|-----|
| **Schoenberg** | Op. 23 (Waltz) | `{"C#","A","B","G#","E","D#","F#","G","D","F","C","A#"}` |
| **Schoenberg** | Op. 25 (Suite) | `{"E","F","G","D#","F#","C#","G#","A","C","B","D","A#"}` |
| **Schoenberg** | Op. 29 (Phantasy) | `{"D","C#","A","A#","F","D#","E","C","G#","G","F#","B"}` *(default)* |
| **Webern** | Op. 17 (Chamber) | `{"B","Bb","G","E","F","D","C#","A","C","Eb","F#","D#"}` |
| **Webern** | Op. 21 (Symphony) | `{"C","D","F","A#","G#","A","E","G","F#","C#","D#","B"}` |
| **Webern** | Op. 28 (Cantata) | `{"F","E","C","A","G","D","B","A#","D#","C#","G#","F#"}` |
| **Berg** | Violin Concerto | `{"G","B","D","F","A","C","E","G#","B","C#","D#","F#"}` |
| **Berg** | Lyric Suite | `{"F","E","C","A","G","D","B","A#","D#","C#","G#","F#"}` |
| **Berg** | Lulu | `{"Bb","D","Eb","F#","G","B","A","C","E","F","Ab","C#"}` |
| **Stravinsky** | In Memoriam Dylan Thomas | `{"C","D#","E","G","A","B","C#","D","F","F#","G#","A#"}` |
| **Stravinsky** | Threni | `{"G","F#","E","D#","C#","C","B","Bb","A","Ab","G#","F"}` |

## Mathematical Foundations

### Modular Arithmetic (ℤ₁₂)
- Addition: (a + b) mod 12
- Subtraction: (a - b + 12) mod 12
- Inversion: (12 - a) mod 12

### Group Theory
- Pitch classes form cyclic group C₁₂ under addition mod 12
- Transposition = group translation
- Inversion = group automorphism (x ↦ -x)

### Interval Vectors
6-element vector counting interval classes 1–6 in a set.

### Latin Square Properties
- Order 12 Latin square
- Each symbol (0–11) appears exactly once per row/column
- Orthogonal to its transpose (inversion symmetry)

### Further Reading
- Whittall, A. (2008). *The Cambridge Introduction to Serialism*
- Straus, J. N. (2016). *Introduction to Post-Tonal Theory* (4th ed.)
- Babbitt, M. (1955). "Twelve-Tone Rhythmic Structure"
- Mead, A. (1994). *An Introduction to the Music of Milton Babbitt*