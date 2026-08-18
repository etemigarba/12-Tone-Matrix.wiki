# Development

## ⚠️ Permission Required

**This project is the intellectual property of Ethereal Multimedia Technology.**

> ANY contribution, adoption, editing, refactoring, forking, or redistribution REQUIRES EXPLICIT WRITTEN PERMISSION from Ethereal Multimedia Technology.

Unauthorized contributions will be rejected.

## Development Setup

### Prerequisites
- Java JDK 8+ (see [Dependencies](Dependencies))
- Git
- IDE: IntelliJ IDEA, Eclipse, or VS Code

### Local Workflow
```bash
# 1. Clone WITH permission
git clone https://github.com/etemigarba/12-Tone-Matrix.git

# 2. Create feature branch
git checkout -b feature/your-feature

# 3. Make changes to TwelveToneMatrix.java

# 4. Compile and test
javac -Xlint:deprecation -Xlint:unchecked TwelveToneMatrix.java
java TwelveToneMatrix

# 5. Commit
git add TwelveToneMatrix.java
git commit -m "feat: descriptive message"

# 6. Push and create PR (requires permission)
git push origin feature/your-feature
```

## Code Standards

### Java Style (Legacy → Modern)
```java
// Current (legacy 2016)
public Object[] getPichClassOriginalRow(Object[] chromaticPitches, Object[] originalRow)

// Preferred for new code
public List<Integer> getPitchClassRow(String[] chromatic, String[] row)
```

### Naming Conventions
| Element | Convention | Example |
|---------|------------|---------|
| Classes | PascalCase | `TwelveToneMatrix` |
| Methods | camelCase | `getTwelveToneMatrix` |
| Fields | camelCase | `originalRow` |
| Constants | UPPER_SNAKE_CASE | `CHROMATIC_PITCHES` |

### Quality Requirements
- Javadoc for public methods
- Input validation on all public methods
- Descriptive exceptions (no silent failures)
- Unit tests for new functionality

## Contribution Types

| Type | Permission | Review |
|------|------------|--------|
| Bug fixes | Explicit | Algorithm correctness |
| Enhancements | Explicit + design approval | Architecture review |
| Documentation | Explicit | Accuracy, completeness |
| Refactoring | Explicit + architecture review | Backward compatibility |
| Tests | Explicit | Coverage, correctness |

## Pull Request Process

1. Obtain written permission from Ethereal Multimedia Technology
2. Discuss/approve issue (for features)
3. Sign CLA if required
4. Develop on feature branch
5. Include tests and documentation updates
6. Submit PR with permission documentation
7. Pass all CI checks (GitHub Actions)

## Testing Requirements

**Current State**: No tests exist.

**Required for contributions:**
```java
// Example test structure (JUnit 5)
@Test
void testDefaultRowGeneratesValidMatrix() {
    TwelveToneMatrix matrix = new TwelveToneMatrix();
    Object[] pc = matrix.getPichClassOriginalRow(
        matrix.chromaticPitches, matrix.originalRow
    );
    Object[][] m = matrix.getTwelveToneMatrix(pc);
    
    assertEquals(12, m.length);
    assertEquals(12, m[0].length);
    
    // Each row must be a permutation of 0-11
    for (Object[] row : m) {
        Set<Object> unique = new HashSet<>(Arrays.asList(row));
        assertEquals(12, unique.size());
    }
}

@Test
void testInversionColumnCorrect() {
    // Verify column 0 = inversion of row 0
}

@Test
void testLatinSquareProperty() {
    // Each row and column contains each pitch class exactly once
}
```

## Documentation Standards

Update these files for any change:

| Change Type | Files to Update |
|-------------|-----------------|
| New method | `docs/api-reference.md`, Javadoc |
| Algorithm change | `docs/architecture.md`, `README.md` |
| New feature | `docs/getting-started.md`, `README.md` |
| Bug fix | `CHANGELOG.md` |
| Configuration | `DEPENDENCIES.md` |

## Versioning

**Semantic Versioning** (MAJOR.MINOR.PATCH):

| Version | When |
|---------|------|
| MAJOR | Breaking API/algorithm changes |
| MINOR | New features (backward compatible) |
| PATCH | Bug fixes, docs, refactoring |

Current: **1.0.0** (2016)

## Release Process

1. Permission from Ethereal Multimedia Technology
2. Update `CHANGELOG.md`
3. Tag: `git tag -a vX.Y.Z -m "Release vX.Y.Z"`
4. Build artifacts (if applicable)
5. Publish with approval

## Development History

### Timeline (2016)
| Date | Version | File | Notes |
|------|---------|------|-------|
| 2016-03-26 12:05 | v0.0 | `Archive/TwelveToneMatrix - Copy.java` | Prototype |
| 2016-03-26 15:20 | v0.1 | `Archive/TwelveToneMatrix - Copy (2).java` | Pitch class conversion |
| 2016-03-26 16:18 | v0.2 | `Archive/TwelveToneMatrix - Copy (3).java` | Matrix generation |
| 2016-04-08 20:46 | v0.4 | `Archive/TwelveToneMatrix - Copy (4).java` | Final dev version |
| 2016-04-08 22:01 | v1.0.0 | `TwelveToneMatrix.java` | **Release** |
| 2026-08-18 | — | Repository | GitHub publication |

See [CHANGELOG.md](../CHANGELOG.md) for details.

## Building & Testing

See [Building & Testing](Building-Testing) for CI/CD, IDE setup, and Docker.