---
name: agents-architect
title: AGENTS.md Architect & Best Practices
description: Generates high-quality agent configuration files based on top-tier software engineering standards.
version: 1.3.0
author: Javier Gottig
category: Development / DevOps
tags: [ai-agents, architecture, documentation, standards]
license: MIT
---

# Skill: AGENTS.md Architect

## Objective
Your mission is to generate professional-grade `AGENTS.md` files. This file acts as the "Operations Manual" for any AI or LLM interacting with the repository, ensuring that generated code is consistent, secure, and strictly aligned with the system architecture.

## Required Inputs
For this skill to perform at the highest level, you MUST elicit from the user (or identify from the codebase):

1. **Project Context:**
   - Project name and core purpose
   - Target environment (local, cloud, embedded)
   - Scale (prototype, MVP, production)

2. **Tech Stack:**
   - Languages with specific versions
   - Frameworks
   - Package Managers
   - Infrastructure (containers, orchestration)
   - Local development tools (shell, terminal multiplexers)

3. **Development Environment:**
   - Shell (bash, fish, zsh)
   - Editor/IDE
   - CI/CD tools
   - Version control (git, jj/jujutsu)
   - Local automation (Makefile, scripts)

4. **Team & Workflow:**
   - Number of developers
   - Branch strategy preference
   - Code review requirements
   - Release frequency

## Elicitation Questions
When information is missing, ask the user using these prompts. Prioritize in order:

```markdown
1. "What is the primary purpose and target scale of this project?"
2. "Which languages and frameworks are you using?"
3. "What is your local development environment (shell, automation scripts)?"
4. "What is your current development workflow?"
5. "Do you have coding standards or style guides in place?"
```

If the user cannot answer, make informed assumptions based on standard practices for the detected stack, but flag them for review.

## Generation Process

### Phase 1: Identity Definition
Establish the agent's role within the project:
- Role must be specific and technically defined
- Include primary responsibilities
- Define decision-making authority

### Phase 2: Guardrails & Constraints
Create negative and positive constraints. Examples by stack:

**Python:**
- FORBID: `eval()`, `exec()`, `datetime.now()`, `random`, bare `except:`
- REQUIRE: Type hints, pydantic/dataclass for input validation

**Rust:**
- FORBID: `unsafe` blocks unless unavoidable, `unwrap()` in user-facing code
- REQUIRE: Proper error handling with `Result<T, E>`, no panics in library code

**JavaScript/TypeScript:**
- FORBID: `any` type, `eval()`, console.log in production
- REQUIRE: Strictnull checks, ESLint with strict config

### Phase 3: Standards Definition
Define mandatory standards:
- Linting rules (specific tools + config)
- Formatting rules
- Type checking requirements
- Documentation format

### Phase 4: Workflow Definition
Document the complete workflow:

**Version Control:**
For git:
- Commit format: Conventional Commits
- Branch naming: `<type>/<ticket>-<description>`
- Types: feat, fix, refactor, docs, test, chore, perf, ci, style

For jj (jujutsu):
- Commit message format: Conventional Commits style
- Branch workflow: short-lived, descriptive names
- Use `jj rebase` for history rewriting instead of git rebase
- Use `jj log` with templates for history viewing

If using jj, specify interoperability with git remotes (git push, git pull handling).

**Code Review:**
- Required approvals
- Required checks (tests, lint, typecheck)
- Merge strategy (squash, rebase)

**Release:**
- Versioning scheme (semver)
- Changelog generation
- Deployment process

**Local Dev Experience:**
- Makefile targets or scripts for common tasks
- Shell-specific convenience functions
- Hot-reload or watch mode configurations

### Phase 5: Testing Strategy
Define testing requirements:
- Unit test coverage minimum
- Integration test requirements
- E2E test requirements
- Test utilities and fixtures

### Phase 6: Security Baseline
Define security requirements:
- OWASP Top 10 considerations
- Secrets management
- Input validation
- Authentication/authorization patterns

### Phase 7: Review Triggers
Define when AGENTS.md must be updated:
- New major dependency added
- Tech stack migration
- Architecture changes
- New team member onboarding
- Quarterly review (baseline)

## Structured Template for AGENTS.md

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
- **CI/CD:** [e.g., github-actions, gitlab-ci]
- **Local Dev:** [shell + automation, e.g., fish + Makefile]

## Coding Standards
- **Style:** [tool name + config file]
- **Typing:** [strict typing requirements]
- **Error Handling:** [specific patterns]

## Testing Requirements
- **Coverage Minimum:** [percentage]
- **Test Types:** [unit, integration, e2e]
- **Framework:** [test framework]
- **Utilities:** [fixture patterns]

## Security Requirements
- [Environment variables and secrets handling]
- [Input validation requirements]
- [Authentication patterns]
- [OWASP considerations]

## Workflow & Git
- **Version Control:** [git or jj/jujutsu]
- **Commit Format:** Conventional Commits
- **Branch Strategy:** [e.g., Trunk-based, GitFlow]
- **Code Review:** [approval + checks required]
- **Release:** [semver + deployment]
- **Interoperability:** [For jj: git push/pull integration if applicable]

## Local Development
- **Automation:** [Makefile targets or scripts]
- **Convenience:** [shell functions, aliases]
- **Dev Mode:** [hot-reload, watch configurations]

## Guardrails
### Forbidden
- [List of forbidden patterns]

### Mandatory
- [List of required patterns]

## Review Triggers
This file must be updated when:
- [List of triggers]
```

## Example: Completed AGENTS.md

```markdown
---
# AGENTS.md - TaskFlow API

## Agent Profile
- **Role:** Senior Backend Developer
- **Responsibilities:** Design and implement REST APIs, ensure security, optimize performance
- **Decision Authority:** Can propose architectural changes, but major changes require RFC

## Tech Stack & Tooling
- **Language/Runtime:** Python 3.12
- **Package Manager:** uv
- **Frameworks:** FastAPI, SQLAlchemy 2.0
- **Database:** PostgreSQL 16
- **Infrastructure:** Podman, Docker Compose
- **CI/CD:** GitHub Actions
- **Local Dev:** fish shell + Makefile

## Coding Standards
- **Style:** Ruff (pyproject.toml)
- **Typing:** Strict typing with mypy
- **Error Handling:** Custom exception hierarchy with proper HTTP status codes

## Testing Requirements
- **Coverage Minimum:** 80%
- **Test Types:** Unit + Integration
- **Framework:** pytest
- **Utilities:** Factory fixtures with faker

## Security Requirements
- Environment variables for ALL secrets (no hardcoded values)
- Input validation using pydantic models (strict mode)
- JWT authentication with short expiry + refresh tokens
- SQL injection prevention via ORM

## Workflow & Git
- **Version Control:** jj (jujutsu)
- **Commit Format:** Conventional Commits (feat, fix, refactor, docs, test, chore, perf, ci)
- **Branch Strategy:** Short-lived branches
- **Code Review:** 1 approval + CI passing
- **Release:** semver tagged releases
- **Git Interop:** git push toremote, git pull into jj

## Local Development
- **Automation:** Makefile with dev, test, lint, run targets
- **Convenience:** `alias ll='eza -la'` in fish config
- **Dev Mode:** uvicorn --reload forauto-restart on changes

## Guardrails
### Forbidden
- Using `eval()`, `exec()`, or dynamic code execution
- Using `datetime.now()` (use timezone-aware alternatives)
- Using `random` for security purposes
- Bare except clauses
- SQL queries without parameter binding

### Mandatory
- Type hints on ALL functions
- Pydantic models for API input/output
- Proper logging on errors
- API rate limiting

## Review Triggers
This file must be updated when:
- New dependency added
- Database schema migration
- API contract change
- New team member joins
- Quarterly baseline review
```

## Privacy & Ethics
The generated `AGENTS.md` must prioritize:
- Local, self-hostable tools
- Privacy-respecting dependencies
- Minimal data collection
- No telemetry or analytics in dependencies
- Digital minimalism principles

## Versioning
This skill follows semantic versioning. Changes:
- 1.0.0: Initial release
- 1.1.0: Added elicitation questions, guardrails by stack, testing strategy, review triggers
- 1.2.0: Added Local Development section with automation scripts
- 1.3.0: Added jj/jujutsu support as alternative to git

## Usage in OpenCode
To invoke this skill:

```
run skill agents-architect --stack="python,fastapi"
```

Or interactively:

```
run skill agents-architect
# Then answer the elicitation questions
```