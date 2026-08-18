# Getting Started

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Java JDK** | 8 or higher | Tested on 8, 11, 17, 21 (LTS) |
| **OS** | Windows / Linux / macOS | Cross-platform |

Verify installation:
```bash
java -version
javac -version
```

## Installation

### Option 1: Git Clone (Recommended)
```bash
git clone https://github.com/etemigarba/12-Tone-Matrix.git
cd 12-Tone-Matrix
```

### Option 2: Download ZIP
1. Visit https://github.com/etemigarba/12-Tone-Matrix
2. Click **Code** → **Download ZIP**
3. Extract and navigate to folder

## Compilation & Execution

### Windows (Batch Script)
```cmd
TwelveToneMatrix.bat
```
The script compiles with warnings enabled and runs the application.

### All Platforms (Manual)
```bash
# Compile with recommended warnings
javac -Xlint:deprecation -Xlint:unchecked TwelveToneMatrix.java

# Run
java TwelveToneMatrix
```

### Expected Output
```
Displaying the Pitch Class: 
2 1 9 10 5 3 4 0 8 7 6 11 
10 11 7 8 3 1 2 10 6 5 4 9 
... (12 rows total)

Displaying the Pitch Notes: 
D C# A A# F D# E C G# G F# B 
A# B F# G C A A# F# D# D C# G 
... (12 rows total)
```

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `javac: command not found` | Install JDK (not just JRE); add to PATH |
| `Error: Could not find or load main class` | Run from project directory after compilation |
| `Unchecked or unsafe operations` warnings | Normal for legacy `Object[]` code; ignore or refactor |
| Note names not recognized (e.g., "Db") | Use sharp notation only (C#, D#, F#, G#, A#) |

## IDE Support

| IDE | Setup |
|-----|-------|
| **IntelliJ IDEA** | File → Open → Select folder → Run `main()` |
| **Eclipse** | Import → Existing Projects → Run As → Java Application |
| **VS Code** | Open folder → Java Extension Pack → Click ▶️ above `main()` |

No build configuration needed — single file, no dependencies.

## Next Steps

- [User Guide](User-Guide) — Understand the musical theory and output
- [Technical Reference](Technical-Reference) — API and architecture details
- [Theory](Theory) — Twelve-tone composition background