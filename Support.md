# Support

## Getting Help

### Documentation First
Before requesting support, please check:
1. [Getting Started](Getting-Started) — Installation and basic usage
2. [User Guide](User-Guide) — Musical theory, customizing rows, troubleshooting
3. [FAQ](FAQ) — Common questions and answers
4. [Technical Reference](Technical-Reference) — API and architecture details

## Issue Reporting

### GitHub Issues (Permission Required)
**Requires explicit written permission from Ethereal Multimedia Technology.**

If you have permission:
1. Visit: https://github.com/etemigarba/12-Tone-Matrix/issues
2. Click **New Issue**
3. Use appropriate template:
   - **Bug Report** — Unexpected behavior, crashes, incorrect output
   - **Feature Request** — New functionality (requires design approval)
   - **Documentation** — Typos, missing info, unclear explanations

### Issue Template
```markdown
## Description
Clear description of the issue or request.

## Steps to Reproduce (for bugs)
1. Step one
2. Step two
3. Expected vs actual behavior

## Environment
- OS: [Windows 10 / Ubuntu 22.04 / macOS 14]
- Java: [java -version output]
- Version: [v1.0.0 or commit hash]

## Permission
[ ] I have explicit written permission from Ethereal Multimedia Technology
```

## Feature Requests

All feature requests require:
1. **Explicit permission** from Ethereal Multimedia Technology
2. **Design approval** before implementation
3. **Implementation plan** with breaking change analysis

Common requests (all require permission):
- Input validation and error handling
- Enharmonic equivalent support (flats)
- File export (JSON, MusicXML, MIDI)
- CLI arguments for tone row
- GUI (Swing/JavaFX/Web)
- Unit test suite
- Maven/Gradle build

## Security Issues

**Do NOT open public issues for security vulnerabilities.**

Report privately to Ethereal Multimedia Technology through official channels.

## Professional Services

Ethereal Multimedia Technology offers:
- **Custom development** — Extensions, integrations, new features
- **Commercial licensing** — Production use, redistribution rights
- **Training/consulting** — Twelve-tone theory, algorithm implementation
- **Code audits** — Security, quality, architecture reviews

Contact Ethereal Multimedia Technology for rates and availability.

## Community

| Channel | Purpose |
|---------|---------|
| GitHub Issues | Bug reports, feature requests (with permission) |
| GitHub Discussions | General questions (if enabled) |
| Direct contact | Licensing, commercial, security |

## Response Times

| Priority | Target Response |
|----------|-----------------|
| Security (private) | 24 hours |
| Critical bug (with permission) | 48 hours |
| Standard issue (with permission) | 1 week |
| Feature request | 2 weeks (requires approval) |

## Self-Help Resources

### Debugging Checklist
- [ ] Java JDK 8+ installed (`java -version`)
- [ ] Compiled successfully (`javac TwelveToneMatrix.java`)
- [ ] Running from correct directory
- [ ] Custom row has 12 unique valid notes
- [ ] Check [FAQ](FAQ) for common issues

### Common Solutions
| Problem | Solution |
|---------|----------|
| `javac` not found | Install JDK, add to PATH |
| Class not found | Run from project dir after compile |
| Wrong output | Verify row has 12 unique sharps-only notes |
| Warnings | Normal for `Object[]`; ignore or refactor |

## Contact

**Ethereal Multimedia Technology**  
R&D Division — Software Development  
Project: 12 Tone Matrix (2016)

For all inquiries: Contact Ethereal Multimedia Technology through official channels.

---

*Support is provided at the discretion of Ethereal Multimedia Technology. No warranty or SLA implied.*