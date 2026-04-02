# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is **Harness Engineering (缰绳工程)** — a methodology repository for structured AI-assisted development by solo developers. It is NOT a software project with source code. It provides:

- A complete methodology document (METHODOLOGY.md) defining the DCEVE control loop
- A quick-reference card (QUICK-REFERENCE.md)
- Reusable templates for applying the methodology to real projects

The methodology is language-agnostic and tool-agnostic, designed for developers using any AI coding assistant.

## Repository Structure

```
METHODOLOGY.md          # Full methodology: theory + practice (~740 lines)
QUICK-REFERENCE.md      # Single-page cheat sheet (~119 lines)
README.md               # Project overview and template index
templates/              # Copy-and-use templates organized by DCEVE phase
  PRD-template.md           # Define: requirements spec (six-dimension review)
  feasibility-template.md   # Define: feasibility report
  ADR-template.md           # Constrain: architecture decision record
  AGENTS-template.md        # Constrain: AI context map (~100 lines max)
  ARCHITECTURE-template.md  # Constrain: architecture document
  coding-standards-template.md # Constrain: coding standards
  execution-plan-template.md   # Execute: execution plan with progress tracking
  task-prompt-template.md      # Execute: structured AI task prompt
  verify-checklist-template.md # Verify: verification checklist
```

## Key Concepts

- **DCEVE Control Loop**: Define → Constrain → Execute → Verify → Evolve, running at three nested scales (project / feature / task)
- **Project Complexity Tiers**: T1 (simple scripts), T2 (multi-module apps with persistence), T3 (production SaaS)
- **Six-Dimension Requirement Review**: User, Function, Data, Constraint, Boundary, Dependency
- **Core Principle**: "仓库即真相" — anything not in version control doesn't exist for AI
- **AGENTS.md rule**: Keep under ~100 lines; serve as a map, not a manual

## Working with This Repository

This is a documentation-only repo. Contributions are markdown edits.

- All content is in Chinese (Simplified)
- Commit messages use Chinese with conventional commit prefixes: `feat：`, `fix：`, etc.
- No build system, no tests, no linting

## When Applying Templates to New Projects

Templates are designed to be copied into a target project's `docs/` directory following the standard directory structure defined in METHODOLOGY.md Chapter 3 (Constrain → C3 上下文基建). The recommended target structure:

```
project-root/
├── AGENTS.md
├── ARCHITECTURE.md
├── docs/
│   ├── requirements/    (PRD.md, feasibility.md)
│   ├── architecture/    (tech-decisions/ADR-*.md, module-map.md, interface-contracts.md)
│   ├── standards/       (coding-style.md, naming-conventions.md, file-organization.md)
│   └── plans/           (active/, completed/, backlog.md)
└── src/
```
