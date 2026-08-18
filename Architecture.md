# Architecture

## System Overview

The 12 Tone Matrix is a **single-class Java application** implementing the twelve-tone matrix algorithm. The architecture follows a simple procedural design within a single `TwelveToneMatrix` class.

## Design Decisions

| Decision | Rationale |
|----------|-----------|
| **Single class** | Simplicity for educational/demonstration purposes |
| **Object[] arrays** | Legacy Java 2016 style; flexibility over type safety |
| **Hardcoded defaults** | Public fields for easy modification without recompilation |
| **Console output** | No GUI, file I/O, or serialization — pure algorithmic demo |
| **Batch script** | Windows-targeted development environment (2016) |
| **No build tool** | Direct `javac` — zero configuration, zero dependencies |

## Algorithm Details

### Pitch Class Conversion (`getPichClassOriginalRow`)
```
Input: chromaticPitches = [C, C#, D, D#, E, F, F#, G, G#, A, A#, B]
Input: originalRow    = [D, C#, A, A#, F, D#, E, C, G#, G, F#, B]
Output: pitchClass    = [2, 1, 9, 10, 5, 3, 4, 0, 8, 7, 6, 11]

For each note in originalRow:
    Find index in chromaticPitches
    pitchClass[i] = index
```

### Matrix Generation (`getTwelveToneMatrix`)

**Step 1: Prime Row (Row 0)**
```
matrix[0][j] = pitchClass[j]  for j = 0..11
```

**Step 2: Inversion Column (Column 0)**
```
For i = 1..11:
    value = 12 - matrix[0][i]
    matrix[i][0] = value >= 12 ? value % 12 : value
```

**Step 3: Remaining Cells (Transposition)**
```
For i = 1..11:
    For j = 1..11:
        value = matrix[i][0] + matrix[0][j]
        matrix[i][j] = value >= 12 ? value % 12 : value
```

**Mathematical Foundation**: All operations in ℤ₁₂ (integers modulo 12)

## Extensibility Points

| Area | Current State | Extension Potential |
|------|---------------|---------------------|
| Input | Hardcoded array | CLI args, file input, GUI |
| Output | Console only | JSON, MusicXML, MIDI, PDF |
| Algorithm | Basic 12-tone | Combinatoriality, invariance |
| Build | Direct javac | Maven/Gradle, JAR, native |
| Testing | None | JUnit 5, property-based tests |

## Known Limitations

1. **No Input Validation** — Assumes valid 12-note permutation
2. **No Duplicate Detection** — Silent failure on repeated notes
3. **Case Sensitive** — `"C#"` ≠ `"c#"`
4. **Enharmonic Gaps** — No `Db`/`C#`, `Gb`/`F#` equivalence
4. **Single Row** — No multi-row support
5. **No Serialization** — Cannot save/load state
6. **Legacy Java** — Raw types, no generics, `Object[]`

## Performance Profile

| Metric | Value |
|--------|-------|
| Compilation | ~50ms |
| Execution | <5ms |
| Memory | <1MB |
| CPU | Negligible |

## Future Architecture

If evolving beyond demonstration:
1. **Modularize**: `PitchClass`, `ToneRow`, `Matrix`, `Renderer` classes
2. **Validate**: `ToneRowValidator` with completeness/duplicate checks
3. **Interfaces**: `MatrixRenderer`, `RowParser`, `Exporter`
4. **Build**: Maven/Gradle with proper dependencies
5. **Test**: JUnit 5 + property-based testing
6. **CLI**: Picocli for argument parsing
7. **Export**: Jackson (JSON), JAXB (XML), custom (MusicXML)