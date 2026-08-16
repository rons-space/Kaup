---
name: skill-library
description: Searchable router for on-demand, specialized, and reference skills in the Kaup workspace. Use when looking for specialized testing, meta-tools, or deep architecture exploration workflows not loaded in daily operations.
metadata:
  origin: ECC
---

# Skill Library Router (Kaup)

This repository (`Kaup`) operates with a lean **DAILY** surface tailored for offline-first Android, Kotlin Multiplatform, Jetpack Compose, Room/SQLCipher, and Gradle development.

This **LIBRARY** router indexes reference, meta, and specialized tools that are available on-demand without cluttering default context.

---

## Daily vs Library

- **DAILY**: Core stack surfaces loaded and active by default (Kotlin patterns/coroutines/testing, Android Clean Architecture, Compose Multiplatform, Room/SQLCipher, Git workflow, Living docs, Verification loop).
- **LIBRARY**: Specialized tools, multi-model deliberation, external review bridges, or infrequent meta-workflows available on demand.

---

## Library Skill Categories & Triggers

### 1. Architecture & Design Exploration
- **`council`**: Convene a four-voice architectural council for high-consequence tradeoff decisions.
  - *Triggers*: `council`, `architecture tradeoffs`, `competing design options`
- **`council-multi-model`**: External multi-model review for complex architectural decisions.
  - *Triggers*: `multi-model review`, `external critique`, `council check`
- **`dev-team`**: Multi-role persona simulation (PM, Architect, Dev, QA) for early feature exploration.
  - *Triggers*: `dev team review`, `multi-persona brainstorm`
- **`product-lens`**: Pressure-test user value and problem framing before technical implementation.
  - *Triggers*: `validate product requirement`, `problem-first review`

### 2. Code Quality & Codebase Introspection
- **`codehealth-mcp`**: Real-time structural code health analysis via CodeScene MCP.
  - *Triggers*: `code scene`, `structural health delta`, `code quality score`
- **`plankton-code-quality`**: Write-time formatting, linting, and rule enforcement hooks.
  - *Triggers*: `plankton formatting`, `linter auto-fix`
- **`code-tour`**: Generate interactive `.tour` walkthroughs for onboarding or complex subsystem deep-dives.
  - *Triggers*: `create code tour`, `subsystem walkthrough`
- **`inherit-legacy-style`**: Analyze and align with legacy styling patterns during major refactors.
  - *Triggers*: `inherit style`, `legacy alignment`

### 3. Verification & Evaluation Frameworks
- **`santa-method`**: Adversarial dual-agent verification loop for critical PRs.
  - *Triggers*: `dual reviewer convergence`, `adversarial review`
- **`eval-harness`**: Eval-driven development and formal session benchmarking.
  - *Triggers*: `eval test`, `benchmark prompt`, `eval harness`
- **`loop-design-check`**: Review and validate custom autonomous loops to prevent token runaway or verifier gaming.
  - *Triggers*: `check agent loop`, `prevent runaway loop`

### 4. Skill & Configuration Meta-Tools
- **`agent-sort`**: Classify and curate repo skills into DAILY vs LIBRARY surfaces.
  - *Triggers*: `agent-sort`, `trim skills`, `curate repo surface`
  - *Path*: [`.agents/skills/agent-sort/SKILL.md`](file:///home/ron/Projects/Kaup/.agents/skills/agent-sort/SKILL.md)
- **`skill-stocktake`**: Audit installed skills and commands for overlap or stale references.
  - *Triggers*: `skill audit`, `skill stocktake`
- **`skill-scout`**: Search local, marketplace, and GitHub sources for existing skills before building new ones.
  - *Triggers*: `find skill`, `search marketplace`
- **`rules-distill`**: Distill recurring skill patterns into markdown rule files.
  - *Triggers*: `distill rules`, `extract guidelines`
- **`configure-ecc`**: Interactively install, update, or reconfigure ECC surfaces.
  - *Triggers*: `configure ecc`, `reinstall ecc`
- **`context-budget`**: Audit token consumption across skills, agents, rules, and MCP servers.
  - *Triggers*: `context budget`, `token audit`
- **`strategic-compact`**: Planned context compaction at logical task milestones.
  - *Triggers*: `compact context`, `phase handoff`
