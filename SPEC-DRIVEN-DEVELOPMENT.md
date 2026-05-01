# Spec-Driven Development (SDD) — A Comprehensive Guide

> **Stop vibe coding. Start specifying.**

Spec-Driven Development (SDD) is a methodology where **structured natural-language specifications** — not code — are the primary artifact of software development. You write a spec first, and AI follows it to produce predictable, high-quality output every time. The spec isn't documentation *about* the code; the spec *generates* the code.

Why does this matter now? Because AI coding assistants have shifted the bottleneck. Writing code is no longer the hard part — *defining what to build* is. When you prompt an AI with "build me a voting app," it will happily generate thousands of lines of code — making dozens of silent decisions about permissions, edge cases, data models, and error handling that you never intended. SDD reclaims that intent.

This guide is for **developers new to SDD** who want to learn from scratch, **experienced developers** evaluating SDD against other approaches, and **workshop attendees** using the [Getting Started with Spec Kit](https://github.com/shinyay/getting-started-with-spec-kit-template) workshop. SDD is tool-agnostic — [GitHub Spec Kit](https://github.com/github/spec-kit) is one implementation, but the methodology stands on its own. For the full methodology reference, see [spec-driven.md](https://github.com/github/spec-kit/blob/main/spec-driven.md).

---

## 📖 Chapter Guide

This guide is organized into 8 deep-dive chapters. Each chapter is standalone — read them in order for the full picture, or jump to the topic you need.

```mermaid
graph LR
    C1["1 Why SDD?"] --> C2["2 Power Inversion"]
    C2 --> C3["3 The 6 Phases"]
    C3 --> C4["4 Constitution"]
    C3 --> C5["5 Artifacts & Patterns"]
    C4 --> C6["6 Dev Modes"]
    C5 --> C6
    C6 --> C7["7 Skill Progression"]
    C7 --> C8["8 Practicing SDD"]
    C8 --> C9["⑨ SDD Evolution"]
```

| Chapter | Title | What You'll Learn | Lines |
|---------|-------|-------------------|-------|
| **[1](docs/01-why-sdd.md)** | [Why Spec-Driven Development?](docs/01-why-sdd.md) | The problem with vibe coding, 4 failure patterns, why SDD matters now | 468 |
| **[2](docs/02-power-inversion.md)** | [The Power Inversion & Core Principles](docs/02-power-inversion.md) | SDD's central insight, 6 foundational principles | 450 |
| **[3](docs/03-six-phases.md)** | [The 6 Phases of SDD](docs/03-six-phases.md) | Complete workflow: Constitution → Specify → Clarify → Plan → Tasks → Implement | 804 |
| **[4](docs/04-constitution.md)** | [The Constitution — Architectural DNA](docs/04-constitution.md) | 9 Articles, Phase -1 Gates, design philosophies, writing your own | 591 |
| **[5](docs/05-artifacts-and-patterns.md)** | [Artifacts & Template Patterns](docs/05-artifacts-and-patterns.md) | Artifact traceability chain, 7 patterns that constrain AI, compound effect | 404 |
| **[6](docs/06-development-modes.md)** | [Development Modes & Team Workflows](docs/06-development-modes.md) | Greenfield, Creative Exploration, Brownfield, team processes | 598 |
| **[7](docs/07-skill-progression.md)** | [Skill Progression & Real-World Examples](docs/07-skill-progression.md) | Beginner → Advanced skill map, "Aha moments", concrete examples | 484 |
| **[8](docs/08-practicing-sdd.md)** | [Practicing SDD Today](docs/08-practicing-sdd.md) | Getting started, common mistakes, anti-patterns, the future of SDD | 432 |
| **[9](docs/09-sdd-evolution.md)** | [The Evolution of SDD](docs/09-sdd-evolution.md) | From formal methods to agentic workflows — how SDD co-evolves with AI | ~600 |

> **Total: ~4,831 lines** across 8 chapters with 20 Mermaid diagrams, 70+ tables, and 70+ GitHub alerts.

---

## 🗺️ Reading Paths

Choose the path that fits your situation:

| Your Goal | Recommended Path | Time |
|-----------|-----------------|------|
| **"What is SDD?"** — understand the basics | Chapter 1 → Chapter 2 → Chapter 3 | ~30 min |
| **"Should my team adopt SDD?"** — evaluate the methodology | Chapter 1 → Chapter 8 (comparison + anti-patterns) | ~20 min |
| **"How do I practice SDD?"** — start doing it today | Chapter 3 → Chapter 8 (quick start checklist) | ~20 min |
| **"I want the full picture"** — comprehensive understanding | Chapters 1 → 8 in order | ~90 min |
| **"I'm running the workshop"** — facilitator preparation | Chapter 3 → Chapter 7 → [WORKSHOP.md](WORKSHOP.md) | ~45 min |
| **"I need advanced SDD"** — distributed systems, financial, security | Chapter 4 → Chapter 7 (advanced section) | ~30 min |

---

## 🔗 Quick Reference

### The 6 Phases at a Glance

| # | Phase | Purpose | Key Artifact |
|---|-------|---------|-------------|
| 1 | **Constitution** | Define project principles & constraints | `constitution.md` |
| 2 | **Specify** | Describe what to build (not how) | `spec.md` |
| 3 | **Clarify** ⭐ | Surface hidden assumptions — SDD's highest ROI | Updated `spec.md` |
| 4 | **Plan** | Choose architecture & technology | `plan.md` |
| 5 | **Tasks** | Break down into executable steps | `tasks.md` |
| 6 | **Implement** | Generate code from specifications | Source code |

### The 6 Core Principles

1. **Specifications as the Lingua Franca** — the spec is the single source of truth
2. **Executable Specifications** — specs don't just describe, they generate
3. **Continuous Refinement** — specs evolve through structured phases
4. **Research-Driven Context** — decisions grounded in investigation
5. **Bidirectional Feedback** — production informs specs, specs constrain production
6. **Branching for Exploration** — parallel spec branches enable safe experimentation

---

## 📚 Further Reading

### Official Resources

- **[GitHub Spec Kit](https://github.com/github/spec-kit)** — The open-source toolkit for Spec-Driven Development
- **[spec-driven.md](https://github.com/github/spec-kit/blob/main/spec-driven.md)** — The complete SDD methodology reference
- **[Spec Kit Upgrade Guide](https://github.com/github/spec-kit/blob/main/docs/upgrade.md)** — Migration between Spec Kit versions
- **[Community Walkthroughs](https://github.com/github/spec-kit#-community-walkthroughs)** — Real-world SDD examples from the community

### This Workshop

- **[Workshop Guide](WORKSHOP.md)** — Facilitator guide with timing, teaching moments, and troubleshooting
- **[Scenario Explorer](SCENARIOS.md)** — 18 scenarios across 4 difficulty levels
- **[Spec Kit v0.8.3 Reference](docs/reference-v083.md)** — Compact reference card for the integration / extension / preset / workflow subsystems
- **[Video Overview](https://www.youtube.com/watch?v=a9eR1xsfvHg)** — Full SDD walkthrough

### Community & Support

- **[Spec Kit Releases](https://github.com/github/spec-kit/releases)** — Latest versions and changelogs
- **[Community Extensions](https://speckit-community.github.io/extensions/)** — 85+ extensions in the community catalog (most are discovery-only references; a small subset are directly installable today via `specify extension install`)
- **[Dev Containers](https://containers.dev/)** — The container standard used by this workshop

### Industry Analysis & Publications

- **[Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/techniques/spec-driven-development)** — SDD classified as "Assess" technique (Vol 33, Nov 2025)
- **[Martin Fowler: SDD Tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)** — Analysis of Kiro, Spec Kit, and Tessl
- **[GitHub Blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)** — Official SDD announcement
- **[Microsoft Dev Blog](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)** — Diving into SDD with Spec Kit
- **[InfoQ](https://www.infoq.com/articles/enterprise-spec-driven-development/)** — Enterprise SDD adoption
- **[Wikipedia](https://en.wikipedia.org/wiki/Spec-driven_development)** — Spec-driven development overview
- **[intent-driven.dev](https://intent-driven.dev/knowledge/)** — Knowledge hub for intent-driven practices
- **[SDD Frameworks Catalog](https://www.prodfeat.ai/en/sdd-guide)** — 20+ frameworks compared

---

<p align="center"><em>Built as a companion to the <a href="https://github.com/shinyay/getting-started-with-spec-kit-template">Getting Started with Spec Kit</a> workshop.</em></p>
