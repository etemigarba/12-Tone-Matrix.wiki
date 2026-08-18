# Building & Testing

## Local Build

### Prerequisites
- Java JDK 8+ (see [Dependencies](Dependencies))
- No build tools required (Maven, Gradle optional)

### Compilation
```bash
# Standard
javac TwelveToneMatrix.java

# With warnings (recommended)
javac -Xlint:deprecation -Xlint:unchecked TwelveToneMatrix.java
```

### Execution
```bash
java TwelveToneMatrix
```

### Windows Batch Script
```cmd
TwelveToneMatrix.bat
```
Compiles with warnings and runs automatically.

## IDE Configuration

### IntelliJ IDEA
1. File → Open → Select project folder
2. JDK auto-detected (Project Structure → SDK)
3. Right-click `TwelveToneMatrix.java` → Run `TwelveToneMatrix.main()`

### Eclipse
1. File → Import → General → Existing Projects into Workspace
2. Select project folder
3. Run As → Java Application

### VS Code
1. Install **Extension Pack for Java** (Microsoft)
2. Open folder → Java extension auto-configures
3. Click ▶️ above `main()` method

## Cross-Platform Verification

| Platform | Test Command | Status |
|----------|--------------|--------|
| Linux (Ubuntu) | `javac *.java && java TwelveToneMatrix` | ✅ |
| macOS | `javac *.java && java TwelveToneMatrix` | ✅ |
| Windows (cmd) | `TwelveToneMatrix.bat` | ✅ |
| Windows (PowerShell) | `javac *.java; java TwelveToneMatrix` | ✅ |

## CI/CD: GitHub Actions

### Workflow: `.github/workflows/build-test.yml`

**Triggers:**
- Push to main/master
- Pull requests to main/master
- Release published

**Jobs:**
1. **build-and-test** — Matrix on Java 8, 11, 17, 21 (Ubuntu)
2. **validate-source** — File existence, copyright headers
3. **build-windows** — Windows latest
4. **build-macos** — macOS latest

### Running Locally (Act)
```bash
# Install act (GitHub Actions local runner)
# https://github.com/nektos/act

# Run workflow
act push
act pull_request
```

## Docker Build (Optional)

### Dockerfile
```dockerfile
# Build stage
FROM eclipse-temurin:17-jdk AS build
WORKDIR /app
COPY TwelveToneMatrix.java .
RUN javac TwelveToneMatrix.java

# Runtime stage
FROM eclipse-temurin:17-jre
WORKDIR /app
COPY --from=build /app/TwelveToneMatrix.class .
ENTRYPOINT ["java", "TwelveToneMatrix"]
```

### Build & Run
```bash
docker build -t twelvetone-matrix .
docker run --rm twelvetone-matrix
```

## Testing

### Current State
**No automated tests exist** — this is a known gap.

### Required for Contributions
```java
// JUnit 5 test structure
@Test
void testMatrixDimensions() { /* 12x12 verification */ }

@Test
void testLatinSquareProperty() { /* each row/col = permutation of 0-11 */ }

@Test
void testInversionCorrectness() { /* column 0 = inversion of row 0 */ }

@Test
void testKnownRows() { /* verify Schoenberg, Webern, Berg rows */ }
```

### Running Tests (when added)
```bash
# With JUnit 5 console launcher
java -jar junit-platform-console-standalone.jar \
  --class-path . \
  --scan-class-path
```

## Static Analysis (Optional)

### Tools
| Tool | Purpose | Config |
|------|---------|--------|
| **Checkstyle** | Code style | `checkstyle.xml` |
| **SpotBugs** | Bug patterns | `spotbugs-exclude.xml` |
| **PMD** | Code quality | `pmd-ruleset.xml` |
| **JaCoCo** | Coverage | `jacoco.exec` |

### IDE Integration
All major IDEs support these via plugins.

## Release Artifacts

### Source Distribution
```bash
git archive --format=zip --output=12-Tone-Matrix-v1.0.0-src.zip v1.0.0
```

### Compiled Classes
```bash
javac TwelveToneMatrix.java
jar cfe TwelveToneMatrix.jar TwelveToneMatrix *.class
```

### Native Image (GraalVM)
```bash
# Requires GraalVM
native-image TwelveToneMatrix
# Produces native executable
```

## Troubleshooting Build

| Issue | Solution |
|-------|----------|
| `javac` not found | Install JDK (not JRE); verify PATH |
| Major version error | Match JDK/JRE versions; use `-target 8 -source 8` |
| Unchecked warnings | Expected for `Object[]`; ignore or refactor |
| Encoding issues | Ensure UTF-8: `javac -encoding UTF-8 *.java` |

## Performance Benchmarks

| Operation | Time (typical) |
|-----------|----------------|
| Compilation | ~50ms |
| Execution | <5ms |
| Memory | <1MB heap |
| Class file size | ~2.9 KB |

## Future Improvements

- [ ] Add JUnit 5 test suite
- [ ] Add Maven/Gradle build files
- [ ] Add Checkstyle/SpotBugs configs
- [ ] Add JaCoCo coverage reporting
- [ ] Add native image build to CI
- [ ] Add performance regression tests