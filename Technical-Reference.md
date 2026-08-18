# Technical Reference

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────┐
│                    TwelveToneMatrix Class                     │
├─────────────────────────────────────────────────────────────┤
│  Fields                                                      │
│  ├── chromaticPitches: Object[12]  // Pitch name lookup      │
│  └── originalRow: Object[12]       // User-defined tone row  │
├─────────────────────────────────────────────────────────────┤
│  Methods                                                     │
│  ├── main(String[])              // Entry point              │
│  ├── getPichClassOriginalRow()   // Note → Pitch Class       │
│  ├── getTwelveToneMatrix()       // Matrix Generation        │
│  ├── displayPitchClassMatrix()   // Output: Numbers (0-11)   │
│  └── displayPitchNotesMatrix()   // Output: Note Names       │
└─────────────────────────────────────────────────────────────┘
```

## Data Flow

```
User Tone Row (12 notes)
         │
         ▼
┌────────────────────────┐
│ getPichClassOriginalRow│  ──►  Pitch Class Array [0-11]
│ (Note Name → Integer)  │
└────────────────────────┘
         │
         ▼
┌────────────────────────┐
│   getTwelveToneMatrix  │  ──►  12×12 Matrix (Object[][])
│  (Modular Arithmetic)  │
└────────────────────────┘
         │
         ├──────────────────┬──────────────────┐
         ▼                  ▼                  ▼
┌─────────────────┐ ┌─────────────────┐ ┌─────────────────┐
│displayPitchClass│ │displayPitchNotes│ │  (Future Ext.)  │
│    Matrix()     │ │    Matrix()     │ │  Export/Serialize
└─────────────────┘ └─────────────────┘ └─────────────────┘
```

## Class: `TwelveToneMatrix`

### Fields

#### `chromaticPitches`
```java
public Object chromaticPitches[] = {"C","C#","D","D#","E","F","F#","G","G#","A","A#","B"};
```
Lookup array mapping pitch class integers (0–11) to sharp notation note names.

#### `originalRow`
```java
public Object originalRow[] = {"D","C#","A","A#","F","D#","E","C","G#","G","F#","B"};
```
User-defined 12-tone row (Prime form P₀). Must be permutation of `chromaticPitches`.

### Constructor

#### `TwelveToneMatrix()`
```java
public TwelveToneMatrix()
```
Computes and displays matrix for current `originalRow`. Side effect: prints to `System.out`.

### Methods

#### `getPichClassOriginalRow(Object[] chromaticPitches, Object[] originalRow)`
Converts note names to pitch class integers (0–11).

**Parameters:**
- `chromaticPitches` — 12 note names in chromatic order
- `originalRow` — 12-note tone row to convert

**Returns:** `Object[12]` — Pitch class integers as Objects

**Algorithm:** O(144) nested loop matching

#### `getTwelveToneMatrix(Object[] pitchClassRow)`
Generates complete 12×12 matrix from pitch class row.

**Parameters:**
- `pitchClassRow` — 12-element pitch class array (0–11)

**Returns:** `Object[12][12]` — Complete matrix

**Algorithm:**
```java
// Row 0: Prime
matrix[0][j] = pitchClassRow[j]

// Column 0: Inversion
for i = 1..11:
    value = 12 - matrix[0][i]
    matrix[i][0] = value >= 12 ? value % 12 : value

// Remaining: Transposition
for i = 1..11:
    for j = 1..11:
        value = matrix[i][0] + matrix[0][j]
        matrix[i][j] = value >= 12 ? value % 12 : value
```

**Properties:** Latin square — each row/column contains 0–11 exactly once

#### `displayPitchClassMatrix(Object[][] matrix)`
Prints matrix as pitch class integers (0–11) to stdout.

#### `displayPitchNotesMatrix(Object[][] matrix)`
Prints matrix as note names using `chromaticPitches` lookup.

### Main Method

```java
public static void main(String args[]) {
    new TwelveToneMatrix();
}
```
Entry point — triggers automatic computation and display.

## Usage Patterns

### Pattern 1: Default Execution
```java
new TwelveToneMatrix(); // Uses default originalRow
```

### Pattern 2: Custom Row (Edit Source)
```java
TwelveToneMatrix matrix = new TwelveToneMatrix();
matrix.originalRow = new Object[]{"F","E","C","A","G","D","B","A#","D#","C#","G#","F#"};
new TwelveToneMatrix();
```

### Pattern 3: Programmatic Access
```java
TwelveToneMatrix matrix = new TwelveToneMatrix();
Object[] pc = matrix.getPichClassOriginalRow(matrix.chromaticPitches, matrix.originalRow);
Object[][] m = matrix.getTwelveToneMatrix(pc);
// Custom analysis...
matrix.displayPitchClassMatrix(m);
```

### Pattern 4: Batch Processing
```java
for (Object[] row : rows) {
    Object[] pc = matrix.getPichClassOriginalRow(matrix.chromaticPitches, row);
    Object[][] m = matrix.getTwelveToneMatrix(pc);
    // Process m...
}
```

## Matrix Forms Access

| Form | Notation | Matrix Access |
|------|----------|---------------|
| **Prime** | P₀–P₁₁ | `matrix[0][*]` to `matrix[11][*]` (rows, L→R) |
| **Inversion** | I₀–I₁₁ | `matrix[*][0]` to `matrix[*][11]` (cols, T→B) |
| **Retrograde** | R₀–R₁₁ | `matrix[0][11..0]` to `matrix[11][11..0]` (rows, R→L) |
| **Retrograde Inversion** | RI₀–RI₁₁ | `matrix[11..0][0]` to `matrix[11..0][11]` (cols, B→T) |

## Mathematical Properties

- **Modulo 12 Arithmetic**: All operations in ℤ₁₂
- **Latin Square**: Each row/column = permutation of 0–11
- **Transposition**: Row i = P₀ transposed by `matrix[i][0]` semitones
- **Inversion Symmetry**: `matrix[i][j] + matrix[11-i][11-j] ≡ 0 (mod 12)`

## Known Limitations

| Issue | Description |
|-------|-------------|
| No validation | Duplicate notes, invalid names, wrong length fail silently |
| Sharp only | No enharmonic support (Db, Eb, Gb, Ab, Bb) |
| Raw types | Uses `Object[]` instead of generics (legacy Java 2016) |
| Console only | No file export, serialization, or GUI |
| Single row | No multi-row comparison or analysis |

## Performance

| Metric | Value |
|--------|-------|
| Compile time | ~50ms |
| Execution time | <5ms |
| Memory | <1MB heap |
| Thread safety | N/A (single-threaded) |

## Extensibility Points

1. **Input**: Add CLI args, file input, GUI
2. **Output**: JSON, MusicXML, MIDI, CSV export
3. **Algorithm**: Combinatoriality, all-interval rows, invariance detection
4. **Build**: Maven/Gradle, JAR packaging, native image
5. **Testing**: JUnit 5 test suite

See [Building & Testing](Building-Testing) for development setup.