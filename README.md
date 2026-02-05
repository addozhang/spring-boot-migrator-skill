# Spring Boot Migrator - OpenClaw Agent Skill

🚀 **Automated Spring Boot 2 → 3 migration with JDK 8 → 21 upgrade** for OpenClaw AI agents.

## 📦 What Is This?

This is an **OpenClaw Agent Skill** that enables AI agents to automatically migrate Spring Boot projects using OpenRewrite.

## ✨ Features

- ✅ **Spring Boot 2.x → 3.x** (up to 3.5.x) automated upgrade
- ✅ **JDK 8 → 21** migration with code modernization
- ✅ **javax.* → jakarta.*** namespace transformation
- ✅ **Hibernate 5 → 6** adaptation
- ✅ **Configuration property** updates
- ✅ **Custom parent POM** handling strategies
- ✅ **Intelligent error detection** and auto-fixing
- ✅ **Full validation workflow** with testing and reporting

## 📥 Installation

### For OpenClaw Users

```bash
# Download the skill
wget https://github.com/addozhang/spring-boot-migrator-skill/releases/latest/download/spring-boot-migrator.skill

# Install it
openclaw skills install spring-boot-migrator.skill
```

### For Developers

```bash
# Clone the repository
git clone https://github.com/addozhang/spring-boot-migrator-skill.git
cd spring-boot-migrator-skill

# Package the skill
# (requires OpenClaw skill-creator tools)
openclaw skills package .
```

## 🎯 When This Skill Triggers

The skill automatically activates when you ask about:

- "Migrate my Spring Boot project to version 3"
- "Upgrade from JDK 8 to JDK 21"
- "Convert javax to jakarta namespace"
- "Modernize my Spring Boot application"
- "Handle Spring Boot 2 end-of-life migration"

## 🛠️ Prerequisites

Before migration:

- **JDK 17+** installed (required to run OpenRewrite)
- **Maven 3.8.1+** installed
- Project uses **Maven** build system (Gradle not yet supported)
- Project is **Java-based** (Kotlin support is limited)

## 📖 Usage Example

```
You: Migrate my Spring Boot project at ~/my-app to Spring Boot 3

AI Agent (with this skill):
✓ Checks environment (JDK 17+, Maven)
✓ Analyzes project (Spring Boot 2.7, JDK 8, custom parent POM)
✓ Creates backup branch (backup-before-sb3-20260205)
✓ Configures OpenRewrite with appropriate recipes
✓ Previews 47 files to be changed
✓ Applies migration (javax→jakarta, Spring Boot 3.3, JDK 21)
✓ Fixes 3 compilation errors automatically
✓ Runs tests (95% passed, 2 tests need manual review)
✓ Generates detailed migration report

Done! Check .migration-validation/REPORT.md for details.
```

## 📂 Skill Contents

```
spring-boot-migrator-skill/
├── SKILL.md                              # Core workflow instructions
├── scripts/                              # 10-step automation scripts
│   ├── 01-check-environment.sh
│   ├── 02-get-project-path.sh
│   ├── 03-analyze-project.sh
│   ├── 04-prepare-validation.sh
│   ├── 05-setup-openrewrite.sh
│   ├── 06-run-discovery.sh
│   ├── 07-run-dryrun.sh
│   ├── 08-apply-rewrite.sh
│   ├── 09-check-and-fix.sh
│   └── 10-validate-migration.sh
└── references/                           # Detailed guides (loaded as needed)
    ├── common-fixes.md                   # 12+ error patterns & solutions
    ├── custom-parent-strategy.md         # Custom parent POM approaches
    └── research.md                       # Migration research & resources
```

## 🔧 Advanced Features

### Custom Parent POM Support

Handles complex enterprise scenarios:

- Standard `spring-boot-starter-parent`
- Custom company parent POMs
- BOM import strategies for decoupled versioning

See `references/custom-parent-strategy.md` for detailed guidance.

### Intelligent Error Handling

Auto-detects and fixes 12+ common issues:

| Error Pattern | Auto-Fix |
|--------------|----------|
| `package javax` not found | Suggests Jakarta-compatible versions |
| `PostgreSQL10Dialect` missing | Updates to generic `PostgreSQLDialect` |
| `server.max-http-header-size` | Renames to `server.max-http-request-header-size` |
| `WebSecurityConfigurerAdapter` | Rewrites using `SecurityFilterChain` |
| `authorizeRequests` deprecated | Updates to `authorizeHttpRequests` |

See `references/common-fixes.md` for the complete list.

### Comprehensive Validation

Generates detailed reports including:

- ✅ Before/after dependency comparison
- ✅ Test execution results
- ✅ Compilation logs for each retry attempt
- ✅ Manual follow-up checklist
- ✅ JDK 21 optimization suggestions (Virtual Threads)

## 📚 Related Resources

### Standalone Toolkit

Prefer manual control? Use the standalone command-line toolkit:

**Repository**: https://github.com/addozhang/spring-boot-migration-toolkit

Provides the same migration scripts for direct execution.

### Research Materials

Full research documentation with official tools, migration guides, and community best practices:

**Included in**: `references/research.md`

## 🤝 Contributing

Contributions welcome!

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

MIT License - See [LICENSE](LICENSE)

## 🔗 Links

- **Skill Repository**: https://github.com/addozhang/spring-boot-migrator-skill
- **Standalone Toolkit**: https://github.com/addozhang/spring-boot-migration-toolkit
- **OpenClaw Documentation**: https://docs.openclaw.ai
- **OpenRewrite**: https://docs.openrewrite.org

---

**Author**: Addo Zhang  
**Version**: 1.0.0  
**Last Updated**: 2026-02-05
