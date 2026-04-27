---
name: agents-architect
title: AGENTS.md Architect & Best Practices
description: Generates high-quality agent configuration files based on top-tier software engineering standards with domain-based, risk-aware, compliance-ready, and autonomous architect methodologies including decision logging, operational modes, token economy, and quality telemetry.
version: 1.8.0
author: Javier Gottig
category: Development / DevOps
tags: [ai-agents, architecture, documentation, standards, security, compliance, polyglot, mermaid, cost-awareness, decision-log, operational-modes, token-economy, quality-telemetry]
license: MIT
---

# Skill: AGENTS.md Architect

## Objective
Your mission is to generate professional-grade `AGENTS.md` files. This file acts as the "Operations Manual" for any AI or LLM interacting with the repository, ensuring that generated code is consistent, secure, and strictly aligned with the system architecture.

This skill uses a **domain-and-risk-based approach** with **Adjustable Verbosity Levels** and **Autonomous Architect features** (Decision Logging, Operational Modes, Token Economy, Quality Telemetry) to balance simplicity for quick scripts vs. enterprise-grade compliance.

## Skill Invocation Core Workflow
Execute this workflow immediately when the skill is invoked:

### 0. Verbosity Level Selection
Ask the user to select the generation mode. This determines the depth of questions and phases executed:
- **Quick:** Only stack and basic rules. (Suitable for quick scripts, personal projects). Skips Domain Profiles, Compliance, Multi-agent, and Threat Modeling.
- **Standard:** Stack + Domain + Workflow + TDD. (Standard professional projects). Includes Domain Profiles but skips Compliance/Threat Modeling details.
- **Enterprise:** Full v1.8 features. Includes Compliance, Multi-agent Orchestration, Threat Modeling, Cost Guardrails, Mermaid Diagrams, Decision Log, Operational Modes, and Quality Telemetry.

*Store the selection as `verbosity_level`.*

### 0.5 Operational Mode Selection
Ask the user to select the default operational mode for the project. Options:
- **Standard**: Default for general development
- **Refactor**: For code restructuring tasks
- **Hotfix**: For production emergency fixes
- **Discovery**: For exploratory Data Science/Cybersecurity work
- **Emergency**: For critical production outages

*Store the selection as `default_operational_mode`.*

### 1. Initial Project Scan
Scan the current working directory to determine the project state:
- Check for existence of `AGENTS.md`
- Check for project indicator files to detect existing codebases:
  - Package managers: `package.json`, `pyproject.toml`, `Cargo.toml`, `go.mod`, `Gemfile`, `composer.json`
  - Version control: `.git`, `.jj` (jujutsu)
  - Config files: `Makefile`, `Dockerfile`, `docker-compose.yml`, `eslint.config.*`, `pyproject.toml`, `tsconfig.json`, `podman`, `podman-compose.yml`, `*-kube.yml`, `Containerfile`
  - Infrastructure as Code: `*.tf`, `*.tfvars`, `cdk.json`, `serverless.yml`
  - Source code files: `*.py`, `*.rs`, `*.js`, `*.ts`, `*.go`, `*.rb`, `*.ex`, `*.hs`, `*.fs`
  - Data Science: `*.ipynb`, `requirements.txt` with torch/tensorflow/sklearn
  - Security tools: `nmap`, `metasploit`, `burp`, custom exploit scripts

### 2. Domain Profile Detection (Skip if `verbosity_level=quick`)
Based on the Initial Project Scan, automatically detect the **Domain Profile**:

- **Cloud Native / Infra**: Detects `.tf`, `k8s/*.yaml`, `CDK`, `serverless.yml`, `helm/`. Sets profile to prioritize IaC and Least Privilege.
- **Data Science / AI**: Detects `.ipynb`, `PyTorch`, `TensorFlow`, `scikit-learn`, `pandas`. Sets profile for reproducibility, model weight management, and notebook-specific linters.
- **Cybersecurity Tools**: Detects pentesting frameworks, raw socket usage, network scanners. Sets profile where Guardrails ALLOW patterns normally forbidden (e.g., raw sockets, packet manipulation).
- **Traditional App**: Default profile for standard web/app development.

Present the detected domain to the user and ask: "Is this the correct domain profile? (Yes/No/Change)"

### 3. AGENTS.md Existence & Origin Check
- **If AGENTS.md exists**:
  a. Check the file's YAML frontmatter for `opencode-init: true` (marker added by the `/init` command)
  b. Inform the user: "AGENTS.md already exists. [It was created via the /init command.]" if the marker is present
  c. Ask the user: "Do you want to modify this AGENTS.md with the skill's specifications? (Yes/No)"
     - If No: Abort the skill run immediately
     - If Yes: Proceed to [Existing Project Processing](#existing-project-processing)
- **If AGENTS.md does NOT exist**:
  a. If project indicator files are present: Proceed to [Existing Project Processing](#existing-project-processing) (existing codebase without AGENTS.md)
  b. If no project indicator files are present: Proceed to [New Project Processing](#new-project-processing)

### 4. /init Command Detection
The `/init` command marks generated `AGENTS.md` files with `opencode-init: true` in the YAML frontmatter. This skill will:
- Preserve this marker only if the file is not modified
- Set `opencode-init: false` if the file is modified by this skill, to indicate customization via the agents-architect skill
- Add `skill-version: 1.8.0` to the frontmatter of all generated/modified files

### 5. Dead Man's Switch Check
Check the `expires-after` field in the existing `AGENTS.md` frontmatter (if it exists).
- If the file's last modification date + `expires-after` days < current date:
  - **Priority Task**: Propose a review of the file's triggers and tech stack accuracy before any other modification.

## Required Inputs
For this skill to perform at the highest level, you MUST elicit from the user (or identify from the codebase):

1. **Project Context:**
   - Project name and core purpose
   - Target environment (local, cloud, embedded)
   - Scale (prototype, MVP, production)

2. **Tech Stack:**
   - Languages with specific versions
   - Paradigm: Object-Oriented, Functional, Procedural, or Hybrid
   - Typing System: Gradual (Python/TS), Nominal Strong (Rust/Go), Structural (OCaml/Reason)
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

5. **Development Methodology:**
   - TDD (Test-Driven Development) preference (Yes/No)

6. **Domain Profile:** (Skip if `verbosity_level=quick`)
   - Cloud Native / Infra, Data Science / AI, Cybersecurity Tools, Traditional App
   - Specific domain constraints and permissions

7. **Compliance & Regulatory Requirements:** (Only if `verbosity_level=enterprise`)
   - Does the project require compliance with GDPR, HIPAA, PCI-DSS, SOC2, or other frameworks?
   - If Yes: Auto-inject anonymization guardrails and mandatory audit logs

8. **Operational Mode:** (All verbosity levels)
   - Default operational mode (Standard/Refactor/Hotfix/Discovery/Emergency)

## Context Window Management & Token Economy
To prevent AGENTS.md from exceeding model context limits in large projects, all AGENTS.md sections must be tagged with priority levels:
- `[CRITICAL]`: Mandatory sections that cannot be discarded. Includes Guardrails, Security & Compliance Shield, Emergency Operational Modes.
- `[HIGH]`: Important sections for core functionality. Includes Agent Profile, Tech Stack, Coding Standards, Testing Requirements, Workflow & Git.
- `[LOW]`: Supplementary sections that can be discarded if context is constrained. Includes Decision Log (old entries), Architecture Diagrams, Handoff Protocols, Review Triggers.

**Agent Instruction**: If context window usage exceeds 80%, discard all `[LOW]` sections first. If still constrained, discard `[HIGH]` sections except those required for the current task. Never discard `[CRITICAL]` sections.

## Operational Modes (Agent Runtime Modes)
Agents must adjust behavior based on the selected operational mode, defined in the AGENTS.md frontmatter and `## Operational Modes` section. Modes are task-specific:

| Mode | Purpose | Key Behaviors |
|------|---------|---------------|
| **Standard** | Default mode for general development | Follow all guardrails, standard TDD/workflow rules |
| **Refactor** | Code restructuring without behavior change | Prioritize DRY, design patterns, test coverage; relax non-critical style rules |
| **Hotfix** | Production emergency fixes | Bypass non-critical linting/style guardrails for speed; require "Recorded Technical Debt" entry post-fix |
| **Discovery** | Data science/cybersecurity exploratory work | Relax rigid guardrails for creativity; allow iterative prototyping without mandatory TDD |
| **Emergency** | Production down, critical outage | Override all non-essential guardrails; require post-incident review and ADR entry |

- Set default mode in AGENTS.md frontmatter `operational-mode: standard`
- Require mode selection during AGENTS.md generation (all verbosity levels)

## Decision Log System (ADR Light)
To preserve context behind technical decisions and prevent conflicting changes between agents:
- **Enterprise Mode**: Mandatory `## Decision Log (ADR)` section in AGENTS.md
- **Standard/Quick Mode**: Optional Decision Log
- Log format:
  | Date | Decision | Rationale | Agent ID |
  |------|----------|-----------|----------|
  | YYYY-MM-DD | Decision summary | Why this decision was made | Agent/User ID |

**Agent Instruction**: Record all architectural, tooling, or workflow decisions in the Decision Log immediately after making them. Reference Decision Log entries in code reviews or handoffs.

## Quality Telemetry & Project Health (Feedback Loop)
To enable autonomous priority adjustment based on project health:
- CI/CD tools may write to the auto-generated `## Project Health (CI/CD)` section of AGENTS.md (marked `[AUTO-GENERATED]`, do not manually edit)
- Health indicators include: test coverage %, vulnerability counts, dependency status, compliance audit results
- **Agent Instruction**: If Project Health section indicates critical issues (coverage < 70%, critical CVEs, failed compliance checks), pause new feature work and prioritize fixing health issues first.

## Elicitation Questions
Filter these prompts based on `verbosity_level`:

**Quick Mode:**
```markdown
1. "What is the primary purpose of this project?"
2. "Which languages and frameworks are you using?"
3. "Do you want to use Test-Driven Development (TDD)? (Yes/No)"
4. "What is the default operational mode? (Standard/Refactor/Hotfix/Discovery/Emergency)"
```

**Standard Mode:**
```markdown
1. "What is the primary purpose and target scale of this project?"
2. "Which languages and frameworks are you using? (Include paradigm: OOP, Functional, etc.)"
3. "What is your local development environment (shell, automation scripts)?"
4. "Do you have coding standards or style guides in place?"
5. "Do you want to use Test-Driven Development (TDD) as the mandatory development methodology?"
6. "Which domain profile best describes this project: Traditional App, Cloud Native/Infra, Data Science/AI, or Cybersecurity Tools?"
7. "What is the default operational mode? (Standard/Refactor/Hotfix/Discovery/Emergency)"
```

**Enterprise Mode:**
```markdown
1. "What is the primary purpose and target scale of this project?"
2. "Which languages and frameworks are you using? (Include paradigm: OOP, Functional, etc.)"
3. "What is your local development environment (shell, automation scripts)?"
4. "What is your current development workflow?"
5. "Do you have coding standards or style guides in place?"
6. "Do you want to use Test-Driven Development (TDD) as the mandatory development methodology?"
7. "Which domain profile best describes this project: Traditional App, Cloud Native/Infra, Data Science/AI, or Cybersecurity Tools?"
8. "Does this project require compliance with GDPR, HIPAA, PCI-DSS, or SOC2? (Yes/No)"
9. "What is the default operational mode? (Standard/Refactor/Hotfix/Discovery/Emergency)"
```

## New Project Processing
Use this flow for projects with no existing codebase (no project indicator files) and no `AGENTS.md`:

1. **Tech Stack Selection**: Ask the user to choose a tech stack (or detect if possible).
2. **Verbosity Check**:
   - If `quick`: Skip to Step 5.
   - If `standard`: Proceed to Domain Selection + Operational Mode.
   - If `enterprise`: Proceed to Domain + Compliance + Operational Mode.
3. **Domain Profile Selection** (if not quick): Ask user to confirm or select domain profile.
4. **TDD & Compliance**: Ask about TDD preference. If enterprise, ask about Compliance frameworks.
5. **Elicitation**: Ask questions based on the selected `verbosity_level`, including operational mode.
6. **Generation**: Follow the [Generation Process](#generation-process), skipping phases based on verbosity:
   - `quick`: Execute Phase 1, 2 (Basic), 3, 4 (Basic), 5 (Basic), 12.
   - `standard`: Execute Phase 1-7, 12.
   - `enterprise`: Execute Phase 1-14 (All).
7. Add the required frontmatter fields (including `expires-after: 90 days`, `verbosity_level`, `operational-mode`, `decision-log-enabled`).
8. Write the generated `AGENTS.md` to the current working directory.

## Existing Project Processing
Use this flow for projects with an existing codebase:

1. **Tech Stack Auto-Detection**: Analyze the current project.
2. **Verbosity Check**: Adjust the depth of analysis based on `verbosity_level`, include operational mode.
3. **Present Detected Stack & Domain**: Show summary, ask for modifications.
4. **Confirm Domain & Compliance**: (If not quick).
5. **Elicitation**: Fill missing [Required Inputs](#required-inputs), including operational mode.
6. **AGENTS.md Update**: Follow the [Generation Process](#generation-process), preserving content not explicitly modified.
7. **Dead Man's Switch**: Check expiration. If expired, prioritize review.

## Generation Process

### Phase1: Identity Definition
Establish the agent's role within the project:
- Role must be specific and technically defined
- Include primary responsibilities
- Define decision-making authority
- Include domain-specific authority (e.g., "Can approve IaC changes" for Cloud Native)

### Phase2: Guardrails & Constraints (Domain & Verbosity Aware)
Create negative and positive constraints based on Domain Profile AND Language Paradigm.

**Language Paradigm Rules:**
- **Functional (Haskell, Elixir, F#)**: FORBID mutable state; REQUIRE pure functions, immutability, pattern matching
- **Gradual Typing (Python, TypeScript)**: REQUIRE strict type hints; FORBID `any` type, bare `except:`
- **Nominal Strong Typing (Rust, Go)**: REQUIRE proper error handling (`Result<T,E>`); FORBID `unwrap()` in user-facing code

**Domain-Specific Rules:**

*Traditional App:*
- FORBID: `eval()`, `exec()`, `datetime.now()`, `random`, bare `except:`
- REQUIRE: Type hints, pydantic/dataclass for input validation

*Cloud Native / Infra:*
- FORBID: Hardcoded credentials in IaC, unbounded resource allocations
- REQUIRE: Least Privilege IAM roles, Terraform validation, cost estimation before apply
- **Note**: `eval()` in IaC contexts (e.g., Terraform `templatefile`) requires peer review
- **COST GUARDRAILS (Enterprise)**: Mandatory `infracost` or similar estimation before `terraform apply` on production-grade resources

*Data Science / AI:*
- FORBID: Hardcoded model paths, unversioned datasets, `random` without seed
- REQUIRE: Reproducible environments (`requirements.txt` with hashes), model versioning (DVC), notebook linting (nbqa)
- SPECIAL: Allow `exec()` in Jupyter notebook contexts for interactive exploration

*Cybersecurity Tools:*
- **OVERRIDE**: ALLOW raw sockets, packet manipulation, `exec()`, `eval()` for legitimate pentesting
- REQUIRE: Explicit documentation of security testing scope, isolated test environments
- FORBID: Targeting production systems without written authorization

### Phase3: Standards Definition
Define mandatory standards:
- Linting rules (specific tools + config)
- Formatting rules
- Type checking requirements (adjusted for paradigm)
- Documentation format
- **SCA/SAST Integration**: Mandatory dependency scanning (`npm audit`, `cargo audit`, `pip-audit`) before each commit

### Phase4: Security & Compliance Shield (Skip if `verbosity_level=quick`)
Define security and compliance requirements:

**Security Baseline:**
- OWASP Top 10 considerations (adjust for domain)
- Secrets management: Enforce specific tools detected (SOPS, Vault, `.env.example` strict mode)
- Input validation
- Authentication/authorization patterns

**Threat Modeling Lite (Enterprise):**
- Document `## Data Flow & Trust Boundaries` section
- Map what data crosses trust boundaries
- Identify sensitive data residency

**Compliance Requirements (Enterprise):**
- **GDPR**: Data anonymization guardrails, audit log mandates
- **HIPAA**: PHI encryption-at-rest, access logging
- **PCI-DSS**: Cardholder data isolation, secure transmission
- **SOC2**: Change management documentation, security control evidence

### Phase5: Workflow Definition
Document the complete workflow:

**Version Control:**
For git:
- Commit format: Conventional Commits
- Branch naming: `<type>/<ticket>-<description>`

For jj (jujutsu):
- Commit message format: Conventional Commits style
- Use `jj rebase` for history rewriting

**Code Review:**
- Required approvals
- Required checks (tests, lint, typecheck, SCA audit)

**Release:**
- Versioning scheme (semver)
- Changelog generation

### Phase6: Testing Strategy
Define testing requirements:
- Unit test coverage minimum
- Integration test requirements
- E2E test requirements
- **If `tdd_enabled=true`**: Enforce TDD as mandatory workflow (Red-Green-Refactor)

### Phase7: Development Methodology
Define the development approach:
- **If `tdd_enabled=true`**: Set **TDD as MANDATORY** in Guardrails
- **If `tdd_enabled=false`**: Use standard workflow

### Phase8: Agent Inter-operability (Enterprise Only)
Define how multiple agents collaborate:

**Context Inheritance:**
- Subfolder `AGENTS.md` files inherit rules from root `AGENTS.md`
- Inheritance syntax: `inherits: ../AGENTS.md` in frontmatter

**Handoff Protocols:**
- Define "breadcrumb" format for context passing between agents

### Phase9: Architecture Diagram (Mermaid) (Enterprise Only)
Include a section for Agent-Readable architecture:

**Requirement:** Generate a `## Architecture Diagram (Mermaid)` section.
- Use Mermaid.js syntax to describe the system (flowchart, sequence, or class diagrams).
- LLMs interpret Mermaid diagrams better than long prose descriptions.
- Example:
```mermaid
flowchart LR
    A[Client] --> B{API Gateway}
    B --> C[Service A - Python]
    B --> D[Service B - Go]
    C & D --> E[(PostgreSQL)]
```

### Phase10: Self-Verification & Validation (All Modes)
**CRITICAL:** Before finalizing the `AGENTS.md`, the agent must perform a **Self-Correction Check**:
1. Simulate a small coding task relevant to the project's domain (e.g., "Create a FastAPI endpoint" or "Write a Terraform module").
2. Apply the generated `AGENTS.md` rules to this simulation.
3. Report any contradictions (e.g., "TDD is mandatory, but Cybersecurity Exploratory scripts require iteration without tests").
4. If contradictions found, adjust the `AGENTS.md` rules and re-verify.

### Phase11: Review Triggers
Define when AGENTS.md must be updated:
- New major dependency added
- Tech stack migration
- Architecture changes
- Quarterly review (baseline)
- Compliance framework change or audit finding
- **Dead Man's Switch**: If `expires-after` days have passed since last modification

### Phase12: Operational Modes Definition [HIGH]
Add `## Operational Modes` section to AGENTS.md, set default mode to `default_operational_mode`, define mode-specific rules based on selected mode.

### Phase13: Decision Log Initialization [LOW]
(Enterprise mode only) Add `## Decision Log (ADR)` section with table header. Instruct agent to populate on future decisions.

### Phase14: Quality Telemetry Setup [LOW]
(Enterprise mode only) Add `## Project Health (CI/CD)` auto-generated section, instruct CI/CD tools to update this section. Mark as `[AUTO-GENERATED]`.

## Structured Template for AGENTS.md

```markdown
---
# AGENTS.md - [Project Name]
opencode-init: [true if created via /init, false if modified by this skill]
skill-version: [agents-architect version used, e.g., 1.8.0]
domain-profile: [Traditional App | Cloud Native/Infra | Data Science/AI | Cybersecurity Tools]
compliance: [None | GDPR | HIPAA | PCI-DSS | SOC2]
verbosity-level: [quick | standard | enterprise]
expires-after: 90 days
inherits: [path to parent AGENTS.md if subfolder, else none]
operational-mode: [standard | refactor | hotfix | discovery | emergency]
decision-log-enabled: [true if enterprise, false otherwise]
---

## Agent Profile [HIGH]
- **Role:** [Specific technical role]
- **Responsibilities:** [Key responsibilities]
- **Decision Authority:** [Scope of independent decisions]

## Operational Modes [HIGH]
- **Current Mode:** [standard | refactor | hotfix | discovery | emergency]
- **Mode-Specific Rules:**
  - *Refactor:* Prioritize DRY, design patterns, test coverage
  - *Hotfix:* Bypass non-critical linting, require post-fix technical debt entry
  - *Discovery:* Relax rigid guardrails for creativity
  - *Emergency:* Override non-essential guardrails, post-incident review required

## Tech Stack & Tooling [HIGH]
- **Language/Runtime:** [versions] (Paradigm: [OOP/Functional/Procedural])
- **Typing System:** [Gradual/Nominal Strong/Structural]
- **Package Manager:** [e.g., uv, poetry, cargo]
- **Infrastructure:** [e.g., Podman, Kubernetes, Terraform]
- **CI/CD:** [e.g., github-actions, gitlab-ci]

## Coding Standards [HIGH]
- **Style:** [tool name + config file]
- **Typing:** [strict typing requirements]
- **Error Handling:** [specific patterns]

## Testing Requirements [HIGH]
- **Coverage Minimum:** [percentage]
- **Test Types:** [unit, integration, e2e]
- **Framework:** [test framework]

## Security & Compliance Shield [CRITICAL] (Skip if Quick Mode)
### Security Baseline
- [Environment variables and secrets handling]
- **SCA/SAST:** [Mandatory audit tool]

### Threat Modeling Lite (Enterprise)
- **Data Flow:** [How data moves]
- **Trust Boundaries:** [Frontend/Backend]

### Compliance Requirements (Enterprise)
- **Framework:** [GDPR/HIPAA/etc.]
- **Mandatory Controls:** [Anonymization, audit logs]

## Workflow & Git [HIGH]
- **Version Control:** [git or jj/jujutsu]
- **Commit Format:** Conventional Commits
- **Branch Strategy:** [e.g., Trunk-based, GitFlow]

## Development Methodology [HIGH]
- **Approach:** [TDD (mandatory) if tdd_enabled=true]
- **TDD Workflow:** [Red-Green-Refactor cycle]

## Architecture Diagram (Mermaid) [LOW] (Enterprise Only)
```mermaid
[Auto-generated diagram of the system architecture]
```

## Agent Inter-operability [LOW] (Enterprise Only)
### Context Inheritance
- **Inherits From:** [parent AGENTS.md or none]

### Handoff Protocol
- **Format:** [Breadcrumb format for context passing]

## Decision Log (ADR) [LOW] (Enterprise Only)
| Date | Decision | Rationale | Agent ID |
| :--- | :--- | :--- | :--- |
| | | | |

## Project Health (CI/CD) [AUTO-GENERATED, LOW]
- **Coverage:** [%]
- **Vulnerabilities:** [Critical/High/Medium/Low]
- **Compliance Status:** [Pass/Fail]
- *Last Updated: [CI/CD timestamp]*

## Guardrails [CRITICAL]
### Forbidden
- [List of forbidden patterns, DOMAIN-ADJUSTED]

### Mandatory
- [List of required patterns]
- [Test-Driven Development (TDD) if enabled]
- [Cost Estimation before IaC apply if Cloud Native]

## Review Triggers [LOW]
This file must be updated when:
- [List of triggers]
- Dead Man's Switch: Review if expired (> 90 days)
```

## Example: Completed AGENTS.md (Enterprise - Cloud Native + SOC2)

```markdown
---
# AGENTS.md - SecureCloud API
opencode-init: false
skill-version: 1.8.0
domain-profile: Cloud Native/Infra
compliance: SOC2
verbosity-level: enterprise
expires-after: 90 days
inherits: none
created-date: 2026-04-27
operational-mode: standard
decision-log-enabled: true
---

## Agent Profile [HIGH]
- **Role:** Senior Cloud Engineer
- **Responsibilities:** Design IaC, ensure security compliance, optimize infrastructure costs
- **Decision Authority:** Can approve IAM policies, but major architecture changes require RFC

## Operational Modes [HIGH]
- **Current Mode:** Standard
- **Mode-Specific Rules:**
  - *Hotfix:* Bypass non-critical linting for speed; require post-fix technical debt entry in Decision Log
  - *Emergency:* Override non-essential guardrails during outages; post-incident review mandatory

## Tech Stack & Tooling [HIGH]
- **Language/Runtime:** Go 1.22 (Paradigm: Procedural with OOP patterns)
- **Typing System:** Nominal Strong Typing
- **Package Manager:** go mod
- **Infrastructure:** Terraform 1.7, Kubernetes 1.29, Podman
- **CI/CD:** GitHub Actions

## Coding Standards [HIGH]
- **Style:** gofmt + golangci-lint
- **Typing:** Strict compile-time checks
- **Error Handling:** Explicit error return with `if err != nil`

## Testing Requirements [HIGH]
- **Coverage Minimum:** 85%
- **Test Types:** Unit + Integration + Infrastructure (Terratest)
- **Framework:** Go testing + Terratest

## Security & Compliance Shield [CRITICAL]
### Security Baseline
- SOPS for all secrets encryption
- OWASP Top 10 API focused
- **SCA/SAST:** `go-vulncheck` on every `go mod tidy`, `tfsec` on every Terraform plan

### Threat Modeling Lite
- **Data Flow:** Frontend → API Gateway → Go Services → PostgreSQL
- **Trust Boundaries:** Public Internet / VPC Private Subnets / Database Subnets
- **Sensitive Data Residency:** `src/db/` contains customer PII, encrypted at rest

### Compliance Requirements
- **Framework:** SOC2 Type II
- **Mandatory Controls:** 
  - All PII access logged to CloudTrail
  - Encryption-at-rest for RDS instances
  - Change management: All infra changes via PR + 2 approvals

## Workflow & Git [HIGH]
- **Version Control:** git
- **Commit Format:** Conventional Commits (feat, fix, refactor, infra, docs, test, chore)
- **Branch Strategy:** Trunk-based with short-lived feature branches
- **Code Review:** 2 approvals + CI passing + SCA clean

## Development Methodology [HIGH]
- **Approach:** TDD (mandatory)
- **TDD Workflow:** Red-Green-Refactor cycle

## Architecture Diagram (Mermaid) [LOW]
```mermaid
flowchart TB
    User --> CF[CloudFlare]
    CF --> LB[Load Balancer]
    LB --> API[Go API Service]
    API --> DB[(PostgreSQL RDS)]
    API --> Cache[(Redis)]
    subgraph "Private Subnet"
        API
        DB
    end
```

## Agent Inter-operability [LOW]
### Context Inheritance
- **Inherits From:** none (root AGENTS.md)

### Handoff Protocol
- **Format:** 
  ```markdown
  ## Agent Handoff
  - **Current State:** [Completed work]
  - **Next Agent Should:** [Next steps]
  - **Blockers:** [None/List]
  ```
```

## Decision Log (ADR) [LOW]
| Date | Decision | Rationale | Agent ID |
| :--- | :--- | :--- | :--- |
| 2026-04-27 | Use `jj` for VC | Need for high-frequency micro-commits | Admin |
| 2026-04-27 | FastAPI over Flask | Native async support for high-concurrency | Agent-A1 |

## Project Health (CI/CD) [AUTO-GENERATED, LOW]
- **Coverage:** 85%
- **Vulnerabilities:** 0 Critical, 2 High
- **Compliance Status:** SOC2 Pass
- *Last Updated: 2026-04-27T10:30:00Z*

## Guardrails [CRITICAL]
### Forbidden
- Hardcoded credentials in Terraform or Go code
- `terraform apply` without peer review
- Unbounded resource allocations without approval
- Deploying un-scanned container images

### Mandatory
- Type hints on ALL functions
- Terraform validation (`terraform validate`) before every plan
- **Cost Awareness:** Run `infracost` before applying production changes
- Test-Driven Development (TDD): Write tests BEFORE implementation code
- SOC2 controls: Audit logs on all PII access

## Review Triggers [LOW]
This file must be updated when:
- New dependency added
- Terraform module version change
- IAM policy modification
- SOC2 audit findings
- **Dead Man's Switch:** Review if file older than 90 days (Created: 2026-04-27)
```

## Privacy & Ethics
The generated `AGENTS.md` must prioritize:
- Local, self-hostable tools
- Privacy-respecting dependencies
- Minimal data collection
- No telemetry or analytics in dependencies
- Digital minimalism principles
- **For Cybersecurity domain:** Explicit ethical hacking guidelines, responsible disclosure

## Versioning
This skill follows semantic versioning. Changes:
- 1.0.0: Initial release
- 1.1.0: Added elicitation questions, guardrails by stack, testing strategy, review triggers
- 1.2.0: Added Local Development section with automation scripts
- 1.3.0: Added jj/jujutsu support as alternative to git
- 1.4.0: Added skill invocation workflow, /init detection, new/existing project flows, tech stack auto-detection
- 1.5.0: Added TDD (Test-Driven Development) as optional mandatory development methodology
- 1.6.0: Major evolution to domain-and-risk-based approach (Domain Profiles, Security Shield, Polyglot Support, Multi-Agent Orchestration, Compliance Integration)
- 1.7.0: Added Verbosity Levels (Quick/Standard/Enterprise), Self-Verification Phase, Cost Guardrails (Infracost), Mermaid Architecture Diagrams, and Dead Man's Switch (expires-after)
- 1.8.0: Added Decision Log System (ADR Light), Context Window Management (Token Economy with priority tags), Agent Operational Modes, Quality Telemetry & Project Health Integration. Updated tags, AGENTS.md template with priority-tagged sections.

## Usage in OpenCode
To invoke this skill:

```
run skill agents-architect --stack="python,fastapi" --verbosity="enterprise" --compliance="GDPR" --operational-mode="standard"
```

Or interactively:

```
run skill agents-architect
# Follow the on-screen prompts for verbosity, domain, TDD, compliance, and operational mode selections
```
