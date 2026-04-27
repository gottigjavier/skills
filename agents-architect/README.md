# Agents Architect

<p align="center">
  <a href="https://github.com/gottigjavier/skills/tree/main/agents-architect">
    <img src="https://img.shields.io/badge/Built%20with-OpenCode-blue?style=flat&logo=aiagent" alt="Built with OpenCode">
  </a>
  <a href="https://opensource.org/licenses/MIT">
    <img src="https://img.shields.io/badge/License-MIT-green?style=flat" alt="License MIT">
  </a>
  <a href="https://GitHub.com/anomalyco/opencode/releases">
    <img src="https://img.shields.io/badge/Release-1.8.0-blue" alt="Release">
  </a>
</p>

> A specialized LLM skill that generates professional-grade `AGENTS.md` files—your project's operations manual for AI agents.

## Overview

**Agents Architect** is a skill designed for LLMs that helps generate comprehensive `AGENTS.md` files. These files serve as the "Operations Manual" for any AI or LLM interacting with your repository, ensuring that generated code is consistent, secure, and strictly aligned with your system architecture.

### Why AGENTS.md?

When working with AI agents or LLMs in a codebase, you need to communicate:

- Project conventions and coding standards
- Tech stack and tooling requirements
- Security constraints and guardrails
- Development workflow and automation
- Testing strategies and security baselines

An `AGENTS.md` file answers these questions **once**, so every AI agent that touches your code follows the same rules.

## Features

| Feature | Description |
|---------|-------------|
| **Context Elicitation** | Interactive prompts to gather project requirements |
| **Multi-Language Support** | Guardrails for Python, Rust, JavaScript/TypeScript |
| **Flexible Version Control** | Support for both Git and Jujutsu (jj) workflows |
| **Privacy-First Design** | Prioritizes self-hostable tools and minimal data collection |
| **Best Practices Template** | Industry-standard structure based on top-tier engineering |
| **Security Baseline** | OWASP considerations, secrets management, input validation |

## Quick Start

### Generate an AGENTS.md File

```bash
# Interactive mode - skill will prompt for project details
run skill agents-architect

# With specific stack
run skill agents-architect --stack="python,fastapi"
```

The skill will guide you through these phases:

1. **Identity Definition** — Define the agent's role and responsibilities
2. **Guardrails & Constraints** — Set forbidden and mandatory patterns
3. **Standards Definition** — Linting, formatting, type checking
4. **Workflow Documentation** — Version control, code review, release
5. **Testing Strategy** — Coverage requirements and test types
6. **Security Baseline** — Secrets, validation, authentication
7. **Review Triggers** — When to update the AGENTS.md

### Sample AGENTS.md Structure

```markdown
---
# AGENTS.md - [Project Name]

## Agent Profile
- **Role:** [Specific technical role]
- **Responsibilities:** [Key responsibilities]
- **Decision Authority:** [Scope of independent decisions]

## Tech Stack & Tooling
- **Language/Runtime:** [versions]
- **Package Manager:** [e.g., uv, poetry, cargo]
- **Infrastructure:** [e.g., Podman, Kubernetes]
- **CI/CD:** [e.g., GitHub Actions]
- **Local Dev:** [shell + automation]

## Coding Standards
- **Style:** [tool name + config]
- **Typing:** [strict typing requirements]
- **Error Handling:** [specific patterns]

## Testing Requirements
- **Coverage Minimum:** [percentage]
- **Test Types:** [unit, integration, e2e]
- **Framework:** [test framework]

## Security Requirements
- Environment variables for ALL secrets
- Input validation requirements
- Authentication patterns
- OWASP considerations

## Workflow & Git
- **Version Control:** [git or jj]
- **Commit Format:** [Conventional Commits]
- **Branch Strategy:** [e.g., Trunk-based]
- **Code Review:** [approval + checks required]
- **Release:** [semver + deployment]

## Guardrails
### Forbidden
- [List of forbidden patterns]

### Mandatory
- [List of required patterns]
```

## Supported Stacks

### Language Guardrails

| Language | Forbidden Patterns | Mandatory Requirements |
|----------|-------------------|------------------------|
| **Python** | `eval()`, `exec()`, `datetime.now()`, `random`, bare `except:` | Type hints, Pydantic for validation |
| **Rust** | `unsafe` blocks unless unavoidable, `unwrap()` in user-facing code | `Result<T, E>` error handling |
| **JavaScript/TS** | `any` type, `eval()`, `console.log` in production | Strict null checks, ESLint strict |

### Version Control

- **Git**: Conventional Commits, branch naming `<type>/<ticket>-<description>`
- **jj (Jujutsu)**: Short-lived branches, `jj rebase` for history rewriting

## Privacy & Ethics

This skill follows digital minimalism principles:

- Prioritizes **local, self-hostable tools**
- Uses **privacy-respecting dependencies**
- Requires **minimal data collection**
- Avoids **telemetry or analytics** in generated configurations

## Project Standards

Generated `AGENTS.md` files include:

| Standard | Description |
|----------|-------------|
| **Conventional Commits** | `feat:`, `fix:`, `refactor:`, `docs:`, `test:`, `chore:`, `perf:`, `ci:` |
| **Branch Naming** | `<type>/<ticket>-<description>` |
| **Code Review** | Required approvals + CI checks passing |
| **Versioning** | Semantic Versioning (semver) |

## Requirements

Before using this skill, ensure you have:

- **OpenCode** installed (for skill invocation)
- **Project context** (name, purpose, tech stack)
- **Development environment details** (shell, automation)

## Contributing

Contributions are welcome. Please read the [contributing guidelines](CONTRIBUTING.md) before submitting PRs.

### Reporting Issues

If you find a bug or have a suggestion:

1. Check [existing issues](https://github.com/gottigjavier/skills/issues)
2. Open a new issue with detailed context
3. Include reproduction steps if applicable

## License

This project is licensed under the **MIT License** — see the [LICENSE](LICENSE) file for details.

---

<p align="center">
  Built with 🛠️ by <a href="https://gottigjavier.github.io/gottigweb/index.html" target="_blank">Gottig Javier</a>
</p>
