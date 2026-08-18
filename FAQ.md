# Frequently Asked Questions

## General

### What is the 12 Tone Matrix?
A Java implementation of the **Twelve-Tone Matrix** (Babbitt Square) — a mathematical tool for twelve-tone serial composition developed from Arnold Schoenberg's method.

### Who owns this code?
**Ethereal Multimedia Technology** — all rights reserved. Explicit permission required for any adoption, editing, refactoring, or redistribution.

### Is this open source?
**No** — this is proprietary software with a restrictive license. Educational/personal use permitted; commercial use requires separate agreement.

### What version of Java do I need?
Java 8 or higher (tested on 8, 11, 17, 21).

## Usage

### Why does it only use sharps (C#, D#) not flats (Db, Eb)?
The `chromaticPitches` array only defines sharp notation. To support flats, you'd need to extend the lookup array and add enharmonic equivalence handling.

### Can I save the matrix to a file?
Not currently — output is console-only. You can redirect output: `java TwelveToneMatrix > matrix.txt`

### Is there a GUI version?
No — this is a console application. A GUI would require significant refactoring (Swing/JavaFX/Web).

### How do I use a different tone row?
Edit `TwelveToneMatrix.java` line 13:
```java
public Object originalRow[] = {"F","E","C","A","G","D","B","A#","D#","C#","G#","F#"};
```
Then recompile: `javac TwelveToneMatrix.java && java TwelveToneMatrix`

### Why do I get "unchecked" warnings?
The code uses legacy `Object[]` arrays (Java 2016 style). This is expected. Fix: refactor to generics (`String[]`, `int[]`, `List<Integer>`).

### My custom row doesn't work — why?
Common issues:
- Not exactly 12 notes
- Duplicate notes (silent failure)
- Note names not in `chromaticPitches` (case-sensitive, sharps only)
- Wrong array syntax

## Technical

### Why a single class?
Simplicity for educational demonstration. The algorithm is self-contained.

### Why `Object[]` instead of `String[]` or `int[]`?
Legacy code from 2016. Modern refactor would use type-safe arrays.

### What algorithm does it use?
Modular arithmetic (mod 12):
1. Convert notes → pitch classes (0–11)
2. Row 0 = Prime (P₀)
3. Column 0 = Inversion: `12 - P₀[i] mod 12`
4. Matrix[i][j] = `(Column0[i] + Row0[j]) mod 12`

### Is the matrix mathematically correct?
Yes — it produces a valid Latin square where each row/column contains 0–11 exactly once, matching twelve-tone theory.

### Can I extend it for MusicXML/MIDI export?
Yes, with permission. Natural extension points: add `Exporter` interface, implement MusicXML/MIDI writers.

### Why no build tool (Maven/Gradle)?
Zero-configuration philosophy for 2016 educational code. Direct `javac` works everywhere.

## Development

### Can I contribute?
**Only with explicit written permission** from Ethereal Multimedia Technology. See [Development](Development) and [License & Legal](License-Legal).

### How do I report a bug?
Open a GitHub Issue (with permission) or contact Ethereal Multimedia Technology directly.

### What testing exists?
Currently **no automated tests**. Contributions adding features must include JUnit 5 tests.

### How do I run tests?
When tests exist: `java -jar junit-platform-console-standalone.jar --class-path . --scan-class-path`

## Licensing

### Can I use this in my music software?
**Only with explicit written permission** and a commercial license agreement.

### Can I fork for my own experiments?
**Only with explicit written permission** — even for private forks.

### What happens if I violate the license?
License terminates automatically. Must cease use and destroy all copies. Legal action possible.

### How do I request permission?
Contact Ethereal Multimedia Technology through official channels.

## Troubleshooting

### `Error: Could not find or load main class TwelveToneMatrix`
- Run from project directory
- Ensure `TwelveToneMatrix.class` exists (run `javac` first)
- Check classpath: `java -cp . TwelveToneMatrix`

### Output looks wrong / missing rows
- Verify `originalRow` has 12 unique notes from `chromaticPitches`
- Check for typos in note names (case-sensitive)

### Compilation fails
- Ensure JDK installed (not just JRE)
- Use Java 8+ syntax compatible with your JDK
- Try: `javac -target 8 -source 8 TwelveToneMatrix.java`

---

*Still have questions? See [Support](Support) or [License & Legal](License-Legal).*