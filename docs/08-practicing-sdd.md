# Chapter 8: Practicing SDD Today

> **Getting started, common mistakes, anti-patterns, and the future of specification-driven development**

[← Previous: Skill Progression](07-skill-progression.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md)

You have read seven chapters. You understand the *why* (Chapter 1), the *power inversion* (Chapter 2), the *lifecycle* (Chapters 3–5), the *tooling* (Chapter 6), and the *skill ladder* (Chapter 7). Now it is time to close the laptop lid on theory and open it on practice. This final chapter gives you everything you need to start — or improve — your SDD practice today: side-by-side comparisons with traditional development, common mistakes to avoid, anti-patterns that derail teams, a concrete quick-start checklist, and a glimpse at where specification-driven development is heading.

---

## 1 · SDD vs Traditional Development

Before adopting any methodology you deserve an honest comparison. The table below contrasts traditional "code-first" workflows with SDD across eight dimensions that matter in day-to-day engineering.

| Dimension | Traditional Development | Spec-Driven Development |
|---|---|---|
| **Central asset** | Source code | Living specification |
| **Maintenance approach** | Fix code, hope docs catch up | Evolve spec, regenerate code |
| **Pivoting cost** | High — rewrite code, tests, docs | Low — update spec, re-plan, regenerate |
| **Developer role** | Author every line | Specify intent, review AI output |
| **Onboarding** | Read code + tribal knowledge | Read spec + constitution |
| **SDLC phase focus** | Implementation (~70 % of time) | Specification & clarification (~60 %) |
| **Documentation** | After-the-fact, often stale | Spec *is* the documentation |
| **Edge-case discovery** | In QA / production | During Clarify phase |

> [!NOTE]
> SDD does not eliminate implementation. It shifts where you spend your *thinking* time — from syntax and plumbing to intent and constraints.

### Time ROI example

Consider building a **real-time chat feature** (similar to parts of [Scenario E — Collaborative Whiteboard](../scenarios/E-collaborative-whiteboard/)):

| Activity | Traditional | SDD |
|---|---|---|
| Gather requirements | 1 h meeting + follow-ups | Constitution + Specify: 30 min |
| Clarify edge cases | Discovered mid-sprint (2 h rework) | Clarify phase: 15 min |
| Implementation | 6 h hand-coding | Plan → Tasks → AI-generate: 30 min |
| Debugging + fixes | 2 h | Review AI output + iterate: 15 min |
| Documentation | 1 h (often skipped) | Already in the spec |
| **Total** | **~12 h** | **~90 min** |

The numbers scale with project complexity. For a four-star scenario like [Scenario P — OrderFlow Saga](../scenarios/P-orderflow-saga/) or [Scenario Q — PlugKit Runtime](../scenarios/Q-plugkit-runtime/), the gap widens further because the Clarify phase catches integration mistakes that would otherwise surface only during end-to-end testing.

---

## 2 · Where SDD Shines vs Where It's Overkill

SDD is not a universal hammer. Knowing *when* to apply it is as important as knowing *how*.

| Best for ✅ | Overkill for ⛔ |
|---|---|
| Production systems with long lifespans | Throwaway shell scripts |
| Team projects (≥ 2 developers) | Solo learning exercises / tutorials |
| AI-assisted or AI-generated codebases | One-off data migrations you will never rerun |
| Financial, security, or compliance domains ([Scenario C](../scenarios/C-oidc-sso-rbac/), [Scenario D](../scenarios/D-stripe-subscriptions/)) | Weekend hackathon prototypes (first 4 hours) |
| Microservice / distributed architectures ([Scenario F](../scenarios/F-event-ingestion-pipeline/), [Scenario P](../scenarios/P-orderflow-saga/)) | Static landing pages with no logic |

> [!TIP]
> **The transition point:** If your "throwaway prototype" survives longer than one sprint, stop and write a constitution. That is the moment SDD pays for itself — before technical debt compounds.

### The prototyping-to-SDD handoff

Many projects start as exploratory code. That is fine — even encouraged. The danger is *staying* in prototype mode after the idea is validated. When you catch yourself saying "I'll clean it up later," that is the signal to:

1. Write a constitution capturing the validated idea.
2. Run Specify to turn learnings into a spec.
3. Let the old prototype code inform — not constrain — the AI-generated implementation.

This is exactly the journey you practice in the one-star scenarios ([Scenario A](../scenarios/A-quickretro/), [Scenario J](../scenarios/J-pomodoro-timer/), [Scenario K](../scenarios/K-markdownpad/)) before graduating to multi-service architectures.

---

## 3 · Getting Started: Tool-Agnostic

You do not need specialized tools to practice SDD. All you need is:

- **Any AI assistant** (ChatGPT, Claude, Gemini, Copilot, local models — anything)
- **Git** for version control
- **Discipline** to follow the six phases

The following diagram shows a minimal, tool-agnostic workflow that anyone can adopt today using plain Markdown files and any AI chat interface.

```mermaid
graph LR
    A[constitution.md] --> B[spec.md]
    B --> C[clarify.md]
    C --> D[plan.md]
    D --> E[tasks.md]
    E --> F[Implementation]
    F -->|feedback| B
    style A fill:#4a9eff,color:#fff
    style B fill:#4a9eff,color:#fff
    style F fill:#2ea44f,color:#fff
```

### Markdown workflow

Create four files at the root of any project:

| File | Maps to phase | Contents |
|---|---|---|
| `constitution.md` | Constitution (Phase 0) | Vision, constraints, personas, non-goals |
| `spec.md` | Specify (Phase 1) | Features, acceptance criteria, data models |
| `clarify.md` | Clarify (Phase 2) | Questions raised, answers decided, edge cases |
| `plan.md` | Plan + Tasks (Phases 3–4) | Ordered implementation steps with task list |

> [!IMPORTANT]
> Commit these files into Git alongside your code. They *are* your project documentation, your onboarding guide, and your AI prompt context — all in one place.

<details>
<summary><strong>Template: Minimal constitution.md</strong></summary>

```markdown
# Project Constitution

## Vision
One sentence describing what this project does and for whom.

## Constraints
- Language / framework:
- Must integrate with:
- Performance budget:
- Accessibility requirement:

## Personas
1. **Primary user** — …
2. **Admin** — …

## Non-Goals
- Things this project will NOT do (v1).
```

</details>

<details>
<summary><strong>Template: Minimal spec.md</strong></summary>

```markdown
# Specification

## Feature 1: [Name]
**User story:** As a [persona], I want [action] so that [outcome].

### Acceptance criteria
- [ ] Given … when … then …
- [ ] Given … when … then …

### Data model
| Field | Type | Constraints |
|-------|------|-------------|
| id    | UUID | PK          |

### Edge cases
- What happens when …?

## Feature 2: [Name]
…
```

</details>

You do not need GitHub Spec Kit, `specify`, or any proprietary tool. **You need the habit of writing intent before code.** The tools just make the habit faster and more consistent.

---

## 4 · Getting Started: With GitHub Spec Kit

If you want to accelerate the workflow described above, [GitHub Spec Kit](https://github.com/github/spec-kit) provides purpose-built tooling that maps directly to the six SDD phases.

### The `specify` CLI

The command-line interface is the primary entry point:

```bash
# Initialize a new project constitution
specify init . --integration copilot

# Generate a specification from the constitution
specify spec

# Run the clarify loop — AI asks questions, you answer
specify clarify

# Produce an implementation plan
specify plan

# Break the plan into atomic tasks
specify tasks
```

Each command reads the artifacts produced by previous phases, maintaining a coherent chain from intent to implementation.

### Slash commands for AI agents

When working inside an AI chat environment (GitHub Copilot Chat, VS Code, etc.), Spec Kit exposes `/speckit.*` slash commands that map to the same six phases:

| Slash command | Phase | What it does |
|---|---|---|
| `/speckit.constitution` | Constitution | Scaffold or refine the project constitution |
| `/speckit.specify` | Specify | Generate or update the specification |
| `/speckit.clarify` | Clarify | Initiate the clarification loop |
| `/speckit.plan` | Plan | Produce an ordered implementation plan |
| `/speckit.tasks` | Tasks | Decompose the plan into atomic tasks |
| `/speckit.implement` | Implement | Generate code from a specific task |

> [!TIP]
> Spec Kit v0.8.3 supports **29 AI integrations** — from GitHub Copilot and Claude to local models. See the [Spec Kit documentation](https://github.com/github/spec-kit) for the full compatibility matrix and the extensions / presets ecosystem (85+ extensions, 13 presets in the community catalog).

### Community walkthroughs

The workshop scenarios in this repository are designed to be practiced with Spec Kit. Start with a one-star scenario like [Scenario J — Pomodoro Timer](../scenarios/J-pomodoro-timer/) to feel the flow, then progress through the [skill ladder](07-skill-progression.md) at your own pace.

---

### The SDD Ecosystem — Alternative Frameworks & Tools

GitHub Spec Kit is one of several SDD frameworks. The ecosystem has grown rapidly since 2025, with tools targeting different team sizes, project types, and workflow preferences.

| Framework | Best For | Agent Depth | Key Strength | Trade-off |
|-----------|----------|-------------|-------------|-----------|
| **[GitHub Spec Kit](https://github.com/github/spec-kit)** | Greenfield, open source | Medium | Strong templates, 29 integrations, 85+ extensions | Less suited for brownfield |
| **[BMAD Method](https://github.com/bmad-method/BMAD-METHOD)** | Large, complex projects | Very High (21 AI agents) | Full-stack agent orchestration | Overkill for small tasks |
| **[GSD](https://github.com/cameronsjo/spec-compare)** | Fast, practical teams | Moderate | Quick, minimal overhead | Not deep for complex projects |
| **[Ralph Loop](https://github.com/geoffreyhuntley/ralph)** | Intent-focused iteration | Low/Medium | Feedback-oriented, easy to adopt | Less formal structure |
| **[Amazon Kiro](https://kiro.dev/)** | AWS-native development | Medium | IDE-integrated, enforced staged workflow | Tied to AWS ecosystem |
| **[OpenSpec](https://github.com/Fission-AI/OpenSpec)** | Incremental changes | Low | Simple modifications | Minimal as sole driver |
| **[Tessl](https://www.tessl.io/)** | Spec-as-source vision | High | Spec IS the artifact, not code | Enterprise pricing |

> [!TIP]
> **How to choose:** Start with GitHub Spec Kit for greenfield projects with AI agents. Consider BMAD for regulated enterprise projects. Use GSD or Ralph Loop for rapid iteration. Evaluate Kiro if you're in the AWS ecosystem. The most effective teams often **blend** approaches — planning with one framework, executing with another.

For a comprehensive comparison, see the [SDD Frameworks Catalog](https://www.prodfeat.ai/en/sdd-guide) and [Martin Fowler's SDD tools analysis](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html).

---

## 5 · Quick Start Checklist

Six steps from zero to your first SDD-driven feature:

1. **Choose a project** — pick something real, not a toy. A new API endpoint, a refactored module, or any [workshop scenario](../SCENARIOS.md).
2. **Write the constitution** — 10 minutes. Vision, constraints, personas, non-goals. Commit it.
3. **Run Specify** — let AI draft the spec from your constitution. Review every line.
4. **Run Clarify** — answer every question the AI raises. This is where 80 % of bugs die.
5. **Plan → Tasks** — let AI decompose the work. Verify tasks trace back to spec items.
6. **Implement & verify** — generate code, then *read* it. Check acceptance criteria. If something is wrong, update the **spec first**, not the code.

> [!WARNING]
> Step 6 is where most beginners slip. When AI output is wrong, the instinct is to patch the code. Resist. Fix the spec, regenerate, and the fix propagates everywhere.

---

## 6 · Common Mistakes

Every team new to SDD makes predictable mistakes. Here are the six most frequent — and how to fix them.

### Mistake 1: Skipping Clarify

**What happens:** You go straight from Specify to Plan because the spec "looks good enough."
**Why it hurts:** Ambiguities survive into implementation. AI fills gaps with assumptions you never approved — the same "vibe coding" problem SDD was designed to prevent.
**How to fix:** Treat Clarify as mandatory. Even if the AI only raises three questions, those three questions often catch the costliest misunderstandings. Scenarios like [Scenario C — OIDC SSO + RBAC](../scenarios/C-oidc-sso-rbac/) demonstrate how a single unanswered question about token expiry can cascade into a security vulnerability.

### Mistake 2: Adding tech choices during Specify

**What happens:** The specification says "Use PostgreSQL with pgvector" or "Implement in Rust."
**Why it hurts:** Technology choices belong in the Constitution (constraints) or the Plan phase. Embedding them in the spec couples *what* to *how* and blocks AI from exploring better solutions.
**How to fix:** Keep Specify focused on behaviour and data. Move tech choices to the constitution's constraints section.

### Mistake 3: Phantom tasks

**What happens:** During the Tasks phase, AI invents tasks that have no corresponding spec item.
**Why it hurts:** You build features nobody asked for, inflating scope and introducing untested surface area.
**How to fix:** Every task must trace back to a spec feature. If a task cannot be linked, either add the feature to the spec (through a full Specify → Clarify cycle) or delete the task.

### Mistake 4: Accepting AI-added features without spec update

**What happens:** During implementation, AI generates a "nice-to-have" feature. You keep it because it looks useful.
**Why it hurts:** The spec no longer matches the codebase. Next time you regenerate, the feature disappears — or worse, it stays but conflicts with future spec changes.
**How to fix:** If the feature is valuable, pause implementation, update the spec, re-clarify, and then proceed.

### Mistake 5: Over-engineering without Phase -1 gates

**What happens:** You spend days perfecting a spec before writing any code.
**Why it hurts:** Analysis paralysis. SDD is iterative — the spec evolves with each implementation cycle.
**How to fix:** Time-box each phase. For a two-star scenario, Constitution should take ≤ 15 minutes, Specify ≤ 30 minutes, Clarify ≤ 15 minutes. Ship, learn, update the spec.

### Mistake 6: Not updating specs when requirements change

**What happens:** A stakeholder changes a requirement. You update the code directly and "plan to update the spec later."
**Why it hurts:** Spec drift (see Anti-Patterns below). Within weeks the spec is fiction, and you are back to tribal knowledge.
**How to fix:** Enforce a simple rule: **no code change without a spec change**. Code reviews should check for a matching spec diff.

### Summary of mistakes

| # | Mistake | Phase affected | Severity | Fix in one sentence |
|---|---|---|---|---|
| 1 | Skipping Clarify | Clarify | 🔴 Critical | Make Clarify mandatory with a minimum question count. |
| 2 | Tech in Specify | Specify | 🟡 Medium | Move tech choices to Constitution constraints. |
| 3 | Phantom tasks | Tasks | 🟡 Medium | Require every task to link to a spec item. |
| 4 | Unspecified AI features | Implement | 🔴 Critical | Update spec before keeping any AI-added feature. |
| 5 | Over-engineering | All | 🟡 Medium | Time-box every phase. |
| 6 | Stale specs | All | 🔴 Critical | No code diff without a spec diff. |

---

## 7 · SDD Anti-Patterns

Mistakes are things you do *by accident*. Anti-patterns are things you do *on purpose* that feel right but lead to failure.

### Anti-Pattern: Spec Theater 🎭

**Description:** You write beautiful, detailed specs that nobody reads and no AI consumes. The spec is a ritual performed for process compliance, not for engineering value.
**How to avoid:** Specs must be *consumed* — by AI during implementation, by reviewers during PRs, by new team members during onboarding. If a spec is not referenced at least once per sprint, question whether it is serving its purpose.

### Anti-Pattern: Spec Waterfall 🌊

**Description:** You treat SDD as Big Design Up Front — spending weeks writing the "perfect" specification before any code is written.
**How to avoid:** SDD is iterative. The lifecycle is a loop, not a waterfall. Constitution → Specify → Clarify → Plan → Tasks → Implement → *learn* → update Constitution → Specify again. Two-star scenarios like [Scenario L — RecipeBox](../scenarios/L-recipebox/) and [Scenario M — ShortLink](../scenarios/M-shortlink/) are excellent for practicing this iterative rhythm.

### Anti-Pattern: Spec Drift 🌫️

**Description:** Code evolves through hotfixes, PR reviews, and production incidents, but the spec is never updated. Within a quarter, spec and code tell different stories.
**How to avoid:** Add a "spec check" step to your PR template. Every pull request that changes behaviour must include a corresponding spec update. Treat spec drift the same way you treat test rot — as a build failure.

### Anti-Pattern: Spec Perfectionism ✨

**Description:** You refuse to move to the Plan phase until every edge case is enumerated, every data model is normalized, and every error message is worded.
**How to avoid:** Aim for "good enough to implement the next increment." The Clarify phase catches major gaps; implementation catches the rest. Perfection is the enemy of shipping. Start with [Scenario A — QuickRetro](../scenarios/A-quickretro/) to build confidence that imperfect specs still produce excellent results.

- **Context Rot** — In long AI conversations, the agent gradually loses earlier context. Without spec anchoring, generated code contradicts earlier decisions. Fix: load relevant spec sections explicitly for each task.
- **"Who Is the Spec For?"** — Specs that try to serve humans, AI agents, and business stakeholders simultaneously end up serving none well. Fix: write specs for humans first; AI reads the same spec but benefits from its structure.
- **Spec Overhead** — Generating so many spec artifacts that the review burden exceeds the value. Fix: start minimal (constitution + spec + plan), add artifacts only when complexity demands them.

---

## 8 · The Transformation

SDD is not just a workflow change — it is a conceptual transformation in what it means to build software.

The following diagram illustrates the three fundamental shifts that SDD introduces to the software development process.

```mermaid
stateDiagram-v2
    state "Traditional" as T {
        [*] --> WriteCode
        WriteCode --> FixBugs
        FixBugs --> WriteCode
        FixBugs --> WriteDocs
        WriteDocs --> [*]
    }
    state "SDD" as S {
        [*] --> WriteSpec
        WriteSpec --> ClarifySpec
        ClarifySpec --> GenerateCode
        GenerateCode --> ReviewOutput
        ReviewOutput --> EvolveSpec
        EvolveSpec --> WriteSpec
    }
```

### What changes

| Aspect | Before SDD | After SDD |
|---|---|---|
| **Central asset** | Source code | Living specification |
| **Maintenance** | Fix code, update docs (maybe) | Evolve spec, regenerate code |
| **Developer role** | Line-by-line author | Intent architect + reviewer |
| **Knowledge transfer** | "Ask Sarah, she wrote that module" | "Read the spec" |
| **AI relationship** | Autocomplete assistant | Full-cycle implementation partner |

### The lingua franca shift

When the spec becomes the primary artifact, it also becomes the shared language between product managers, designers, engineers, QA, and AI agents. Everyone reads the same document. Misalignment surfaces during Clarify — not during the demo. This shift is especially visible in multi-concern scenarios like [Scenario G — Terraform + GitHub Actions](../scenarios/G-terraform-github-actions/) and [Scenario I — API Versioning Migration](../scenarios/I-api-versioning-migration/), where infrastructure, backend, and DevOps teams must agree on a single source of truth.

### Bidirectional feedback

In mature SDD practice, the feedback loop is bidirectional:

- **Spec → Code:** AI generates implementation from the spec.
- **Code → Spec:** Production telemetry, error rates, and user feedback flow back into the spec as new constraints or revised acceptance criteria.

This is the end-state vision: a living system where specs and code co-evolve continuously, not a one-shot "write spec, generate code, ship."

---

## 9 · The Future of SDD

### From AI-assisted to AI-generated

Today, AI assists with each phase — drafting specs, asking clarifying questions, generating plans. Tomorrow, AI agents will own entire phases autonomously. The human role shifts from *operator* to *governor*: you set the constitution, approve key decisions, and audit outputs.

Multi-agent workflows are already emerging: one agent writes the spec, another critiques it, a third generates the implementation, and a fourth reviews the code for spec compliance. Scenarios like [Scenario Q — PlugKit Runtime](../scenarios/Q-plugkit-runtime/) and [Scenario R — FlagShip Feature Flags](../scenarios/R-flagship-feature-flags/) give you a taste of this complexity.

### Spec evolution as continuous activity

Specs will not be written once and "maintained." They will evolve continuously through automated feedback loops — monitoring dashboards update constraints, user analytics refine personas, A/B test results adjust acceptance criteria. The spec becomes a living digital twin of the product's intended behaviour.

### The bidirectional feedback vision

Imagine a system where:

1. A production error triggers an automated spec amendment (new edge case added).
2. The Clarify agent validates the amendment against existing constraints.
3. The Plan agent proposes a fix path.
4. The Tasks agent creates the implementation ticket.
5. The human reviews and approves.

That is not science fiction — it is the logical endpoint of the patterns you are already practicing in this workshop.

### Multi-agent SDD workflows

As AI agents become more capable, the SDD lifecycle becomes a coordination protocol between specialized agents:

- **Constitution Agent** — maintains project vision and constraints.
- **Spec Agent** — translates intent into structured specifications.
- **Clarify Agent** — identifies gaps and ambiguities.
- **Plan Agent** — optimises implementation order.
- **Task Agent** — decomposes plans into atomic units.
- **Implement Agent** — generates and tests code.

> [!IMPORTANT]
> The future of SDD is not "AI replaces developers." It is "developers who specify clearly will leverage AI to build 10× faster and 10× more reliably than those who vibe-code." Your competitive advantage is your ability to *think precisely about intent*.

> [!NOTE]
> For a complete history of how SDD evolved from formal methods through prompt engineering to agentic workflows, and an honest assessment of what drives ongoing change, see [Chapter 9: The Evolution of SDD](09-sdd-evolution.md).

---

## 10 · Chapter Summary & Call to Action

You have completed the full SDD deep-dive series. Here is what you now know:

- **Chapter 1** — [Why SDD](01-why-sdd.md): The problem of building the wrong software faster.
- **Chapter 2** — [Power Inversion](02-power-inversion.md): Specifications as the primary artifact.
- **Chapters 3–5** — The six-phase lifecycle: Constitution → Specify → Clarify → Plan → Tasks → Implement.
- **Chapter 6** — Tooling: `specify` CLI and `/speckit.*` slash commands.
- **Chapter 7** — [Skill Progression](07-skill-progression.md): The four-tier difficulty ladder (⭐ → ⭐⭐⭐⭐).
- **Chapter 8** — This chapter: Practice, mistakes, anti-patterns, and the future.

### Your next step

Pick **one** scenario from the [Scenarios page](../SCENARIOS.md) and complete it end-to-end. Not tomorrow. Not next sprint. **Today.**

| Your experience level | Recommended starting scenario | Difficulty |
|---|---|---|
| New to SDD | [A — QuickRetro](../scenarios/A-quickretro/) or [J — Pomodoro Timer](../scenarios/J-pomodoro-timer/) | ⭐ |
| Comfortable with basics | [L — RecipeBox](../scenarios/L-recipebox/) or [M — ShortLink](../scenarios/M-shortlink/) | ⭐⭐ |
| Ready for real-world complexity | [F — Event Ingestion Pipeline](../scenarios/F-event-ingestion-pipeline/) or [N — KanbanFlow](../scenarios/N-kanbanflow/) | ⭐⭐⭐ |
| Seeking mastery | [P — OrderFlow Saga](../scenarios/P-orderflow-saga/) or [Q — PlugKit Runtime](../scenarios/Q-plugkit-runtime/) | ⭐⭐⭐⭐ |

### The one thing to remember

> **Stop vibe coding. Start specifying.**

Every hour you invest in clear, structured specifications saves ten hours of debugging, reworking, and explaining. The AI is ready. The tools are ready. The methodology is proven across all 18 scenarios in this workshop. The only missing piece is *you*.

Open your terminal. Type `specify init . --integration copilot`. And build something extraordinary — on purpose.

### Industry Analysis & Community Resources

| Resource | What It Covers |
|----------|---------------|
| **[Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/techniques/spec-driven-development)** | SDD classified as "Assess" technique (Vol 33, Nov 2025) |
| **[Martin Fowler: SDD Tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html)** | Deep analysis of Kiro, Spec Kit, and Tessl approaches |
| **[GitHub Blog: SDD Announcement](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)** | Official Spec Kit launch and SDD vision |
| **[Microsoft Dev Blog](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)** | "Diving Into Spec-Driven Development With GitHub Spec Kit" |
| **[InfoQ: Enterprise SDD](https://www.infoq.com/articles/enterprise-spec-driven-development/)** | Adoption patterns, challenges, and cultural change at scale |
| **[Wikipedia: SDD](https://en.wikipedia.org/wiki/Spec-driven_development)** | Community-maintained methodology overview |
| **[intent-driven.dev](https://intent-driven.dev/knowledge/)** | Knowledge hub for intent-driven and spec-driven practices |
| **[Red Hat: 4 Pillars of AI Coding](https://developers.redhat.com/articles/2026/03/30/vibes-specs-skills-agents-ai-coding)** | Vibes, specs, skills, and agents framework |
| **[Net Ninja: Spec Kit Tutorials](https://www.youtube.com/playlist?list=PL4cUxeGkcC9h9RbDpG8ZModUzwy45tLjb)** | Step-by-step video series covering every Spec Kit command |
| **[MS Learn: Implement SDD](https://microsoftlearning.github.io/mslearn-github-copilot-dev/Instructions/Labs/LAB_AK_14_implement-spec-driven-development.html)** | Hands-on lab for implementing SDD with GitHub Copilot |
| **[SDD Frameworks Catalog](https://www.prodfeat.ai/en/sdd-guide)** | Comprehensive catalog of 20+ SDD frameworks |

---

[← Previous: Skill Progression](07-skill-progression.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: SDD Evolution →](09-sdd-evolution.md)
