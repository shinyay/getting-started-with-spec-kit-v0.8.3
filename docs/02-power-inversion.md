# Chapter 2: The Power Inversion & Core Principles

> **The central insight that makes SDD fundamentally different**

For decades, code was king. SDD inverts the hierarchy: specifications become the primary artifact, and code becomes a generated, disposable byproduct. This chapter explains *why* that inversion matters and introduces the 6 principles that make it work.

---

## Table of Contents

1. [The Power Inversion](#the-power-inversion)
2. [What Makes SDD Different from "Just Writing Documentation"](#what-makes-sdd-different-from-just-writing-documentation)
3. [The 6 Core Principles](#the-6-core-principles)
4. [How Principles Reinforce Each Other](#how-principles-reinforce-each-other)
5. [Common Misconceptions About SDD](#common-misconceptions-about-sdd)
6. [Chapter Summary](#chapter-summary)

---

## The Power Inversion

### Code Was King

For the better part of software history, code occupied the throne. PRDs were written and forgotten. Architecture diagrams drifted out of date within weeks. Design documents lived in wikis that nobody opened after launch. The entire ecosystem of "specification" artifacts — requirements docs, API contracts, data-flow diagrams — existed in service of code. They were scaffolding: useful during construction, discarded once the building stood.

The implicit contract was straightforward:

> **Code is truth. Everything else is good intentions.**

When a design doc said one thing and the code did another, nobody updated the doc. They updated their mental model to match the code. Over time, the only reliable description of what a system did was the system itself — thousands of lines of implementation spread across dozens of files, understood fully by no one.

This wasn't laziness. It was rational behavior under the constraints of the era. Keeping documentation synchronized with code required *manual effort* that yielded *no immediate value*. The code compiled and ran whether the docs were current or not. So the docs decayed, and everyone accepted it as the natural order.

### The Inversion

**SDD inverts this relationship completely.** Specifications don't serve code — code serves specifications.

This isn't a subtle shift in emphasis. It's a fundamental reordering of what matters:

| Aspect | Traditional Development | Spec-Driven Development |
|---|---|---|
| **Primary artifact** | Source code | Specification |
| **Source of truth** | Implementation | Spec document |
| **When conflicts arise** | Code wins | Spec wins |
| **Debugging means** | Fixing code | Fixing the spec |
| **Refactoring means** | Restructuring code | Restructuring for clarity |
| **Maintenance means** | Evolving code | Evolving specifications |
| **Documentation** | Afterthought | IS the product |

The gap between specification and implementation isn't narrowed — it's **eliminated**. Specs and implementation plans become *executable*: they are precise enough to **generate** working code directly. This is intent-driven development. The lingua franca moves from programming languages to structured natural language that humans and AI agents both understand.

> [!IMPORTANT]
> In SDD, debugging means fixing the *spec*, not the code. If the generated code has a bug, the root cause is almost always an imprecise or incorrect specification. Fix the spec, regenerate.

### Visualizing the Inversion

Traditional development treats documentation as a byproduct that inevitably drifts from reality. SDD treats the specification as the single source from which code is generated and continuously validated.

```mermaid
graph LR
    subgraph Traditional["Traditional Development"]
        C1[Code] -->|someone writes| D1[Docs]
        D1 -.->|drifts from| C1
        T1[Time Passes] -.->|docs become stale| D1
    end

    subgraph SDD["Spec-Driven Development"]
        S2[Spec] -->|generates| C2[Code]
        C2 -->|validates against| S2
        S2 -->|evolves via| R2[Refinement]
        R2 -->|improves| S2
    end
```

In the traditional model, documentation starts accurate and decays. In SDD, the spec **is** the system definition — code is regenerated whenever the spec evolves, so drift is structurally impossible.

### What This Means in Practice

- **Intent-driven development**: You describe *what* you want, not *how* to build it. The "how" is generated.
- **Debugging = fixing specs**: When behavior is wrong, trace it back to the specification, not the implementation.
- **Refactoring = restructuring for clarity**: Reorganize the spec for better readability, regenerate with improved structure.
- **Maintaining software = evolving specifications**: New requirements modify the spec; code follows automatically.
- **Onboarding = reading the spec**: New team members understand the system by reading the spec, not reverse-engineering code.

The shift is profound because it changes the *economics* of software. In traditional development, knowledge lives in developers' heads and in code. When developers leave, knowledge leaves. When code grows complex, understanding decays. In SDD, knowledge lives in the specification — an artifact explicitly designed to be read, reviewed, and evolved by humans.

> [!NOTE]
> The Power Inversion doesn't mean code doesn't matter. It means code is a *derived artifact* — like a compiled binary. You don't hand-edit binaries; you edit source. In SDD, the spec is your source.

---

## What Makes SDD Different from "Just Writing Documentation"

This is the most common initial reaction to SDD: "So you just… write really good docs?" No. The difference is structural, not qualitative.

The confusion is understandable. Both documentation and SDD specs are written in human-readable language. Both describe system behavior. But the relationship to code is fundamentally different — and that difference changes everything about how you build, debug, and maintain software.

| Dimension | Documentation | SDD Specifications |
|---|---|---|
| **Timing** | Written *after* code | Written *before* code |
| **Relationship to code** | Describes code | Generates code |
| **Drift** | Inevitable over time | Structurally impossible |
| **Status** | Optional, "nice to have" | Primary artifact |
| **Audience** | Humans only | Humans AND AI agents |
| **Precision** | Narrative, approximate | Structured, executable |
| **Identity** | "The spec describes the product" | "The spec IS the product" |

<details>
<summary><strong>💡 Analogy: Blueprints vs. Brochures</strong></summary>

Think of the difference between an architectural blueprint and a real-estate brochure:

- A **brochure** (documentation) describes a building that already exists. It's marketing. It can be vague, optimistic, or slightly inaccurate — nobody builds from a brochure.
- A **blueprint** (SDD spec) is a precise, executable plan. Contractors build directly from it. If the blueprint says "load-bearing wall here," that wall exists. If the blueprint changes, the building changes.

Documentation is the brochure. SDD specifications are the blueprint.

</details>

> [!WARNING]
> If your "specs" don't contain acceptance criteria, data models, error envelopes, and state transitions, they're documentation — not executable specifications. The distinction matters because documentation *cannot* generate code; it can only describe it after the fact.

---

## The 6 Core Principles

SDD rests on six principles. Each one addresses a specific failure mode in traditional development. Together, they form a reinforcing system where weakness in any single principle undermines the others.

The principles are ordered deliberately. Principles 1–2 establish *what* SDD values (specs over code, precision over vagueness). Principles 3–4 describe *how* specs evolve (iteration and evidence). Principles 5–6 describe *how specs stay alive* (feedback loops and exploration).

---

### Principle 1: Specifications as the Lingua Franca

**The specification is the single authoritative definition of system behavior. Not the code. Not the tests. Not a Jira ticket. Not a Slack message from the tech lead.** When any artifact conflicts with the spec, the spec wins — or the spec is formally updated with documented rationale for the change.

#### Why It Matters

Without a single source of truth, teams fracture. The PM reads the PRD and thinks feature X works one way. The backend engineer reads the code and knows it works another. The QA engineer tests against the test plan, which describes a third behavior. Everyone is "right" according to their source — and the system is wrong.

A shared lingua franca means a PM, a designer, and a backend engineer can all read the same specification and reach the same understanding. Disagreements surface *before* code is written, when they're cheap to resolve.

#### Concrete Example

> The spec states: *"After successful OAuth callback, redirect the user with HTTP 302 (temporary redirect)."*
>
> During code review, someone notices the implementation uses HTTP 301 (permanent redirect). In traditional development, the reviewer might think "301 is fine, maybe even better" and approve. In SDD, the answer is unambiguous: **fix the code** to match the spec. If 301 really is better, update the spec first — with rationale documented — then regenerate.

#### Connection to Other Principles

Lingua Franca is the foundation. Without it, Executable Specifications (Principle 2) have no authority. Without authority, Continuous Refinement (Principle 3) has no anchor point. Every other principle assumes the spec is the single source of truth.

---

### Principle 2: Executable Specifications

**Specifications must be precise enough that working code can be generated directly from them.** This means specs include acceptance criteria with concrete inputs/outputs, data models with types and constraints, error envelopes with status codes and messages, and state transition diagrams with explicit edge cases.

#### Why It Matters

Vague specs produce vague code. "Add a voting feature" is a wish, not a specification. An executable specification transforms that wish into a structured, unambiguous contract that an AI agent (or a disciplined human team) can implement without guessing.

#### Concrete Example

Consider the journey from wish to executable specification:

| Stage | Content |
|---|---|
| **Wish** | "Add voting to proposals" |
| **Better** | "Users can upvote or downvote proposals" |
| **Executable** | Permission matrix: only authenticated users with `voter` role can vote; one vote per user per proposal; votes are `+1` or `-1`; data model: `Vote { user_id, proposal_id, value, created_at }`; API: `POST /proposals/:id/vote` returns `201` on success, `409` on duplicate, `403` on unauthorized; acceptance test: given user A votes +1 on proposal B, `GET /proposals/B` shows `vote_count: 1` |

The executable version leaves no room for interpretation. Every edge case (duplicate vote, unauthorized user) has a defined behavior.

<details>
<summary><strong>🔍 What makes a spec "executable"? A checklist</strong></summary>

An executable specification includes:

- [ ] **Acceptance criteria** with specific inputs and expected outputs
- [ ] **Data models** with field names, types, constraints, and relationships
- [ ] **API contracts** with endpoints, methods, request/response shapes, and status codes
- [ ] **Error envelopes** with error codes, messages, and recovery paths
- [ ] **State transitions** with explicit triggers, guards, and side effects
- [ ] **Permission model** defining who can do what under which conditions
- [ ] **Performance constraints** with measurable thresholds (e.g., "p95 latency ≤ 200ms")

If your spec is missing more than one of these for a given feature, it's likely not executable yet.

</details>

#### Connection to Other Principles

Executable Specifications are what give the Lingua Franca (Principle 1) its teeth. A spec everyone can read is good; a spec everyone can read *and* that generates code is transformative. Continuous Refinement (Principle 3) is the process that takes a vague spec and makes it executable over multiple passes.

---

### Principle 3: Continuous Refinement

**Specifications improve through structured, multi-pass phases — not through ad-hoc edits.** In SDD, the Clarify phase is run multiple times. Each pass adds precision, surfaces ambiguity, and resolves edge cases. "Done" isn't a binary state; it's an iterative progression toward completeness.

#### Why It Matters

First drafts are always incomplete. The danger isn't writing an imperfect spec — it's *shipping* an imperfect spec because the process treats specification as a one-time activity. Continuous Refinement builds iteration into the methodology so that gaps are caught systematically rather than accidentally in production.

#### Concrete Example

> **Round 1 — Clarify (Permissions):**
> "Who can vote? All users or only authenticated users? What about admin override?"
> → Spec updated: only users with `voter` role; admins can reset votes.
>
> **Round 2 — Clarify (Edge Cases):**
> "What happens if a user votes twice? What if the proposal is archived?"
> → Spec updated: duplicate votes return `409 Conflict`; votes on archived proposals return `410 Gone`.
>
> **Round 3 — Clarify (Performance):**
> "What's the expected vote volume? Do we need real-time count updates?"
> → Spec updated: counts cached for 5 seconds; WebSocket push for proposal detail page.

Each round asks different questions. Each round makes the spec more executable.

> [!TIP]
> A good heuristic: if you can't write an acceptance test directly from the spec, it needs another Clarify pass. Each round should bring you closer to test-ready precision.

#### Connection to Other Principles

Continuous Refinement is how raw ideas become Executable Specifications (Principle 2). Research-Driven Context (Principle 4) feeds information into each Clarify round. Bidirectional Feedback (Principle 5) triggers *new* refinement rounds when production data reveals gaps.

---

### Principle 4: Research-Driven Context

**Technology decisions and architectural choices are grounded in structured investigation, not assumptions or AI defaults.** Research agents investigate library compatibility, performance benchmarks, security implications, licensing constraints, and organizational standards — producing evidence that the spec can reference.

#### Why It Matters

Without structured research, technology choices are driven by familiarity ("I've used Postgres before"), recency ("Redis is trending"), or AI suggestion ("the model defaulted to MongoDB"). These aren't *bad* starting points, but they're not *grounded*. Research-Driven Context replaces gut feel with evidence.

#### Concrete Example

> **Question:** "Which database should we use for the voting feature?"
>
> **Without Research:** "Let's use Postgres" (familiar) or the AI picks SQLite (default).
>
> **With Research-Driven Context:**
> - Existing infrastructure uses MySQL 8.0 (organizational constraint)
> - Vote counting requires atomic increment (MySQL `UPDATE ... SET count = count + 1` is sufficient)
> - Expected load: 10K votes/minute peak (MySQL handles this without specialized tooling)
> - Team has zero Postgres operational experience (risk factor)
>
> **Decision:** MySQL, documented in the spec with rationale.

The decision is the same one "gut feel" might have reached — but now it's *justified*, *documented*, and *reviewable*.

#### Connection to Other Principles

Research-Driven Context feeds directly into Continuous Refinement (Principle 3) — each Clarify round can trigger research questions. It also enables Bidirectional Feedback (Principle 5) by establishing baseline metrics that production data can be compared against.

---

### Principle 5: Bidirectional Feedback

**Production data, metrics, incidents, and user feedback flow back into the specification, triggering refinement cycles.** The spec isn't write-once; it's a living document that evolves as reality reveals what the original authors couldn't predict.

#### Why It Matters

Every specification is a hypothesis about what users need and how the system should behave. Production is where that hypothesis meets reality. Without a feedback loop, specs calcify — they describe the system as it was *intended*, not as it *should be* based on actual usage.

#### Concrete Example

> **Observation:** Application monitoring reveals that 90% of voting traffic comes from mobile devices on cellular networks.
>
> **Impact on spec:** The original spec had no mobile-specific performance constraints. Based on production data, the spec is updated:
> - *"Vote submission endpoint must respond within 100ms at p95 on simulated 3G connections."*
> - *"Vote confirmation must use optimistic UI update; server confirmation is asynchronous."*
>
> **Result:** Code is regenerated to include optimistic updates and a lightweight API response format. The improvement was driven by the spec, informed by production data.

> [!CAUTION]
> Bidirectional Feedback doesn't mean every metric triggers a spec change. It means there's a *structured process* for evaluating whether production data warrants spec evolution. Without this structure, you get either spec paralysis (never updating) or spec churn (updating constantly).

#### Connection to Other Principles

Bidirectional Feedback closes the loop that starts with Executable Specifications (Principle 2). It uses the same Continuous Refinement (Principle 3) process, triggered by production data instead of human review. Research-Driven Context (Principle 4) may be invoked to evaluate whether observed behavior warrants a change.

---

### Principle 6: Branching for Exploration

**Just as Git branches code for parallel development, SDD branches specifications for parallel exploration.** The same base spec can spawn multiple implementation branches — each exploring a different architectural choice, technology stack, or design approach. Both branches generate code, both are evaluated against acceptance criteria, and the winner is merged.

#### Why It Matters

Traditional development treats architectural decisions as one-way doors. "Should we use WebSockets or Server-Sent Events?" becomes a multi-week debate because switching later is expensive. With spec branching, you don't need to decide up front — you explore both paths, evaluate the results, and merge the better one.

#### The Exploration Model

SDD follows a `0 → 1, (1', 1'', …), 2, 3, N` creative exploration model:

```
Phase 0: Initial spec
Phase 1: Base implementation
  ├── 1'  : Branch A (WebSocket approach)
  ├── 1'' : Branch B (SSE approach)
  └── 1''': Branch C (Long-polling fallback)
Phase 2: Evaluate branches against acceptance criteria
Phase 3: Merge winning branch
Phase N: Continue iteration
```

This model separates *divergent thinking* (generating alternatives) from *convergent thinking* (evaluating and selecting). Traditional development collapses these into a single step — "pick one and build it" — which discourages exploration because the cost of trying alternatives is too high. With SDD, generating an alternative is as cheap as branching a spec and regenerating code.

#### Concrete Example

> **Spec branch A:** Real-time vote counts via WebSocket
> - Pros: true real-time, bidirectional
> - Cons: connection management complexity, proxy issues
>
> **Spec branch B:** Real-time vote counts via Server-Sent Events
> - Pros: simpler, works through proxies, auto-reconnect
> - Cons: unidirectional only
>
> Both branches generate code. Both are tested against the same acceptance criteria: "Vote count updates within 500ms of a new vote for all connected clients." Branch B passes with simpler infrastructure. Branch B is merged.

#### Team Workflow

Spec branching mirrors Git collaboration:
1. Create a spec branch from the current version
2. Modify the spec for the exploration
3. Generate and test the implementation
4. Submit for review (team evaluates trade-offs)
5. Merge or discard based on acceptance criteria

> [!TIP]
> Start with two-branch explorations. Branching three or more specs simultaneously is powerful but increases evaluation overhead. Two branches give you 80% of the exploration benefit with manageable complexity.

#### Connection to Other Principles

Branching requires *all* other principles to work effectively. The Lingua Franca (Principle 1) ensures branches are comparable. Executable Specifications (Principle 2) mean branches produce testable code. Continuous Refinement (Principle 3) improves each branch. Research-Driven Context (Principle 4) informs which branches are worth exploring. Bidirectional Feedback (Principle 5) validates which branch performs better in practice.

Without Executable Specifications, branch outputs aren't comparable. Without Continuous Refinement, branches stagnate. Branching is the principle that most depends on the others — and it's the one that delivers the most creative leverage when they're all in place.

---

## How Principles Reinforce Each Other

The six principles aren't independent rules — they form a reinforcing system. Weakness in any single principle undermines the effectiveness of the others.

The following diagram shows how each principle enables and strengthens the others:

```mermaid
graph TD
    P1[1 - Lingua Franca] -->|gives authority to| P2[2 - Executable Specs]
    P2 -->|refined through| P3[3 - Continuous Refinement]
    P4[4 - Research-Driven Context] -->|feeds evidence into| P3
    P5[5 - Bidirectional Feedback] -->|triggers new rounds of| P3
    P3 -->|produces more precise| P2
    P2 -->|enables meaningful| P6[6 - Branching]
    P6 -->|explores alternatives via| P4
    P5 -->|validates output of| P6
    P1 -->|ensures consistency across| P6
    P5 -->|grounds future| P4
```

### The Reinforcement Chain

| From | To | Relationship |
|---|---|---|
| Lingua Franca | Executable Specs | Authority makes specs worth formalizing |
| Executable Specs | Continuous Refinement | Structured specs have clear gaps to fill |
| Continuous Refinement | Executable Specs | Each pass adds precision |
| Research-Driven Context | Continuous Refinement | Evidence answers Clarify questions |
| Bidirectional Feedback | Continuous Refinement | Production data triggers new Clarify rounds |
| Executable Specs | Branching | Precise specs produce comparable branches |
| Branching | Research-Driven Context | Branches generate research questions |
| Bidirectional Feedback | Branching | Production data validates branch choices |
| Lingua Franca | Branching | Shared language makes branches reviewable |
| Bidirectional Feedback | Research-Driven Context | Real data grounds future investigations |

The strongest path through the system is the **core chain**: Lingua Franca → Executable Specs → Continuous Refinement. These three principles form the minimum viable SDD practice. Research-Driven Context, Bidirectional Feedback, and Branching amplify the core chain — they make it more rigorous, more adaptive, and more exploratory, respectively.

> [!NOTE]
> If you adopt only one or two principles in isolation, you'll get marginal improvement. The compounding effect comes from the full system. Start with Principles 1 and 2 (Lingua Franca + Executable Specs) and add the others incrementally.

---

## Common Misconceptions About SDD

### "It's just documentation"

No. Documentation *describes* code after the fact. SDD specifications *generate* code before the fact. The relationship is inverted. If your specs can't produce working code, they're documentation — useful, but not SDD.

The acid test: delete all your code and try to regenerate it from your specs. If you can, you're doing SDD. If you can't, you're doing documentation.

### "It's waterfall / Big Design Up Front"

No. Waterfall writes a complete spec once and throws it over the wall. SDD runs multiple Clarify passes, each adding precision. The process is explicitly iterative. You can start generating code after the first pass and refine as you go. The 6-phase lifecycle (covered in Chapter 3) is designed for iteration, not sequential handoffs.

### "It's slow"

The time spent writing precise specifications is less than the time spent debugging imprecise implementations. Studies consistently show that defect cost increases 10–100× as bugs move from requirements to production. SDD front-loads the effort where it's cheapest.

This is the same argument for type systems, automated testing, and code review — all of which "slow down" individual feature delivery but dramatically accelerate *total* delivery by reducing rework. SDD applies the same principle one level higher: at the specification layer.

> [!TIP]
> Track "time from spec to working feature" vs. "time from code to working feature (including bug fixes)." In practice, SDD teams report faster *total* delivery time because the rework cycle is dramatically shorter.

### "It only works with Spec Kit"

SDD is a methodology, not a product. Spec Kit provides tooling that makes SDD more efficient — AI agents for Clarify, Research, and Validate phases — but the principles apply with any toolchain. You can practice SDD with plain Markdown files and manual code generation.

### "AI will get smart enough that we won't need specs"

This is exactly backwards. As AI capabilities grow and systems become more complex, the need for structured specifications *increases*. A human developer building a small feature can hold context in their head. An AI agent orchestrating a distributed system across 50 microservices needs explicit, structured specifications — not because the AI is dumb, but because the *system* is complex. Specs are how humans maintain oversight of AI-generated systems.

Consider the analogy: as aircraft became more automated, the need for checklists and flight plans didn't decrease — it *increased*. Automation amplifies the consequences of errors. Specifications are the flight plans of software development: they ensure that powerful automated systems operate within intended boundaries.

> [!WARNING]
> "Just let the AI figure it out" scales to toy projects. Production systems with compliance requirements, security constraints, and multi-team dependencies require the structure that specifications provide — regardless of how intelligent the AI becomes.

---

## SDD Maturity Levels

Not every team adopts SDD at the same depth. The [Thoughtworks Technology Radar](https://www.thoughtworks.com/radar/techniques/spec-driven-development) and community practitioners have identified three maturity levels that represent a progressive journey:

```mermaid
graph LR
    L1["Level 1\nSpec-First"] --> L2["Level 2\nSpec-Anchored"]
    L2 --> L3["Level 3\nSpec-as-Source"]
```

| Level | Name | Description | Who Does This |
|-------|------|-------------|--------------|
| **1** | **Spec-First** | A well-thought-out specification is written before coding begins. Specs may drift as implementation progresses. | Most teams starting with SDD |
| **2** | **Spec-Anchored** | The specification is actively maintained during development. Implementation decisions are traced back to the spec. Drift is caught and corrected. | Teams with SDD discipline |
| **3** | **Spec-as-Source** | The specification IS the primary artifact. Code is generated from the spec and can be regenerated. Humans primarily edit specs, not code. | The SDD end-state vision |

> [!TIP]
> Most teams start at Level 1 (Spec-First) and gradually mature. You don't need to reach Level 3 to get value — even Level 1 dramatically reduces ambiguity and improves AI output quality.

### Related: Intent-Driven Development (IDD)

SDD is part of a broader movement sometimes called **Intent-Driven Development** — where the developer's intent, expressed in natural language, drives the entire development workflow. The [intent-driven.dev](https://intent-driven.dev/) community catalogs best practices for this paradigm, including:

- **Build-first documentation** — document what actually ships, not what you planned to ship
- **Intent maps** — collaborative artifacts ensuring all stakeholders (including AI) share the same understanding
- **Context engineering** — the discipline of structuring, curating, and communicating project context so AI agents can act with purpose

> [!NOTE]
> While SDD and IDD overlap significantly, SDD emphasizes the formal specification artifact, while IDD emphasizes the intent-capture process. In practice, mature SDD teams practice both — they capture intent (IDD) and formalize it into executable specs (SDD).

> [!TIP]
> The maturity model itself continues to evolve as AI capabilities advance. For the complete history of how SDD reached this point, see [Chapter 9: The Evolution of SDD](09-sdd-evolution.md).

---

## Chapter Summary

### The Power Inversion

Traditional development treats code as the primary artifact and documentation as an afterthought. SDD inverts this: **the specification is the primary artifact**, and code is a generated, validated byproduct. This isn't a minor philosophical shift — it changes how teams debug, refactor, and maintain software.

### The 6 Principles

| # | Principle | Core Idea |
|---|---|---|
| 1 | **Lingua Franca** | The spec is the single source of truth |
| 2 | **Executable Specs** | Specs are precise enough to generate code |
| 3 | **Continuous Refinement** | Multi-pass iteration, not one-shot specification |
| 4 | **Research-Driven Context** | Decisions grounded in evidence, not defaults |
| 5 | **Bidirectional Feedback** | Production data flows back into specs |
| 6 | **Branching** | Parallel exploration of alternatives |

Together, these principles form a reinforcing system. The Power Inversion is the *why*; the 6 principles are the *how*.

### What's Next

With the philosophical foundation in place, Chapter 3 dives into the **6 Phases of SDD** — the concrete workflow that puts these principles into practice. You'll see how a feature moves from initial idea through Clarify, Research, Architect, Implement, Validate, and Iterate — with the spec as the constant thread connecting every phase.

> If the Power Inversion is the *why* and the 6 principles are the *what*, the 6 phases are the *how* — the step-by-step workflow that turns SDD theory into daily practice.

---

[← Previous: Why SDD?](01-why-sdd.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: The 6 Phases →](03-six-phases.md)
