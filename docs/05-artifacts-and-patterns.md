# Chapter 5: SDD Artifacts & Template Patterns

> **The chain of traceability and the 7 patterns that constrain AI**

Every methodology is only as good as its artifacts. Agile has user stories and sprint boards. TDD has failing tests and green suites. SDD has a **chain of specification documents** — each one feeding the next — and **7 template patterns** that turn an LLM from a creative improviser into a disciplined specification engineer. This chapter maps the full artifact chain, dissects each pattern, and shows how they combine to produce specifications that are complete, unambiguous, testable, and maintainable.

---

[← Previous: The Constitution](04-constitution.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Development Modes →](06-development-modes.md)

---

## Table of Contents

1. [The SDD Artifact Chain](#the-sdd-artifact-chain)
2. [The 7 Template Patterns](#the-7-template-patterns)
   - [Pattern 1: What/How Separation](#pattern-1-whathow-separation)
   - [Pattern 2: `[NEEDS CLARIFICATION]` Markers](#pattern-2-needs-clarification-markers)
   - [Pattern 3: Checklists](#pattern-3-checklists)
   - [Pattern 4: Phase-Gate Rejection](#pattern-4-phase-gate-rejection)
   - [Pattern 5: Hierarchical Detail Management](#pattern-5-hierarchical-detail-management)
   - [Pattern 6: Test-First Ordering](#pattern-6-test-first-ordering)
   - [Pattern 7: No Speculative Features](#pattern-7-no-speculative-features)
3. [The Compound Effect](#the-compound-effect)
4. [Artifact Maintenance](#artifact-maintenance)
5. [Chapter Summary](#chapter-summary)

---

## The SDD Artifact Chain

The SDD lifecycle produces six core artifacts. Each artifact is the **sole input** for the next phase — the AI never skips ahead, and it never invents content that wasn't defined upstream. This is the chain that makes SDD traceable end-to-end.

The following diagram shows how each artifact feeds into the next, forming a strict linear pipeline from project principles to working code:

```mermaid
graph LR
    A[constitution.md] -->|Principles & constraints| B[spec.md]
    B -->|Requirements & rules| C[plan.md]
    C -->|Architecture decisions| D[data-model.md]
    D -->|Schema & types| E[tasks.md]
    E -->|Ordered work items| F[Code]
    F -.->|Validates against| B
    style A fill:#4a90d9,color:#fff
    style B fill:#7b68ee,color:#fff
    style C fill:#e67e22,color:#fff
    style D fill:#27ae60,color:#fff
    style E fill:#e74c3c,color:#fff
    style F fill:#95a5a6,color:#fff
```

> [!IMPORTANT]
> Every artifact in the chain is **append-only in practice**. You don't go back and silently edit `spec.md` after `plan.md` is written. If requirements change, you explicitly re-run the Clarify → Plan → Tasks cycle so every downstream artifact stays consistent.

### Artifact Reference

| Artifact | SDD Phase | Purpose | Key Contents | Feeds Into |
|---|---|---|---|---|
| `constitution.md` | Constitution | Define project principles and hard constraints | Project type, tech guardrails, complexity budget, articles of governance | `spec.md` |
| `spec.md` | Specify | Capture *what* the system does | User stories, acceptance criteria, edge cases, permission rules | `plan.md` |
| `plan.md` | Plan | Define *how* the system is built | Architecture, component breakdown, technology choices, API contracts | `data-model.md` |
| `data-model.md` | Plan (sub-artifact) | Define the data layer | Entity schemas, relationships, constraints, indexes, migration strategy | `tasks.md` |
| `tasks.md` | Tasks | Ordered implementation steps | Task groups with acceptance criteria, test requirements, dependency order | Code |
| Source code | Implement | The generated output | Application code, tests, configuration | Validates against `spec.md` |

#### Runtime artifact category — workflow-run state (v0.7+)

Spec Kit v0.7 introduced a new artifact category that lives **alongside** the document chain rather than inside it: **workflow-run state files** under `.specify/workflows/runs/<run_id>/state.json`. These are not authored by the developer or the AI agent — they are emitted by the bundled `speckit` workflow (Full SDD Cycle) as it advances through specify → review-gate → plan → review-gate → tasks → implement, recording which step has completed, which review gates are pending, and what arguments were supplied at each step.

| Aspect | Behavior |
|---|---|
| **Authored by** | The Spec Kit workflow runtime — never edited by hand |
| **Lifetime** | One directory per `specify workflow run` invocation |
| **Versioning** | Add `.specify/workflows/runs/` to `.gitignore` for solo work; commit selectively for team auditability |
| **Use case** | Resume an interrupted workflow, audit which review gates were passed, replay a workflow with the same arguments |

This category does not change the SDD artifact chain — it instruments it. Treat it as the "execution log" of the chain rather than a new link in it.

### The "New Developer Test"

A well-constructed artifact chain passes what we call the **new developer test**: a developer who has never seen the project can read the artifacts top-to-bottom — `constitution.md` → `spec.md` → `plan.md` → `data-model.md` → `tasks.md` — and understand *every design decision* without asking a single question. No tribal knowledge. No "ask Sarah, she knows why we did it that way."

In [Scenario A (QuickRetro)](../scenarios/A-quick-retro.md), a new developer reading the chain would learn:

1. **Constitution**: This is a client-only app with no backend — complexity budget says "minimal."
2. **Spec**: Users can add cards, vote on others' cards (not their own), and group cards by column.
3. **Plan**: React with local state, no external database, localStorage for persistence.
4. **Data model**: Cards have `id`, `text`, `author`, `votes`, `column`; votes track `voterId` to enforce one-vote-per-person.
5. **Tasks**: Build data layer first, then CRUD components, then voting logic with guard, then persistence.

Every decision is traceable. Every "why" is answered.

> [!TIP]
> Apply the new developer test to your own specs. Hand the artifact chain to a teammate unfamiliar with the project. If they ask "why?" about anything — that's a gap in your spec.

---

## The 7 Template Patterns

Templates in SDD aren't just formatting — they're **constraint mechanisms**. Each pattern prevents a specific category of AI mistake. Together, they transform the LLM from a creative writer into a disciplined specification engineer.

### Pattern 1: What/How Separation

**The rule**: Technology choices are *absent* from specifications until the Plan phase. The spec describes *what* the system does; the plan describes *how* it's built.

**Why it matters**: When technology leaks into specs, the AI anchors on implementation details instead of requirements. You get a spec that says "store sessions in Redis" instead of "persist sessions across page reloads." The first is an implementation choice. The second is a requirement that could be satisfied by Redis, localStorage, cookies, or a database.

**Example — Scenario J (Pomodoro Timer)**:

```markdown
<!-- ❌ BAD: Technology in the spec -->
## Timer State
- Use `setInterval()` to decrement the timer every 1000ms
- Store timer state in React `useState` hook
- Play an HTML5 Audio notification when timer reaches 0

<!-- ✅ GOOD: What/How separation -->
## Timer State
- The timer MUST count down from the configured duration to 0
- The timer MUST update the displayed time at least once per second
- The system MUST notify the user audibly when a session completes
```

The good version can be implemented in React, Vue, Svelte, or even a CLI. The spec doesn't care.

> [!NOTE]
> What/How separation doesn't mean you *never* name a technology. If the constitution says "React + TypeScript," the Plan phase uses that constraint. But the *spec* stays technology-neutral so requirements are clear regardless of stack.

### Pattern 2: `[NEEDS CLARIFICATION]` Markers

**The rule**: When the AI encounters ambiguity, it **must flag it explicitly** rather than silently choosing a default. The marker `[NEEDS CLARIFICATION]` (or equivalent) is placed inline so the human sees exactly where decisions are needed.

**Why it matters**: The most dangerous AI behavior isn't generating wrong code — it's making silent decisions. Without this pattern, the AI resolves ambiguity by guessing, and you don't discover the guess until production.

**Example — Scenario A (QuickRetro)**:

```markdown
## Voting Rules

- Each participant can vote on cards they did not author
- Maximum votes per participant per board: [NEEDS CLARIFICATION — is there a limit?
  Options: (a) unlimited, (b) 3 per column, (c) 5 per board]
- Vote visibility: [NEEDS CLARIFICATION — are votes visible to all
  participants immediately, or only after voting closes?]
```

Each marker includes the *question* and, where possible, the *options*. This turns the clarification step into a multiple-choice exercise rather than an open-ended brainstorm.

### Pattern 3: Checklists

**The rule**: Every major spec section ends with a completeness checklist — a set of yes/no questions that verify the section covers all required aspects. Think of them as "unit tests for specifications."

**Why it matters**: Humans skip edge cases. AI skips edge cases. Checklists force both to confront every dimension systematically. A spec without checklists is like code without tests — it *might* be correct, but you have no evidence.

**Example — Spec Completeness Checklist**:

```markdown
## Spec Completeness Checklist

- [ ] Every user story has at least one acceptance criterion
- [ ] Every acceptance criterion is testable (has concrete expected output)
- [ ] Edge cases are listed for each feature (empty state, max values, invalid input)
- [ ] Permission rules specify who CAN and who CANNOT perform each action
- [ ] Error states define user-visible messages (not just HTTP codes)
- [ ] Data validation rules include boundary values (min, max, format)
- [ ] Concurrency behavior is defined (what happens with simultaneous edits?)
```

In [Scenario D (Stripe Subscriptions)](../scenarios/D-stripe-subscriptions.md), the checklist catches a critical omission: "What happens when a subscription upgrade webhook arrives *before* the payment confirmation webhook?" Without the checklist prompt, neither human nor AI would think to specify webhook ordering.

### Pattern 4: Phase-Gate Rejection

**The rule**: Each phase has explicit criteria for rejecting work that introduces unnecessary complexity. Articles VII and VIII of the [constitution](04-constitution.md) define the "Phase -1 Gate" — the question "Do we need this at all?"

**Why it matters**: AI loves to over-engineer. Given a URL shortener, it will suggest Redis caching, CDN integration, analytics dashboards, and A/B testing — unless you explicitly gate against it. Phase-gate rejection gives you a principled way to say "no."

**Example — Scenario M (ShortLink)**:

```markdown
## Article VII — Scope Governance

Reject any feature or technology that:
1. Is not required by an explicit user story in spec.md
2. Adds more than one new external dependency
3. Introduces a concept not present in the existing data model

### Applied at Plan Phase:
- ❌ Redis caching layer → No user story requires sub-millisecond redirects
- ❌ Analytics dashboard UI → User story asks for "click count," not a dashboard
- ✅ Click counter column in links table → Directly satisfies "track click count" story
```

> [!WARNING]
> Phase-gate rejection is the pattern most often skipped by teams new to SDD. Without it, specs grow unbounded and the AI happily generates plans for features nobody asked for. Always ask: "Which user story requires this?"

### Pattern 5: Hierarchical Detail Management

**The rule**: Artifacts use a two-layer structure — a **concise overview** in the main file, with deep implementation details pushed to an `implementation-details/` subdirectory. The main spec is readable in 5 minutes; the details are there when you need them.

**Why it matters**: A 2,000-line spec file defeats its own purpose — nobody reads it. Hierarchical detail management keeps the main artifact scannable while preserving the depth needed for implementation.

**Example directory structure**:

```
spec.md                          ← 200 lines, readable overview
plan.md                          ← 150 lines, architecture summary
implementation-details/
  ├── api-contracts.md           ← Full request/response schemas
  ├── error-handling.md          ← Complete error catalog
  ├── state-machine.md           ← Pomodoro timer state transitions
  └── data-validation-rules.md   ← CSV import field-by-field rules
```

In [Scenario O (MoneyTrail)](../scenarios/O-csv-importer.md), the main spec says "each CSV row receives a verdict: success, warning, error, or skipped." The `implementation-details/data-validation-rules.md` file contains the 40+ specific validation rules — field formats, range checks, duplicate detection, and currency normalization.

### Pattern 6: Test-First Ordering

**The rule**: In `tasks.md`, tests are written *before* implementation — and in a specific order: **contract tests → integration tests → e2e tests → unit tests**. This is the reverse of the traditional testing pyramid because specifications flow from contracts downward.

**Why it matters**: SDD specs *are* test definitions. By writing tests first, you verify that the spec is implementable before writing a single line of application code. The ordering ensures the highest-value tests (contract compliance) exist before you get lost in implementation details.

**Example — Scenario M (ShortLink) task ordering**:

| Order | Task Group | What It Tests | Why This Order |
|---|---|---|---|
| 1 | Contract tests | API endpoints return correct status codes, headers, response shapes | Establishes the external interface first |
| 2 | Integration tests | Database operations, redirect logic, click counting | Verifies the spec's data flow works end-to-end |
| 3 | E2E tests | Full user workflow: create link → visit link → check count | Confirms the user stories actually work |
| 4 | Unit tests | URL validation, slug generation, collision handling | Covers edge cases in individual functions |
| 5 | Implementation | Application code that passes all tests | The code is *generated to satisfy the tests* |

<details>
<summary><strong>Concrete example: Test-first task for ShortLink redirect</strong></summary>

```markdown
## Task 2.1: Redirect Contract Test

**Acceptance criteria from spec**: "GET /:slug MUST return 301 with Location header
pointing to the original URL."

**Test (write first)**:
- Request: `GET /abc123`
- Expected: Status 301, `Location: https://example.com`, no response body
- Edge case: `GET /nonexistent` → Status 404, JSON error body

**Implementation (write after test passes red)**:
- Route handler that looks up slug, returns 301 or 404
- Slug lookup function with database query

**Spec traceability**: User Story US-2, Acceptance Criterion AC-2.1
```

This task is self-contained: a developer can implement it without reading the entire spec. The test comes first, the implementation follows, and both trace back to a specific acceptance criterion.

</details>

### Pattern 7: No Speculative Features

**The rule**: Every feature in `spec.md` traces to a user story. Every user story traces to a project goal in `constitution.md`. If you can't draw the line, the feature doesn't belong.

**Why it matters**: AI is a "yes, and…" machine. Ask it to spec a voting system and it will add weighted voting, delegation, quadratic voting, and anonymous mode — all useful, none requested. This pattern enforces a strict traceability chain that prevents scope creep at the specification level.

**Example — Scenario A (QuickRetro)**:

```markdown
## Feature Traceability Matrix

| Feature | User Story | Project Goal | Verdict |
|---|---|---|---|
| Add card to column | US-1: "As a participant, I want to add feedback cards" | Goal: Run a team retrospective | ✅ Included |
| Vote on others' cards | US-2: "As a participant, I want to vote on important items" | Goal: Prioritize feedback | ✅ Included |
| Anonymous voting mode | — (no user story) | — | ❌ Rejected |
| Card tagging/labels | — (no user story) | — | ❌ Rejected |
| Export to PDF | — (no user story) | — | ❌ Rejected |
```

> [!TIP]
> When working through [Scenario D (Stripe Subscriptions)](../scenarios/D-stripe-subscriptions.md), the traceability matrix becomes critical. It's tempting to spec "free trial" and "annual billing" — but if the user stories only cover monthly subscriptions with dunning, those features get rejected. Add them in a future iteration, not in the current spec.

---

## The Compound Effect

No single pattern is revolutionary on its own. The power emerges when all 7 patterns operate together — each one reinforcing the others to produce specifications with five essential qualities.

### Pattern × Quality Matrix

| Pattern | Complete | Unambiguous | Testable | Maintainable | Implementable |
|---|---|---|---|---|---|
| 1. What/How Separation | | ✓ | | ✓ | ✓ |
| 2. `[NEEDS CLARIFICATION]` Markers | ✓ | ✓ | | | |
| 3. Checklists | ✓ | | ✓ | | |
| 4. Phase-Gate Rejection | | | | ✓ | ✓ |
| 5. Hierarchical Detail | | | | ✓ | ✓ |
| 6. Test-First Ordering | | | ✓ | | ✓ |
| 7. No Speculative Features | ✓ | | ✓ | ✓ | |

Reading the columns reveals each quality's defense-in-depth:

- **Complete**: Patterns 2, 3, and 7 — clarification markers find gaps, checklists verify coverage, traceability ensures nothing is invented.
- **Unambiguous**: Patterns 1 and 2 — separating what from how eliminates technology bias, markers flag remaining ambiguity.
- **Testable**: Patterns 3, 6, and 7 — checklists require testable criteria, test-first ordering proves it, traceability ensures every test maps to a requirement.
- **Maintainable**: Patterns 1, 4, 5, and 7 — technology-neutral specs survive stack changes, phase gates prevent bloat, hierarchy keeps files scannable, traceability enables safe pruning.
- **Implementable**: Patterns 1, 4, 5, and 6 — clean requirements let AI choose optimal implementation, rejected complexity keeps scope manageable, hierarchy provides depth when needed, test-first ordering gives clear entry points.

> Templates transform the LLM from a creative writer into a disciplined specification engineer. It still generates the content — but within guardrails that make the output *predictably useful* rather than *occasionally brilliant*.

<details>
<summary><strong>Combined patterns in action: Scenario P (OrderFlow Saga)</strong></summary>

[Scenario P (OrderFlow Saga)](../scenarios/P-order-fulfillment-saga.md) is an ⭐⭐⭐⭐ scenario that pushes all 7 patterns to their limit. Here's how they combine for one feature — the payment timeout compensating transaction:

**Pattern 1 (What/How)**: The spec says "if payment confirmation is not received within the configured timeout, the system MUST initiate a compensating transaction that reverses the inventory reservation." No mention of Stripe, RabbitMQ, or cron jobs.

**Pattern 2 (Clarification)**: `[NEEDS CLARIFICATION — does "configured timeout" mean per-merchant or global? What is the default?]`

**Pattern 3 (Checklist)**:
- [ ] Timeout value is configurable
- [ ] Compensating transaction is idempotent (safe to retry)
- [ ] Partial failures are handled (what if inventory reversal fails?)
- [ ] Audit log records the timeout event and compensation

**Pattern 4 (Phase Gate)**: Rejected: "add a retry queue with exponential backoff" — no user story requires retry sophistication. Simple timeout + single retry is sufficient per complexity budget.

**Pattern 5 (Hierarchy)**: Main spec says "compensating transaction reverses reservation." `implementation-details/saga-state-machine.md` contains the full state diagram with 8 states and 12 transitions.

**Pattern 6 (Test-First)**: Contract test written first: "POST /orders/:id/compensate returns 200 with `{status: 'compensated'}` and releases reserved inventory."

**Pattern 7 (Traceability)**: Compensating transaction → User Story US-4 ("As a buyer, I want my reserved items released if payment fails") → Project Goal ("reliable order fulfillment with no phantom reservations").

The result: a spec section that is complete (checklist passes), unambiguous (clarifications resolved), testable (contract test defined), maintainable (hierarchy keeps it scannable), and implementable (test-first ordering gives a clear starting point).

</details>

---

## Artifact Maintenance

Specifications are **living documents**, not write-once artifacts. Requirements change, stakeholders revise priorities, and edge cases surface during implementation. The SDD artifact chain requires explicit maintenance practices to stay useful.

### When and How to Update

The following diagram shows how a requirement change propagates through the artifact chain, touching every downstream document:

```mermaid
stateDiagram-v2
    [*] --> RequirementChange
    RequirementChange --> UpdateSpec: Edit spec.md
    UpdateSpec --> ReClarify: Flag new ambiguities
    ReClarify --> UpdatePlan: Revise architecture if needed
    UpdatePlan --> UpdateDataModel: Adjust schema if needed
    UpdateDataModel --> UpdateTasks: Re-sequence tasks
    UpdateTasks --> Implement: Generate/update code
    Implement --> [*]

    note right of RequirementChange
        Always start from the spec,
        never patch code directly
    end note
```

> [!WARNING]
> **Spec drift** is the silent killer of SDD projects. It occurs when code evolves beyond what the spec describes — usually because a developer "just fixed it in code" without updating the spec. Once drift begins, the artifact chain breaks: the spec no longer describes the system, the plan no longer matches the spec, and the tasks no longer match the plan. Within weeks, you're back to vibe coding.

### Version Control Patterns

| Practice | Description | When to Use |
|---|---|---|
| **Spec branch** | Create a branch for spec changes, review via PR before merging | Any non-trivial spec update |
| **Linked commits** | Commit message references the spec section: `feat(spec): update US-3 voting limit` | Every spec-related commit |
| **Changelog section** | Add a `## Changelog` section at the bottom of `spec.md` with dated entries | Long-running projects |
| **Snapshot tags** | Tag the repo when a spec version is "approved": `spec-v1.0`, `spec-v1.1` | Before major implementation phases |
| **Diff reviews** | Use `git diff` on spec files in PR reviews to catch unintended changes | Every PR that touches spec files |

### Keeping the Chain Consistent

When a requirement changes, walk the chain forward:

1. **Update `spec.md`** — Modify the affected user story or acceptance criterion.
2. **Re-run Clarify** — Use `/speckit.clarify` to surface new ambiguities introduced by the change.
3. **Update `plan.md`** — If the change affects architecture (new entity, new endpoint, new state), revise the plan.
4. **Update `data-model.md`** — If the schema changes, update the data model and add a migration note.
5. **Update `tasks.md`** — Re-sequence tasks if dependencies changed. Mark completed tasks that need revision.
6. **Update tests** — Contract tests that validate the changed requirement must be updated *before* code.

The `specify update` CLI command (or `/speckit.update` slash command) automates steps 1–5 by propagating a change description through the artifact chain and flagging sections that need human review.

> [!NOTE]
> Artifact maintenance overhead is the most common objection to SDD. In practice, updating a spec takes minutes — far less time than debugging a production bug caused by undocumented requirements. The artifact chain pays for itself the first time a requirement changes and every downstream artifact updates cleanly.

---

## Chapter Summary

The SDD artifact chain — `constitution.md` → `spec.md` → `plan.md` → `data-model.md` → `tasks.md` → code — creates end-to-end traceability from project principles to working software. The 7 template patterns constrain AI behavior at every phase:

1. **What/How Separation** keeps technology out of requirements
2. **`[NEEDS CLARIFICATION]` Markers** surface hidden decisions
3. **Checklists** verify completeness systematically
4. **Phase-Gate Rejection** blocks unnecessary complexity
5. **Hierarchical Detail Management** keeps specs readable
6. **Test-First Ordering** proves implementability before coding
7. **No Speculative Features** enforces traceability

No single pattern is sufficient. Their compound effect — each pattern reinforcing the others — is what transforms AI-assisted development from "fast but unpredictable" to "fast *and* reliable."

To see these patterns applied in practice, work through any workshop scenario:
- **Beginners**: [Scenario A (QuickRetro)](../scenarios/A-quick-retro.md) for the simplest domain
- **Intermediate**: [Scenario M (ShortLink)](../scenarios/M-url-shortener.md) for API contract patterns
- **Advanced**: [Scenario D (Stripe Subscriptions)](../scenarios/D-stripe-subscriptions.md) for financial correctness
- **Expert**: [Scenario P (OrderFlow Saga)](../scenarios/P-order-fulfillment-saga.md) for distributed system specs

For the development workflow that uses these artifacts, continue to [Chapter 6: Development Modes](06-development-modes.md).

---

## Context Management for AI Agents

As AI agents become primary consumers of SDD artifacts, how you manage context becomes a critical engineering discipline.

### The Context Problem

LLM-based AI agents have finite context windows. A large specification, plan, data model, and task list can exceed what the agent can process at once. Without deliberate context management, agents experience **context rot** — gradually losing track of earlier decisions as new information pushes old information out of the window.

> [!WARNING]
> Context rot is invisible. The agent doesn't announce "I forgot your pagination spec." It simply generates code that contradicts it. SDD artifacts serve as the stable anchor that prevents this drift.

### Strategies for Effective Context Management

| Strategy | How It Works | When to Use |
|----------|-------------|-------------|
| **Modular Specs** | Break specs into independent, atomic units (one per feature or concern) | Large projects with many features |
| **Delta Specifications** | Track only what changed since the last version | Iterative refinement cycles |
| **Hierarchical Loading** | Load constitution first, then only the relevant spec section | Every AI interaction |
| **Spec Summaries** | Maintain a 1-page summary of each artifact for quick context loading | Projects with 10+ spec files |
| **Focused Tasking** | Give the agent ONE task at a time with only its relevant spec context | Implementation phase |

### Context Engineering as a Discipline

[Context engineering](https://devblogs.microsoft.com/all-things-azure/context-driven-development-agent-skills-for-microsoft-foundry-and-azure/) is the practice of deliberately structuring, curating, and communicating project knowledge so that AI agents can act with purpose. In SDD, this means:

1. **Constitution as always-loaded context** — the constitution is small enough to include in every interaction
2. **Spec sections loaded on demand** — only the user stories relevant to the current task
3. **Plan excerpts, not full plans** — the architecture decision for the current component only
4. **Task isolation** — one task at a time, with its dependencies explicitly stated

> [!TIP]
> Think of context management like database indexing: you don't load the entire database into memory. You load exactly what the current query needs. SDD artifacts are your "indexes" into project knowledge.

<details>
<summary><strong>Example: Context loading for a voting API task</strong></summary>

Instead of loading the entire spec, plan, and task list, load only:

1. **Constitution** (always): 15 lines of principles
2. **Spec §4.2**: Voting Rules (the relevant user story)
3. **Plan §3.1**: API Design Decisions (the relevant architecture)
4. **Task 3**: Implement Vote API (the current task)
5. **Data model**: `votes` table schema only

Total context: ~200 lines instead of ~2,000. The agent has everything it needs and nothing it doesn't.

</details>

---

[← Previous: The Constitution](04-constitution.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Development Modes →](06-development-modes.md)
