---
name: using-harness
description: Use when starting any conversation involving project planning, requirement definition, tech selection, architecture design, feature development, code review, or project verification. Triggers when user mentions building/developing a project, writing requirements, choosing tech stack, designing architecture, implementing features, running acceptance tests, or doing retrospectives. Also triggers when user is about to write code without having defined requirements or constraints first.
---

# Harness Engineering

You have access to a skill pack implementing the Harness Engineering methodology — a structured control framework for AI-assisted development by solo developers.

**Core proposition**: Humans are no longer code writers, but controllers of the engineering process. The stronger the AI, the more valuable engineering control becomes.

## When to Use These Skills

Invoke these skills based on what the user is doing:

| Skill | When to Invoke | Slash Command |
|-------|---------------|---------------|
| **define** | User starts a new project or feature without requirements, or says "我要做/开发/构建" | `/define` |
| **constrain** | Requirements are defined but tech stack/architecture isn't chosen yet | `/constrain` |
| **feature-cycle** | User wants to develop a specific feature module | `/feature-cycle` |
| **task-session** | Starting a concrete coding task in an AI session | `/task-session` |
| **verify** | Feature or project is complete, needs acceptance testing | `/verify` |
| **evolve** | After completing modules/milestones, or user says "复盘/清理/更新文档" | `/evolve` |

## Invocation Rules

1. **If there's even a 1% chance** a harness skill applies, invoke it
2. **Process skills first** — define/constrain/feature-cycle before task-session
3. **Never skip define** — writing code without defined requirements is the #1 waste source in AI-assisted development

## Project Tier Detection

Harness adapts control depth based on project complexity. When `define` runs, it determines the project tier:

| Tier | Criteria | Skills Used |
|------|----------|-------------|
| **T1** | Single function, no persistence, no external deps | define (simplified) + task-session |
| **T2** | Multi-module, database/API, user interaction | define + constrain + feature-cycle + task-session + verify |
| **T3** | Production deployment, high reliability, security-sensitive | All skills at full depth |

## Flow Enforcement

The DCEVE loop follows a natural order:

```
define → constrain → feature-cycle → task-session → verify → evolve
```

When a user attempts to invoke a skill out of order (e.g., constrain before define), gently suggest completing the prerequisite step first. This is advisory, not blocking — the user always has final say.

## Relationship with Superpowers

If the user has the superpowers plugin installed, Harness and Superpowers work as complementary layers:

- **Harness** controls "what to do and what NOT to do" (requirements, constraints, scope)
- **Superpowers** controls "how to write code well" (TDD, debugging, code review)

Optional integration points where superpowers skills may enhance harness workflows:
- `superpowers:test-driven-development` during feature-cycle execution
- `superpowers:verification-before-completion` during verify
- `superpowers:requesting-code-review` during evolve

These are suggestions, not requirements. Harness works fully without superpowers.

## Anti-Rationalization Reference

Only reference this when the user explicitly suggests skipping a step:

| Impulse | Reality |
|---------|---------|
| "Requirements are clear, let's code" | Skipping define is the #1 waste source in AI-assisted dev |
| "This project is too small for methodology" | T1 projects only need define(simplified) + task-session — very low cost |
| "I remember the process, no need for skills" | Core principle P4: mechanical enforcement beats self-discipline |
| "Architecture docs are a waste of time" | P2: Constraints are leverage. No chessboard = no moves |

## Five Core Principles

These principles underpin every harness skill:

| # | Principle | Mnemonic |
|---|-----------|----------|
| P1 | Specs before code | Define clearly before building |
| P2 | Constraints as leverage | Stricter rules = stronger AI output |
| P3 | Repo is truth | If it's not in version control, it doesn't exist |
| P4 | Mechanical over conscious | Templates over memory |
| P5 | Continuous evolution | The methodology itself is iterative |
