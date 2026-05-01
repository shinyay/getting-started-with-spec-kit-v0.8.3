# 📖 Spec-Driven Development — Deep-Dive Chapter Series

> **A comprehensive, tool-agnostic guide to the SDD methodology in 8 chapters.**

This directory contains an 8-chapter deep-dive series on Spec-Driven Development (SDD) — from the problem it solves to practicing it today. Each chapter is standalone but linked; read them in order for the full picture, or jump to the topic you need.

**See also:** [SPEC-DRIVEN-DEVELOPMENT.md](../SPEC-DRIVEN-DEVELOPMENT.md) — the hub page with reading paths and quick reference.

---

## Chapter Flow

The chapters follow a natural progression from "why" to "how" to "practice":

```mermaid
graph LR
    C1["① Why SDD?"] --> C2["② Power Inversion"]
    C2 --> C3["③ The 6 Phases"]
    C3 --> C4["④ Constitution"]
    C3 --> C5["⑤ Artifacts & Patterns"]
    C4 --> C6["⑥ Dev Modes"]
    C5 --> C6
    C6 --> C7["⑦ Skill Progression"]
    C7 --> C8["⑧ Practicing SDD"]
    C8 --> C9["⑨ SDD Evolution"]
```

---

## Chapters at a Glance

| # | Chapter | What You'll Learn | Lines | Diagrams |
|---|---------|-------------------|-------|----------|
| **1** | [**Why Spec-Driven Development?**](01-why-sdd.md) | The AI coding paradox, 4 failure patterns of vibe coding, why SDD matters now, industry recognition (Thoughtworks Radar, YC adoption stats) | 501 | 2 |
| **2** | [**The Power Inversion & Core Principles**](02-power-inversion.md) | SDD's central insight — specs generate code (not the other way around). 6 foundational principles. SDD maturity levels. Intent-Driven Development connection | 482 | 3 |
| **3** | [**The 6 Phases of SDD**](03-six-phases.md) | Complete workflow: Constitution → Specify → Clarify → Plan → Tasks → Implement. Each phase with purpose, artifacts, examples, and pitfalls. Optional Analyze & Checklist phases | 804 | 4 |
| **4** | [**The Constitution — Architectural DNA**](04-constitution.md) | The 9 Articles of Development, 4 Design Philosophies, Phase -1 Gates, constitution density by risk level, writing and evolving your own | 591 | 3 |
| **5** | [**Artifacts & Template Patterns**](05-artifacts-and-patterns.md) | The artifact traceability chain, 7 template patterns that constrain AI, the Compound Effect, context management for AI agents | 454 | 2 |
| **6** | [**Development Modes & Team Workflows**](06-development-modes.md) | Greenfield, Creative Exploration, Brownfield modes. SDD as a team process (spec branches, roles, onboarding). Real-world workflow scenarios | 598 | 2 |
| **7** | [**Skill Progression & Real-World Examples**](07-skill-progression.md) | Beginner → Advanced skill map across 4 difficulty levels. "Aha moments" at each level. Concrete examples from all 18 workshop scenarios | 484 | 3 |
| **8** | [**Practicing SDD Today**](08-practicing-sdd.md) | Tool-agnostic approach, GitHub Spec Kit, 7 alternative frameworks (BMAD, GSD, Ralph Loop, Kiro, OpenSpec, Tessl), anti-patterns, the future of SDD | 473 | 2 |
| **9** | [**The Evolution of SDD**](09-sdd-evolution.md) | From formal methods to agentic workflows — how SDD co-evolves with AI capabilities. 4 eras of AI coding, Spec Kit v0.1→v0.8 evolution (workflow engine, catalog system, `--integration` rename, preset composition), driving forces, invariants, and the honest unknown | ~620 | 3 |

> **Total: ~5,160 lines** · **22 Mermaid diagrams** · **88 GitHub alerts** · **20+ collapsible deep-dives**

---

## 🗺️ Reading Paths

Not sure where to start? Choose the path that fits your goal:

| Your Goal | Start Here | Then Read |
|-----------|-----------|-----------|
| 🆕 **"What is SDD?"** | [Chapter 1](01-why-sdd.md) | → [Chapter 2](02-power-inversion.md) → [Chapter 3](03-six-phases.md) |
| 🤔 **"Should my team adopt SDD?"** | [Chapter 1](01-why-sdd.md) | → [Chapter 8](08-practicing-sdd.md) (comparison + anti-patterns) |
| 🛠️ **"How do I practice SDD?"** | [Chapter 3](03-six-phases.md) | → [Chapter 8](08-practicing-sdd.md) (quick start checklist) |
| 📚 **"I want the full picture"** | [Chapter 1](01-why-sdd.md) | → Chapters 2–8 in order |
| 🎓 **"I'm running the workshop"** | [Chapter 3](03-six-phases.md) | → [Chapter 7](07-skill-progression.md) → [WORKSHOP.md](../WORKSHOP.md) |
| ⚡ **"I need advanced SDD"** | [Chapter 4](04-constitution.md) | → [Chapter 7](07-skill-progression.md) (advanced section) |
| 🔄 **"How did SDD get here?"** | [Chapter 9](09-sdd-evolution.md) | Standalone — covers the full historical arc |

---

## Quick Reference

### The 6 Phases

| # | Phase | One-Line Purpose | Key Artifact |
|---|-------|-----------------|-------------|
| 1 | **Constitution** | Define non-negotiable project principles | `constitution.md` |
| 2 | **Specify** | Describe *what* to build (not *how*) | `spec.md` |
| 3 | **Clarify** ⭐ | Surface hidden assumptions — SDD's highest ROI | Updated `spec.md` |
| 4 | **Plan** | Choose architecture & technology | `plan.md` |
| 5 | **Tasks** | Break down into executable steps | `tasks.md` |
| 6 | **Implement** | Generate code from specifications | Source code |

### The 6 Core Principles

| # | Principle | In One Sentence |
|---|-----------|----------------|
| 1 | **Specs as Lingua Franca** | The spec is the single source of truth — not the code |
| 2 | **Executable Specs** | Specs don't describe code; they generate it |
| 3 | **Continuous Refinement** | Specs improve through structured phases, not ad-hoc edits |
| 4 | **Research-Driven Context** | Decisions grounded in investigation, not AI defaults |
| 5 | **Bidirectional Feedback** | Production informs specs; specs constrain production |
| 6 | **Branching for Exploration** | Parallel spec branches enable safe experimentation |

---

## Related Resources

| Resource | Description |
|----------|-------------|
| [**SPEC-DRIVEN-DEVELOPMENT.md**](../SPEC-DRIVEN-DEVELOPMENT.md) | Hub page with condensed overview and all reading paths |
| [**WORKSHOP.md**](../WORKSHOP.md) | Facilitator guide — timing, teaching tips, troubleshooting |
| [**SCENARIOS.md**](../SCENARIOS.md) | 18 workshop scenarios across 4 difficulty levels |
| [**README.md**](../README.md) | Repository quick start guide |
| [**spec-driven.md**](https://github.com/github/spec-kit/blob/main/spec-driven.md) | Official SDD methodology reference (Spec Kit repo) |
| [**Thoughtworks Radar**](https://www.thoughtworks.com/radar/techniques/spec-driven-development) | Industry recognition — SDD as "Assess" technique |

---

<p align="center"><em>Part of the <a href="https://github.com/shinyay/getting-started-with-spec-kit-template">Getting Started with Spec Kit</a> workshop.</em></p>
