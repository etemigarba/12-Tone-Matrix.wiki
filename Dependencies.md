# Dependencies

## Runtime Requirements

### Java Development Kit (JDK)

| Requirement | Specification |
|-------------|---------------|
| **Minimum** | Java SE 8 (1.8) |
| **Tested** | 8, 11, 17, 21 (LTS) |
| **Vendors** | Oracle JDK, OpenJDK, Eclipse Temurin, Azul Zulu, Amazon Corretto |
| **Architectures** | x64, ARM64 (Apple Silicon via Rosetta/native) |

**Verify:**
```bash
java -version
javac -version
```

### Operating Systems

| OS | Support | Notes |
|----|---------|-------|
| Windows 10/11 | ✅ Full | Batch script included |
| Linux (Ubuntu, Debian, Fedora, Arch) | ✅ Full | Manual compile/run |
| macOS (Intel & Apple Silicon) | ✅ Full | Manual compile/run |
| Other UNIX | ✅ Likely | Standard JVM |

## Build Requirements

### Zero Build Tools Required

Direct `javac` compilation — no Maven, Gradle, Ant, or other build tools.

```bash
javac TwelveToneMatrix.java
javac -Xlint:deprecation -Xlint:unchecked TwelveToneMatrix.java
```

### Source/Target Compatibility

| Java Version | Source | Target |
|--------------|--------|--------|
| 8 | ✅ | ✅ |
| 11 | ✅ | ✅ |
| 17 | ✅ | ✅ |
| 21 | ✅ | ✅ |

**Note**: Code uses legacy `Object[]` and raw types (2016 style). Compiles on all versions with unchecked warnings.

## External Dependencies

### Absolutely Zero

| Category | Dependencies |
|----------|--------------|
| Runtime Libraries | None (Java SE only) |
| Third-Party JARs | None |
| Native Libraries | None |
| System Services | None |
| Network Access | Not required |
| Database | Not required |
| File System | Read source, write `.class` only |

### Java Standard Library Usage

```java
// Imports in source:
import java.util.Vector;      // Legacy, unused
import java.util.Hashtable;   // Legacy, unused
import java.util.Enumeration; // Legacy, unused
import java.util.*;           // Used: Arrays, List
import java.util.List;        // Interface reference
import java.util.ArrayList;   // Unused
import java.util.Arrays;      // Implicit

// Actual runtime: java.lang.* only
// (Object, String, Integer, System)
```

## Development Dependencies (Optional)

### For Contributors (Permission Required)

| Tool | Purpose | Required |
|------|---------|----------|
| Git | Version control | Yes |
| IDE | IntelliJ, Eclipse, VS Code | Recommended |
| JUnit 5 | Unit testing | For testing |
| JaCoCo | Coverage | Optional |
| Checkstyle | Style enforcement | Optional |
| SpotBugs | Static analysis | Optional |

## Distribution

### Minimal Package
```
12-Tone-Matrix/
├── TwelveToneMatrix.java    # Source (3.6 KB)
├── TwelveToneMatrix.class   # Compiled (2.9 KB)
├── TwelveToneMatrix.bat     # Windows launcher (130 B)
├── README.md                # Documentation
└── LICENSE                  # License
```
**Total: ~15 KB**

### Formats
| Format | Command | Output |
|--------|---------|--------|
| Source ZIP | `git archive --format=zip` | `.zip` |
| Compiled JAR | `jar cfe app.jar Main *.class` | Executable JAR |
| Native Image | `native-image Main` (GraalVM) | Native binary |

## Container/Docker

### Dockerfile
```dockerfile
FROM eclipse-temurin:17-jdk AS build
WORKDIR /app
COPY TwelveToneMatrix.java .
RUN javac TwelveToneMatrix.java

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

## CI/CD Compatibility

### GitHub Actions
```yaml
# .github/workflows/build.yml
- uses: actions/setup-java@v4
  with:
    java-version: '17'
    distribution: 'temurin'
- run: javac -Xlint:deprecation -Xlint:unchecked TwelveToneMatrix.java
- run: java TwelveToneMatrix
```

### Other CI Systems
Works with any system providing JDK 8+:
- GitLab CI
- Azure Pipelines
- CircleCI
- Jenkins
- Travis CI

## Security

| Aspect | Status |
|--------|--------|
| Supply Chain Risk | **Zero** — no external dependencies |
| Known Vulnerabilities | None (pure Java SE) |
| Update Cadence | JDK security updates only |
| License Compliance | Proprietary — see LICENSE |

## Troubleshooting

| Issue | Cause | Fix |
|-------|-------|-----|
| `Unsupported class file major version` | Newer JDK compile, older JRE run | `javac -target 8 -source 8` |
| `javac not found` | JRE installed, not JDK | Install full JDK |
| Unchecked warnings | Legacy `Object[]` usage | Ignore, or refactor to generics |

## Summary

| Requirement | Status |
|-------------|--------|
| Java JDK 8+ | ✅ Required |
| Build Tools | ❌ Not Required |
| External JARs | ❌ None |
| Network | ❌ Not Required |
| Database | ❌ Not Required |
| Native Libraries | ❌ None |
| OS-Specific | ❌ Cross-platform |

**Bottom Line**: Copy `TwelveToneMatrix.java` anywhere with Java 8+, compile with `javac`, run with `java`. That's it.