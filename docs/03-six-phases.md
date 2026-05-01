# Chapter 3: The 6 Phases of Spec-Driven Development

> **The complete workflow — from idea to implementation**

SDD isn't a philosophy you admire from a distance. It's a workflow you *execute*. This chapter is the operating manual. The 6 phases form a structured pipeline where each phase produces a specific artifact, answers a specific question, and feeds directly into the next. Skip a phase and you'll feel the gap downstream — as ambiguity, as rework, as bugs that "shouldn't have happened."

This is the longest chapter in the series because the workflow *is* SDD. Everything before this was motivation and theory. Everything after this builds on the phases you learn here.

---

## Table of Contents

- [Overview — The Pipeline](#overview--the-pipeline)
- [Phase 1: Constitution — Define Project Principles](#phase-1-constitution--define-project-principles)
- [Phase 2: Specify — Describe What to Build](#phase-2-specify--describe-what-to-build)
- [Phase 3: Clarify — Surface Hidden Assumptions ⭐](#phase-3-clarify--surface-hidden-assumptions-)
- [Phase 4: Plan — Choose Architecture & Technology](#phase-4-plan--choose-architecture--technology)
- [Phase 5: Tasks — Break Down into Executable Steps](#phase-5-tasks--break-down-into-executable-steps)
- [Phase 6: Implement — Generate Code from Specifications](#phase-6-implement--generate-code-from-specifications)
- [Optional Phase: Analyze — Cross-Artifact Consistency](#optional-phase-analyze--cross-artifact-consistency)
- [Optional Phase: Checklist — Quality Gates](#optional-phase-checklist--quality-gates)
- [Phase Interaction Patterns](#phase-interaction-patterns)
- [Optional Publish Step: From `tasks.md` to GitHub Issues](#optional-publish-step-from-tasksmd-to-github-issues)
- [Chapter Summary](#chapter-summary)

---

## Overview — The Pipeline

SDD is a **six-phase pipeline** with two optional quality gates. Each phase has a clear purpose, a concrete artifact, and explicit success criteria. The output of one phase is the input of the next — creating a traceability chain from high-level principles all the way down to implemented code.

The following diagram shows the complete SDD workflow from idea to implementation:

```mermaid
graph TD
    C[📜 Constitution] --> S[📋 Specify]
    S --> CL[🔍 Clarify]
    CL -->|questions answered| S
    CL --> P[🏗️ Plan]
    P --> T[📝 Tasks]
    T -.->|optional| A[🔎 Analyze]
    A -.->|gaps found| T
    T --> I[⚙️ Implement]
    I -->|validate against| S

    style C fill:#e8f5e9,stroke:#2e7d32
    style CL fill:#fff3e0,stroke:#ef6c00
```

> [!IMPORTANT]
> The arrow from Clarify back to Specify is not a failure — it's a feature. Clarify *always* discovers gaps. Updating the spec is the expected outcome, not a sign that you specified poorly.

### Phase Summary

| # | Phase | Purpose | Artifact Produced | Key Question Answered |
|---|-------|---------|-------------------|----------------------|
| 1 | **Constitution** | Define non-negotiable rules | `constitution.md` | "What principles constrain every decision?" |
| 2 | **Specify** | Describe what to build | `spec.md` | "What does the system do?" |
| 3 | **Clarify** ⭐ | Surface hidden assumptions | Updated `spec.md` | "What hasn't been decided yet?" |
| 4 | **Plan** | Choose architecture & tech | `plan.md` | "How will we build it?" |
| 5 | **Tasks** | Break down into steps | `tasks.md` | "In what order do we build it?" |
| 6 | **Implement** | Generate code from specs | Working code + tests | "Does the code match the spec?" |

Optional quality gates:

| Phase | When to Use | What It Does |
|-------|------------|--------------|
| **Analyze** | After Tasks, before Implement | Cross-checks all artifacts for consistency |
| **Checklist** | Any time | Runs custom quality gates as "unit tests for specs" |

---

## Phase 1: Constitution — Define Project Principles

### Purpose

The constitution is your project's **architectural DNA**. It defines non-negotiable rules that constrain *every* subsequent decision — from spec writing to code generation. Without it, the AI picks its own architecture, its own quality standards, and its own trade-offs. With it, you set the boundaries before a single feature is specified.

Think of the constitution as the *personality* of your project. Two teams building the same feature with different constitutions will produce radically different implementations — and both will be correct relative to their constraints.

> [!NOTE]
> The constitution is the *only* artifact that isn't derived from a previous phase. It comes from your team's values, experience, and the specific risks of your domain.

### What Goes in a Constitution

| Category | Examples |
|----------|---------|
| **Design principles** | Simplicity-first, readability over cleverness, composition over inheritance |
| **Quality standards** | Test coverage > 80%, zero critical linting errors, accessible UI |
| **Technology constraints** | No ORMs, SQLite for MVP, TypeScript strict mode |
| **Testing philosophy** | Integration tests over unit tests, test behavior not implementation |
| **Forbidden patterns** | No microservices for MVP, no premature optimization, no global state |

### Example: Beginner Constitution (QuickRetro)

A beginner constitution starts simple — 4–5 principles that cover the most common failure modes:

```markdown
## Constitution — QuickRetro

1. **Simplicity first** — Choose the simplest solution that satisfies the requirement.
   Reject unnecessary abstractions.
2. **Readability over cleverness** — Code should read like prose. No single-letter
   variables. No nested ternaries. Favor clarity.
3. **Minimal dependencies** — Every external dependency must justify its existence.
   Prefer standard library solutions.
4. **Test coverage > 80%** — Every user story must have at least one integration test.
   Test behavior, not implementation details.
5. **Accessible UI** — WCAG 2.1 AA compliance. Semantic HTML. Keyboard navigation
   for all interactive elements.
```

> [!TIP]
> Start with 4–5 principles. You can always add more as your understanding of the domain deepens. A constitution that tries to cover everything upfront is a constitution nobody reads.

### Example: Advanced Constitution (FinanceGuard)

For a payment processing system, the constitution needs to cover domain-specific risks that a beginner project never encounters:

<details>
<summary><strong>📜 Full FinanceGuard constitution — 11 principles for financial systems</strong></summary>

```markdown
## Constitution — FinanceGuard

1. **Correctness over performance** — A slow correct answer always beats a fast wrong one.
   Optimize only after correctness is proven via tests.
2. **Integer cents** — ALL monetary values stored as integers (cents). No floating-point
   arithmetic for money. Ever. Display formatting happens at the view layer only.
3. **Idempotency required** — Every payment operation must be idempotent. Duplicate
   requests must produce the same result, not duplicate charges.
4. **Fail-safe access** — When the permission system fails, default to DENY.
   Never grant access on error.
5. **Audit everything** — Every state change to financial data must produce an
   immutable audit log entry with actor, timestamp, before/after values.
6. **No soft deletes for transactions** — Financial records are append-only.
   "Deletion" means a reversal entry, not removal.
7. **Explicit error taxonomy** — Every error code maps to a user-facing message
   AND an operator-facing diagnostic. No generic "something went wrong."
8. **Timeout ≠ failure** — Network timeouts must trigger retry with idempotency
   key, not immediate failure response to user.
9. **Schema migrations are forward-only** — No destructive migrations in production.
   Add columns, don't rename. Deprecate, don't delete.
10. **Two-person rule for production changes** — No single developer can deploy
    financial logic changes without peer review.
11. **Compliance by design** — PCI DSS and SOC 2 requirements are architectural
    constraints, not afterthoughts. Card numbers never touch application logs.
```

</details>

### The Relationship: Constitution Constrains Everything

The following diagram shows how constitution principles flow through every subsequent phase:

```mermaid
graph LR
    CON[📜 Constitution] --> SP[📋 Specify]
    CON --> PL[🏗️ Plan]
    CON --> TA[📝 Tasks]
    CON --> IM[⚙️ Implement]

    SP -.->|"bounded by"| CON
    PL -.->|"tech choices<br/>must comply"| CON
    IM -.->|"code must<br/>satisfy"| CON
```

Every artifact must be traceable back to the constitution. When a tech choice in the Plan phase contradicts a constitutional principle, the constitution wins. When generated code violates a constraint, the code is wrong — not the constitution.

### Writing Effective Constitutions

**Do:**
- Be specific: "Test coverage > 80%" not "Write tests"
- Include what NOT to do: "No ORMs", "No microservices for MVP"
- Match density to risk: a payment system needs more principles than a TODO app
- Revisit quarterly: constitutions evolve as the project matures

**Don't:**
- List every best practice ever written — a constitution isn't a style guide
- Include technology choices — those belong in the Plan phase
- Write aspirational principles you won't enforce — every principle must be testable

> [!WARNING]
> **Common pitfall: skipping the constitution.** Without a constitution, the AI chooses its own architecture, its own testing philosophy, and its own trade-offs. You'll spend the entire project fighting against decisions that were made in Phase 6 because no one constrained them in Phase 1.

---

## Phase 2: Specify — Describe What to Build

### Purpose

The specification describes **what** the system does — in technology-independent terms. This is the most misunderstood phase because developers instinctively want to describe *how* to build something. In Specify, you resist that instinct entirely.

### The What/How Separation

This is the single most important principle of the Specify phase:

| ✅ What (Belongs in Spec) | ❌ How (Belongs in Plan) |
|---------------------------|-------------------------|
| "Users can vote on cards" | "Use a `votes` table with foreign keys" |
| "Sessions expire after 24 hours" | "Use Redis TTL for session management" |
| "The system sends notifications" | "Use WebSockets with Socket.io" |
| "Monetary values are precise to cents" | "Store as INTEGER in SQLite" |
| "Search returns results in < 200ms" | "Use Elasticsearch with a denormalized index" |

> [!IMPORTANT]
> The What/How Separation isn't pedantic — it's protective. When you mix technology into the spec, you lock yourself into decisions before understanding requirements. A spec that says "Use PostgreSQL" prevents you from discovering that SQLite is sufficient during the Plan phase.

### Contents of a Good Specification

Every spec should include:

1. **User stories** — Who does what, and why
2. **Acceptance criteria** — Testable conditions that define "done"
3. **`[NEEDS CLARIFICATION]` markers** — Explicit flags for unresolved decisions
4. **Sample data** — 3–5 concrete entities that illustrate the domain
5. **Edge cases** — Boundary conditions you already know about
6. **Deliberate ambiguities** — Questions you're leaving for the Clarify phase

### Example: Spec Excerpt (QuickRetro)

```markdown
## User Stories

1. As a team member, I can create a new retro session with three columns
   (Went Well, To Improve, Action Items)
2. As a team member, I can add cards to any column with a text body
   (max 280 characters)
3. As a team member, I can vote on cards
   [NEEDS CLARIFICATION: Can users vote on their own cards?]
4. As a team member, I can see vote counts update in real time
   [NEEDS CLARIFICATION: Are votes anonymous or attributed?]
5. As a session admin, I can archive completed sessions

## Acceptance Criteria — Voting

- A user can cast at most 3 votes per session (dot voting)
- Votes are displayed as a count next to each card
- Voting is only available during the "voting" phase
  [NEEDS CLARIFICATION: Who controls the phase transition?]

## Sample Data

| Entity | Fields | Example |
|--------|--------|---------|
| Session | name, created_at, status | "Sprint 42 Retro", 2024-01-15, active |
| Card | body, column, author, votes | "Deploy pipeline was fast", went_well, alice, 3 |
| Vote | card_id, voter, created_at | card_7, bob, 2024-01-15T14:30:00Z |
```

### The `[NEEDS CLARIFICATION]` Pattern

This is one of SDD's most powerful conventions. Instead of guessing an answer, you **mark the question explicitly** and move on. This has three benefits:

1. **Prevents silent assumptions** — the ambiguity is visible, not buried in code
2. **Creates a checklist** — the Clarify phase knows exactly what to resolve
3. **Signals maturity** — a spec full of `[NEEDS CLARIFICATION]` markers is *better* than a spec that silently guessed

> [!TIP]
> Aim for 8–12 `[NEEDS CLARIFICATION]` markers in your initial spec. If you have fewer than 5, you're probably guessing silently. If you have more than 20, you may not have thought deeply enough before writing.

### Deliberate Ambiguities

Beyond the obvious gaps you mark with `[NEEDS CLARIFICATION]`, include **deliberate ambiguities** — decisions you intentionally leave open for the Clarify phase to discover. These are questions where you *could* guess but want the structured Clarify process to surface the full implications.

For QuickRetro, deliberate ambiguities might include:

1. Can users vote on their own cards?
2. Are votes anonymous or attributed?
3. Who controls phase transitions (voting start/end)?
4. What happens to votes when a card is edited?
5. Can cards be moved between columns?
6. Is there a character limit for card text?
7. Can deleted sessions be restored?
8. What happens if two users add a card simultaneously?
9. Is there a maximum number of cards per column?
10. Can the session admin remove other users' cards?

> [!WARNING]
> **Common pitfall: adding technology choices too early.** The moment you write "Use React" in your spec, you've constrained the Plan phase before it even begins. The spec should be implementable in *any* technology stack. If it isn't, you've mixed What with How.

---

## Phase 3: Clarify — Surface Hidden Assumptions ⭐

### The Highest-ROI Phase in All of SDD

This is the phase where SDD pays for itself. Every other phase is valuable. This one is **essential**. The math is simple:

| When Ambiguity Is Resolved | Cost to Fix |
|---------------------------|------------|
| During Clarify (before code exists) | ~0 (update the spec) |
| During Implementation (while coding) | Hours of rework |
| During Code Review (after PR) | Days of discussion + rework |
| In Production (after deploy) | Days to weeks + user impact |

**Every ambiguity resolved in Clarify is a production bug that never exists.**

> [!IMPORTANT]
> Clarify is not a "nice to have." It's the phase that separates SDD from documentation-first development. Without Clarify, you're just writing detailed docs and hoping the AI reads them. With Clarify, you're *stress-testing* your spec before a single line of code is generated.

### How It Works

The Clarify phase is structured, not freeform. Here's the process:

1. **AI reads the complete spec** (including constitution and sample data)
2. **AI generates 5 structured questions** per round, organized by coverage area
3. **Humans answer each question** with a concrete decision
4. **Answers are folded back into the spec** — removing `[NEEDS CLARIFICATION]` markers
5. **Repeat** for 2–3 rounds until diminishing returns

The questions aren't random. They're organized to cover different risk areas:

| Coverage Area | What AI Looks For | Example Question |
|--------------|-------------------|------------------|
| **Permissions** | Who can do what? Edge cases in access control | "Can a session admin remove their own admin status?" |
| **Data lifecycle** | What happens to data when states change? | "Are votes preserved when a card is edited?" |
| **Error handling** | What happens when things go wrong? | "What should the user see when the server is unreachable?" |
| **Business rules** | Ambiguous domain logic | "Is the vote limit per card or per session?" |
| **Concurrency** | Multiple users acting simultaneously | "What happens if two users vote at the same instant?" |

### Example Questions by Difficulty Level

**Beginner scenarios** surface fundamental business decisions:

```
Round 1:
Q1: Can users vote on their own cards? (Permissions)
Q2: Are votes anonymous or do other users see who voted? (Data visibility)
Q3: What is the maximum number of cards per column? (Limits)
Q4: Can the session admin delete another user's card? (Permissions)
Q5: What happens to a card's votes when the card is edited? (Data lifecycle)
```

**Intermediate scenarios** dig into technical boundaries and HTTP semantics:

```
Round 1:
Q1: Should the redirect be 301 (permanent) or 302 (temporary)? (HTTP semantics)
Q2: Is the slug reusable after the short link is deleted? (Data lifecycle)
Q3: What happens if the target URL becomes unreachable? (Error handling)
Q4: Should analytics count redirect requests or unique visitors? (Business rules)
Q5: What is the maximum custom slug length? (Validation)
```

**Advanced scenarios** uncover distributed systems edge cases:

```
Round 1:
Q1: What happens when payment capture times out — retry or fail? (Error handling)
Q2: How are concurrent saga instances for the same order handled? (Concurrency)
Q3: If inventory is reserved but payment fails, how long is the reservation? (Lifecycle)
Q4: Should the compensation for a failed step be sync or async? (Architecture)
Q5: What audit trail is required for partial saga completion? (Compliance)
```

### The "Aha Moment"

In workshops, the Clarify phase consistently produces an "aha moment" — the moment participants realize that **AI was making all these decisions silently** in their previous projects. The questions AI asks during Clarify aren't hypothetical. They're real decisions that every implementation must make. Without Clarify, the AI makes them for you — and you don't find out until something breaks.

> [!CAUTION]
> The aha moment can be uncomfortable. Participants often realize that production code they shipped last week contains silent assumptions they never reviewed. That discomfort is the beginning of better practices.

### Multiple Rounds — Why Once Isn't Enough

| Round | What It Catches | Depth |
|-------|----------------|-------|
| **Round 1** | Obvious gaps — permissions, limits, basic error handling | Surface |
| **Round 2** | Interaction effects — what happens when feature A meets feature B | Medium |
| **Round 3** | Edge cases — race conditions, cascade failures, recovery paths | Deep |

Each round feeds on the previous round's answers. When you answer "Votes are anonymous" in Round 1, Round 2 might ask "If votes are anonymous, how does the admin audit suspected vote manipulation?" Round 3 might ask "If the audit log reveals voter identity, are votes truly anonymous?"

<details>
<summary><strong>🎓 Teaching tip: Making Clarify memorable in workshops</strong></summary>

After the first Clarify round, pause and ask 2–3 participants to share the most surprising question AI asked. This reliably sparks discussion because:

1. **Different participants find different questions surprising** — revealing that they had different mental models
2. **The questions feel obvious in hindsight** — which reinforces why structured process beats ad-hoc thinking
3. **Participants start competing to find ambiguities** — turning a passive exercise into active engagement

For maximum impact, ask: "If you had started coding without this phase, which of these questions would AI have answered for you — and would you have noticed?"

</details>

> [!WARNING]
> **Common pitfall: running Clarify only once.** One round catches the obvious gaps. Two rounds catch the interaction effects. Three rounds catch the edge cases that become production incidents. The diminishing returns kick in around Round 3 — but for critical systems, even Round 4 finds surprises.

---

## Phase 4: Plan — Choose Architecture & Technology

### Purpose

NOW technology enters the picture. The Plan phase translates your clarified spec into concrete architecture and technology decisions. Every choice must trace to a requirement — if you can't point to a spec line that justifies a technology, you don't need it.

### The What → How Transition

| Phase | Artifact | Technology? |
|-------|----------|-------------|
| Constitution | `constitution.md` | ❌ No |
| Specify | `spec.md` | ❌ No |
| Clarify | Updated `spec.md` | ❌ No |
| **Plan** | **`plan.md`** | **✅ Yes — finally** |
| Tasks | `tasks.md` | ✅ Yes |
| Implement | Working code | ✅ Yes |

> [!NOTE]
> Three full phases happen before technology is even mentioned. This is deliberate. By the time you choose a tech stack, you understand the requirements deeply enough to choose *well*.

### Contents of a Good Plan

| Section | Purpose | Example |
|---------|---------|---------|
| **Architecture overview** | High-level system shape | "Monolithic Express server with SQLite" |
| **Data model** | Entities, relationships, types | Tables, columns, foreign keys, indexes |
| **API contracts** | Endpoints, methods, request/response shapes | `POST /api/sessions` → `{ id, name, status }` |
| **Tech stack rationale** | Why each technology was chosen | "SQLite because spec says < 1,000 concurrent users" |
| **Security model** | Auth, authz, data protection | "Session-based auth, role-based access control" |
| **Deployment model** | How the system runs | "Single server, Docker container, SQLite file" |

### Research-Driven Decisions

The Plan phase isn't guesswork. Before choosing a technology, investigate:

- **Library compatibility** — Does library X work with library Y at the versions we need?
- **Performance benchmarks** — Does the technology meet the spec's performance requirements?
- **Security posture** — Are there known vulnerabilities? Is the project actively maintained?
- **Ecosystem maturity** — Will we find solutions when we hit problems?

### Example: Tracing Tech Choices to Spec Requirements

```markdown
## Tech Stack Rationale — QuickRetro

| Technology | Spec Requirement | Justification |
|-----------|-----------------|---------------|
| Express.js | "REST API for card CRUD" | Lightweight, well-documented, sufficient for spec scope |
| SQLite | "Relational data, < 1,000 users" | Zero-config, file-based, no server process needed |
| Socket.io | "Real-time vote updates" | Spec requires live updates; SSE insufficient for bidirectional |
| Vitest | "Test coverage > 80%" (Constitution) | Fast, native ESM support, compatible with project setup |
| Vanilla JS | "Accessible UI" (Constitution) | Spec doesn't require component framework; simplest solution |
```

### The Simplicity Gate

Before finalizing the plan, run every technology choice through the **Simplicity Gate**:

> **"Could this be simpler and still satisfy the spec?"**

- Does the spec actually require a SPA framework? Or would server-rendered HTML work?
- Does the spec need a message queue? Or would a simple database polling approach suffice?
- Does the spec require microservices? Or is a monolith with good module boundaries enough?

If a simpler alternative satisfies every spec requirement, choose the simpler option. You can always add complexity later — but removing it is expensive.

> [!TIP]
> Watch for AI over-engineering. AI assistants have been trained on millions of "production-scale" architectures. They'll suggest Kubernetes, Redis, and microservices for a TODO app if you let them. The Plan phase is where you push back — armed with a spec that says exactly what's needed and nothing more.

> [!WARNING]
> **Common pitfall: choosing technology BEFORE understanding requirements.** "We'll use React and PostgreSQL" is not a plan — it's a preference. A plan traces every technology choice to a specific spec requirement. If you can't make that trace, the technology is premature.

---

## Phase 5: Tasks — Break Down into Executable Steps

### Purpose

The Tasks phase converts your plan into an **ordered, executable task list**. Each task is scoped, traceable, and independently verifiable. This isn't a vague backlog — it's a precise build sequence that the AI (or a developer) follows step by step.

### Task Anatomy

Every task must include five elements:

| Element | Purpose | Example |
|---------|---------|---------|
| **Clear scope** | What it does AND doesn't include | "Create database schema. Does NOT seed data." |
| **Traceable origin** | Which spec requirement or user story | "Implements User Story #2: Add cards to columns" |
| **Explicit ordering** | Dependencies between tasks | "Requires Task 1 (database schema) to be complete" |
| **Validation criteria** | How to verify it's done | "All table migrations run. Schema matches `data-model.md`." |
| **Parallel marker** | Whether it can run alongside other tasks | `[P]` = parallelizable with other `[P]` tasks |

> [!IMPORTANT]
> A task without validation criteria is a task you can't verify. A task without a traceable origin is a task you can't justify. If you can't trace a task to a spec requirement, it shouldn't exist.

### Example: Full Task Breakdown (QuickRetro)

```markdown
## Tasks — QuickRetro

### Task 1: Project Setup & Database Schema
- **Scope:** Initialize Node.js project. Create SQLite database with sessions,
  cards, and votes tables. Does NOT include API routes or seed data.
- **Origin:** Data model from plan.md; User Stories #1-#5
- **Depends on:** None (foundation task)
- **Validation:** `npm install` succeeds. Database file created. Schema matches
  data-model.md exactly. Foreign keys enforced.

### Task 2: Session CRUD API [P]
- **Scope:** REST endpoints for creating, reading, archiving sessions.
  Does NOT include card or vote endpoints.
- **Origin:** User Story #1 (create sessions), User Story #5 (archive sessions)
- **Depends on:** Task 1 (database schema)
- **Validation:** POST /api/sessions creates a session. GET /api/sessions lists
  active sessions. PUT /api/sessions/:id/archive sets status to archived.
  Integration tests pass.

### Task 3: Card CRUD API [P]
- **Scope:** REST endpoints for adding, reading, editing, deleting cards within
  a session. Does NOT include voting.
- **Origin:** User Story #2 (add cards to columns)
- **Depends on:** Task 1 (database schema)
- **Validation:** POST /api/sessions/:id/cards creates a card. Cards are
  scoped to a session and column. 280-character limit enforced. Tests pass.

### Task 4: Voting API
- **Scope:** Endpoint for casting and removing votes. Enforces 3-vote limit
  per user per session. Self-voting blocked per Clarify decision.
- **Origin:** User Story #3 (vote on cards), Clarify Round 1 Q1 (no self-voting)
- **Depends on:** Task 1 (schema), Task 3 (cards must exist to vote on)
- **Validation:** POST /api/cards/:id/vote succeeds for valid votes. Returns
  403 for self-votes. Returns 409 when vote limit reached. Tests pass.

### Task 5: Real-Time Updates [P]
- **Scope:** WebSocket integration for broadcasting vote count changes.
  Does NOT include UI — backend events only.
- **Origin:** User Story #4 (real-time vote updates)
- **Depends on:** Task 1 (schema), Task 4 (voting events to broadcast)
- **Validation:** When a vote is cast, all connected clients receive an event
  with updated vote count. Integration test with mock WebSocket client passes.

### Task 6: UI & Integration
- **Scope:** Frontend HTML/CSS/JS that consumes all APIs. Three-column
  layout. Card creation form. Vote buttons. Live update via WebSocket.
- **Origin:** All user stories; Constitution principle #5 (accessible UI)
- **Depends on:** Tasks 2, 3, 4, 5
- **Validation:** All user stories manually walkable. WCAG 2.1 AA audit
  passes. Keyboard navigation works for all interactive elements.
```

### Dependency Ordering

Tasks follow a strict ordering pattern:

```mermaid
graph TD
    T1[Task 1: Schema<br/>Foundation] --> T2[Task 2: Session API]
    T1 --> T3[Task 3: Card API]
    T1 --> T5[Task 5: Real-Time]
    T3 --> T4[Task 4: Voting API]
    T4 --> T5
    T2 --> T6[Task 6: UI]
    T3 --> T6
    T4 --> T6
    T5 --> T6

    style T1 fill:#e8f5e9,stroke:#2e7d32
    style T6 fill:#e3f2fd,stroke:#1565c0
```

**Foundation tasks** (schema, project setup) come first. **Feature tasks** build on the foundation. **Integration tasks** (UI, end-to-end tests) come last. Tasks marked `[P]` can run in parallel — they share the same dependency but not each other.

> [!TIP]
> Look for `[P]` opportunities aggressively. If Task 2 and Task 3 both depend only on Task 1, they're parallelizable. In AI-assisted development, parallel tasks can be generated simultaneously — cutting wall-clock time significantly.

> [!WARNING]
> **Common pitfall: "phantom tasks."** A phantom task is a task that doesn't trace to any spec requirement. It appears because the AI (or developer) assumed a feature was needed. If a task can't point to a user story or acceptance criterion, delete it. Every task must earn its place.

---

## Phase 6: Implement — Generate Code from Specifications

### Purpose

This is the phase most people want to jump to. In SDD, it's the *last* major phase — by design. By the time you reach Implement, the hard decisions are already made. The spec is clarified, the architecture is chosen, the tasks are ordered. Code generation becomes a *mechanical* process, not a *creative* one.

### The Rules of Implementation

| Rule | Why It Matters |
|------|----------------|
| **Follow task ordering** | AI must implement tasks in sequence, not its preferred order |
| **No features beyond the spec** | Adding unrequested features is a spec violation |
| **Data model matches `data-model.md`** | Schema drift means the implementation doesn't match the plan |
| **Permission rules from Clarify are enforced** | Every Clarify decision must appear in code |
| **Constitution principles are satisfied** | Test coverage, accessibility, coding standards — all enforced |

> [!CAUTION]
> "The AI added a nice feature" is not a compliment — it's a spec violation. Features that aren't in the spec haven't been through Clarify. They carry silent assumptions. If you want the feature, add it to the spec first, run it through Clarify, update the plan, and *then* implement it.

### Cross-Checking: Validate Against the Spec

After implementation, run a systematic cross-check. Every row in this table must have a ✅:

| Check | Question | Pass Criteria |
|-------|----------|---------------|
| **Acceptance criteria coverage** | Does every acceptance criterion have a test? | 1:1 mapping between criteria and test cases |
| **API contract compliance** | Does every endpoint match the plan's contract? | Routes, methods, request/response shapes match |
| **Data model fidelity** | Does the schema match `data-model.md`? | Table names, column types, foreign keys identical |
| **Clarify decision enforcement** | Are Clarify answers coded into the system? | Self-voting blocked, vote limit enforced, etc. |
| **Constitution compliance** | Does the code satisfy every constitutional principle? | Test coverage ≥ 80%, accessible UI, etc. |
| **No spec violations** | Are there features the AI added that aren't in the spec? | If yes, remove or add to spec + re-Clarify |

<details>
<summary><strong>✅ Cross-check walkthrough: QuickRetro voting</strong></summary>

**Spec says:** "A user can cast at most 3 votes per session"

**Cross-check:**
1. ✅ Acceptance criterion exists: "Returns 409 when vote limit reached"
2. ✅ Test exists: `test('rejects 4th vote with 409')`
3. ✅ API contract: `POST /api/cards/:id/vote` → `409 Conflict` when limit exceeded
4. ✅ Clarify decision: Self-voting blocked (Round 1, Q1) → `403 Forbidden` for self-votes
5. ✅ Constitution: Integration test covers the behavior (Principle #4)
6. ✅ No extras: AI didn't add "undo vote" — that's not in the spec

**Result:** Voting implementation passes cross-check. ✅

</details>

### The Implementation Loop

In practice, implementation isn't one pass. It's a tight loop:

1. **Implement task N** according to the task spec
2. **Run validation** — do tests pass? Does the output match the task's validation criteria?
3. **Cross-check** — does the implementation match the spec?
4. **Fix discrepancies** — if code doesn't match spec, fix the code (not the spec!)
5. **Move to task N+1**

> [!NOTE]
> If you find a genuine spec gap during implementation — something no one considered — don't silently add a feature. Stop, update the spec, run a quick Clarify round on the new requirement, update the plan and tasks, *then* implement. This is the Continuous Refinement principle from Chapter 2.

> [!WARNING]
> **Common pitfall: accepting AI-added "nice to have" features.** The AI might add toast notifications, loading spinners, or error retry logic that isn't in the spec. These features *seem* helpful but they haven't been through Clarify. Remove them, or add them to the spec and re-Clarify.

---

## Optional Phase: Analyze — Cross-Artifact Consistency

### When to Use

Insert the Analyze phase **after Tasks and before Implement** when working on:

- Security-critical systems (permissions, encryption, authentication)
- Financial systems (transactions, calculations, compliance)
- Multi-team projects (where different people wrote different artifacts)
- Complex domains (30+ user stories, 10+ tasks)

### What It Checks

Analyze performs a **bidirectional trace** between all artifacts:

| Direction | Question | Catches |
|-----------|----------|---------|
| Spec → Tasks | Does every spec requirement have a task? | Forgotten requirements |
| Tasks → Spec | Does every task trace to a spec requirement? | Phantom tasks |
| Plan → Constitution | Does every tech choice comply with constitution? | Principle violations |
| Tasks → Plan | Does every task use technologies from the plan? | Undocumented dependencies |
| Clarify → Tasks | Is every Clarify decision represented in a task? | Lost decisions |

<details>
<summary><strong>🔎 Example: Analyze catches a missing dedup task</strong></summary>

**Situation:** FinanceGuard's constitution requires idempotency for all payment operations (Principle #3). The spec includes "Payment retry after timeout." The Clarify phase confirmed "Retry uses idempotency key." The Plan includes "Idempotency key stored in payments table."

**But:** The Tasks list has no task that implements dedup checking.

**Analyze output:**
```
❌ SPEC → TASKS gap detected:
   Spec requirement: "Payment retry after timeout" (User Story #7)
   Clarify decision: "Retry uses idempotency key" (Round 1, Q4)
   Plan includes: "idempotency_key column in payments table"
   
   Missing task: No task implements idempotency key validation.
   
   Recommendation: Add task between "Payment API" and "Integration Tests"
   that implements dedup checking on the idempotency_key column.
```

Without Analyze, this gap would surface during implementation — or worse, in production when duplicate charges appear.

</details>

> [!TIP]
> Analyze is especially valuable in workshops. It teaches participants that **traceability isn't just documentation** — it's a verification mechanism. When someone asks "Why do we need all this paperwork?", Analyze provides the answer: because it catches bugs before they exist.

---

## Optional Phase: Checklist — Quality Gates

### Custom Quality Checklists

Think of checklists as **unit tests for your specifications**. They're custom quality gates that verify your artifacts meet standards before you move forward.

### Example Checklist Items

| Category | Check | Pass Criteria |
|----------|-------|---------------|
| **Completeness** | No `[NEEDS CLARIFICATION]` markers remain | All markers resolved or deliberately deferred |
| **Testability** | All acceptance criteria are testable | Each criterion can be verified with a specific test |
| **Permissions** | Permission matrix is complete | Every role × every action has an explicit allow/deny |
| **Data integrity** | All data lifecycle questions answered | Create, read, update, delete, archive paths defined |
| **Security** | Authentication and authorization model documented | Auth flow, token management, role definitions clear |
| **Error handling** | Every error state has a defined behavior | User-facing message + system behavior for each error |
| **Consistency** | Terminology is consistent across all artifacts | Same terms used in spec, plan, tasks, and constitution |

### When to Use Checklists

- **Before moving between phases** — verify the current phase's output meets quality
- **Before Implement** — final quality gate to catch gaps that slipped through
- **After Implement** — verify the implementation matches all artifacts
- **In code reviews** — use as a structured review guide

> [!NOTE]
> Checklists are not mandatory — but for regulated industries (healthcare, finance, government), they're effectively required. The checklist becomes audit evidence that specifications were reviewed before implementation.

---

## Phase Interaction Patterns

### Linear Flow vs Iterative Flow

The 6 phases are presented as a pipeline, but real projects are iterative. Phases can — and should — be revisited when new information surfaces.

The following diagram shows the complete phase interaction model with all feedback loops:

```mermaid
graph TD
    C[📜 Constitution] --> S[📋 Specify]
    S --> CL[🔍 Clarify]
    CL -->|"update spec"| S
    CL --> P[🏗️ Plan]
    P -->|"req unclear"| S
    P --> T[📝 Tasks]
    T -.-> AN[🔎 Analyze]
    AN -.->|"gaps found"| T
    AN -.->|"spec gap"| S
    T --> I[⚙️ Implement]
    I -->|"spec gap found"| S
    I -->|"validate"| CK[☑️ Checklist]

    style CL fill:#fff3e0,stroke:#ef6c00
    style AN fill:#f3e5f5,stroke:#7b1fa2
```

### When to Re-Enter Earlier Phases

| Trigger | Re-Enter Phase | Example |
|---------|---------------|---------|
| Clarify reveals a missing user story | **Specify** | "We never defined what happens when a session has zero cards" |
| Plan discovers a technology constraint | **Specify** | "SQLite doesn't support concurrent writes — spec needs a concurrency model" |
| Tasks reveal an unjustifiable feature | **Specify** | "No user story requires email notifications — remove from tasks" |
| Analyze finds a missing Clarify decision | **Clarify** | "Permission for admin self-demotion was never decided" |
| Implementation hits an undocumented edge case | **Specify + Clarify** | "What happens when the last admin leaves a session?" |

> [!TIP]
> Re-entering an earlier phase is not failure — it's the system working as designed. SDD's Continuous Refinement principle (Chapter 2) explicitly expects iteration. The cost of going back to Specify is always less than the cost of shipping code with unresolved ambiguity.

### The Traceability Chain

When the system works correctly, every artifact traces forward and backward through the chain:

| If you change... | You must also update... |
|-----------------|----------------------|
| Constitution | Anything that violates the new principle |
| Spec | Plan (if architecture affected), Tasks, Implementation |
| Plan | Tasks (if task scope changed), Implementation |
| Tasks | Implementation |

This is the **bidirectional traceability** that makes SDD maintainable. When a requirement changes, you know exactly what downstream artifacts need updating — because every artifact points to its origin.

---

## Optional Publish Step: From `tasks.md` to GitHub Issues

Spec Kit v0.7+ ships a tenth slash command — `/speckit.taskstoissues` — that takes the executable task list produced in Phase 5 and **publishes each task as a GitHub issue** in the current repository. It is best understood as an *optional publish step* that sits **between Tasks and Implement** when a team wants the issue tracker to mirror the spec.

| Aspect | Behavior |
|---|---|
| **Position in the lifecycle** | Optional, after `/speckit.tasks`, before `/speckit.implement` |
| **Input** | The `tasks.md` artifact produced in Phase 5 |
| **Output** | One GitHub issue per task, with title, body, labels, and a back-link to `tasks.md` |
| **Safety guard** | The bundled prompt opens with a `> [!CAUTION] ONLY PROCEED IF THE REMOTE IS A GITHUB URL` self-check — it refuses to run against non-GitHub remotes |
| **Tool surface** | Restricted to `github/github-mcp-server/issue_write` — no other write tools are invoked |

This step does **not** replace any of the canonical six phases — it is a one-way export that turns the spec-derived task list into project-management work items. Use it when:

- Multiple developers will pick up tasks asynchronously and the team relies on the issue tracker for assignment and status tracking.
- The repository already has CI workflows that trigger on issue events.
- You want the SDD artifact chain to be visible in standard GitHub UIs (project boards, milestones) without leaving the SDD workflow.

Skip it when working solo, when the project is hosted outside GitHub, or when you prefer to drive `/speckit.implement` directly off `tasks.md` without intermediate ceremony.

---

## Chapter Summary

### The 6 Phases

The SDD workflow is a six-phase pipeline where each phase produces a traceable artifact:

1. **Constitution** — Non-negotiable project principles that constrain all decisions
2. **Specify** — Technology-independent description of what the system does
3. **Clarify** ⭐ — Structured questioning that surfaces hidden assumptions (highest ROI)
4. **Plan** — Architecture and technology choices, each traced to a spec requirement
5. **Tasks** — Ordered, executable task list with scope, origin, and validation criteria
6. **Implement** — Code generation following the task sequence, validated against the spec

### Key Takeaways

- **Clarify is the highest-ROI phase.** Every ambiguity resolved during Clarify is a production bug that never exists. Run it multiple rounds — not just once.

- **Every artifact traces to the previous one.** Constitution constrains Specify. Specify feeds Clarify. Clarify decisions inform the Plan. The Plan structures Tasks. Tasks guide Implementation. Break the chain and you lose traceability.

- **Technology enters at Phase 4, not Phase 1.** Three full phases of requirements work happen before a single technology choice is made. This is deliberate — and it's why SDD plans are better than "just pick React and start coding."

- **The phases are iterative, not just linear.** Real projects loop back through earlier phases as new information surfaces. This isn't failure — it's the Continuous Refinement principle in action.

- **Optional phases add rigor.** Analyze and Checklist are optional but essential for critical systems. Use them when the cost of a missed requirement exceeds the cost of an extra review pass.

> **Next up:** [Chapter 4: The Constitution](04-constitution.md) takes a deep dive into Phase 1 — how to write constitutions that scale from weekend projects to enterprise systems, and how constitutional principles cascade through every subsequent phase.

---

[← Previous: Power Inversion](02-power-inversion.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: The Constitution →](04-constitution.md)
