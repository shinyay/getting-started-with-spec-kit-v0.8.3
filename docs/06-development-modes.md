# Chapter 6: Development Modes & Team Workflows

> **How SDD adapts to greenfield, brownfield, and creative exploration**

[← Previous: Artifacts & Patterns](05-artifacts-and-patterns.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Skill Progression →](07-skill-progression.md)

---

## Table of Contents

- [1. The Three Development Modes](#1-the-three-development-modes)
  - [Greenfield (0 → 1)](#greenfield-0--1)
  - [Creative Exploration (0 → 1′, 1″, … → N)](#creative-exploration-0--1-1--n)
  - [Brownfield (Scoped SDD)](#brownfield-scoped-sdd)
  - [Comparing the Modes](#comparing-the-modes)
- [2. SDD as a Team Process](#2-sdd-as-a-team-process)
  - [Spec Branches](#spec-branches)
  - [Team Roles](#team-roles)
  - [Enabling Parallel Work](#enabling-parallel-work)
  - [Onboarding Through Specs](#onboarding-through-specs)
- [3. SDD in the SDLC](#3-sdd-in-the-sdlc)
  - [Integration with Agile and Scrum](#integration-with-agile-and-scrum)
  - [Specs in the CI/CD Pipeline](#specs-in-the-cicd-pipeline)
  - [Requirements as a Continuous Activity](#requirements-as-a-continuous-activity)
- [4. Real-World Workflow Scenarios](#4-real-world-workflow-scenarios)
  - [Solo Developer](#solo-developer)
  - [Small Team (2–5)](#small-team-25)
  - [Large Team](#large-team)
  - [Open-Source Project](#open-source-project)
  - [Comparing Workflows](#comparing-workflows)
- [Chapter Summary](#chapter-summary)

---

## 1. The Three Development Modes

Not every project starts the same way. A brand-new side project, a creative
spike exploring three competing architectures, and a feature bolted onto an
eight-year-old monolith each demand a different rhythm. SDD accommodates all
three through **development modes** — the same six phases
(Constitution → Specify → Clarify → Plan → Tasks → Implement) applied with
different entry points, scope, and iteration cadence.

The following state diagram shows how a project selects its development mode.
The choice depends on the state of the existing codebase and the nature of the
work being done.

```mermaid
stateDiagram-v2
    [*] --> Assess
    Assess --> Greenfield : No existing code
    Assess --> Brownfield : Existing codebase
    Assess --> Creative : Multiple viable designs

    Greenfield --> Constitution
    Creative --> Constitution
    Brownfield --> ScopedConstitution : Scoped to feature

    Constitution --> Specify
    ScopedConstitution --> Specify

    Specify --> Clarify
    Clarify --> Plan
    Plan --> Tasks
    Tasks --> Implement
    Implement --> [*]
```

> [!NOTE]
> You don't have to choose one mode for an entire project. A greenfield app
> might enter creative-exploration mode for its real-time subsystem and shift
> to brownfield mode once v1 ships and feature requests start arriving.

---

### Greenfield (0 → 1)

Greenfield is the canonical SDD path. There is no legacy code, no inherited
constraints, no tech debt — just a blank canvas and a problem statement. Every
workshop scenario at the ⭐ level is designed to be tackled greenfield so you
can practise the full lifecycle without distractions.

**When to use it:**

- New product, service, or module with no pre-existing code.
- Hackathon or prototype where you want a spec before you start coding.
- Any [Scenario A (QuickRetro)](../scenarios/A-QuickRetro/) or
  [Scenario J (Pomodoro Timer)](../scenarios/J-PomodoroTimer/) style project
  where the scope fits in a single sprint.

The full six-phase workflow runs end-to-end. The checklist below maps each
step to its CLI command and output artifact:

> [!TIP]
> In greenfield mode, spend extra time on the **Clarify** phase. Every
> ambiguity you resolve here saves an order of magnitude of rework later.
> In [Scenario D (Stripe Subscriptions)](../scenarios/D-StripeSubscriptions/),
> clarifying webhook idempotency rules up front prevents an entire class of
> double-charge bugs.

**Greenfield checklist:**

| Step | Action | Output Artifact |
|------|--------|-----------------|
| 1 | Write a 2-paragraph product vision | `constitution.md` |
| 2 | Run `specify constitution` | Validated constitution |
| 3 | Run `specify spec` | `spec.md` with architecture |
| 4 | Run `specify clarify` (repeat until clean) | Annotated Q&A log |
| 5 | Run `specify plan` | `plan.md` with milestones |
| 6 | Run `specify tasks` | `tasks.md` with acceptance criteria |
| 7 | Implement task-by-task | Working code + tests |

---

### Creative Exploration (0 → 1′, 1″, … → N)

Sometimes you don't know the right architecture until you've tried several.
Creative exploration formalises this: you write **one spec**, then branch it
into **multiple parallel implementations** to evaluate trade-offs empirically.

The model is: `0 → 1, (1′, 1″, …), 2, 3, N`

- **0** — the blank slate.
- **1, 1′, 1″** — competing first implementations, each following the same
  spec but choosing different architectural paths.
- **2** — the winning approach, promoted to the main line.
- **3 → N** — subsequent iterations build on the winner.

**Concrete example — Scenario E (Collaborative Whiteboard):**

The spec calls for real-time multi-user drawing. Two viable transport options
exist: WebSocket and Server-Sent Events (SSE) with REST mutations. Rather than
debating in a meeting, the team creates two spec branches:

| Branch | Transport | Pros | Cons |
|--------|-----------|------|------|
| `spec/ws-transport` | WebSocket | Bidirectional, low latency | Stateful connections, harder to scale |
| `spec/sse-transport` | SSE + REST | Stateless, HTTP/2 friendly | Higher latency for writes, more requests |

Each branch goes through Plan → Tasks → Implement (a thin vertical slice).
After a time-boxed spike, the team evaluates both prototypes against the spec's
non-functional requirements and **merges the winner** back into main.

The following diagram illustrates the branching and evaluation flow in creative
exploration mode. Notice that both branches share the same Constitution and
Specify output — divergence only happens at the Plan phase.

```mermaid
graph TD
    A[Constitution + Specify + Clarify] --> B[Plan: Branch 1 - WebSocket]
    A --> C[Plan: Branch 2 - SSE + REST]
    B --> D[Tasks + Implement: WS Prototype]
    C --> E[Tasks + Implement: SSE Prototype]
    D --> F{Evaluate Against Spec NFRs}
    E --> F
    F -->|Winner| G[Merge to Main]
    F -->|Loser| H[Archive Branch]
    G --> I[Continue: 2, 3, … N]
```

> [!IMPORTANT]
> Creative exploration is **not** an excuse to skip the spec. Both branches
> must implement the *same* specification. The divergence is in *how*, not
> *what*. If you find yourself changing the spec to fit an implementation,
> you've drifted from exploration into scope creep.

**When to use it:**

- The spec has non-functional requirements (latency, throughput, cost) that
  can only be validated through implementation.
- Two or more competing technologies are viable, and the team has no
  consensus.
- You want to de-risk a critical architectural decision before committing
  (e.g., choosing a state-management approach in
  [Scenario N (KanbanFlow)](../scenarios/N-KanbanFlow/)).

<details>
<summary><strong>🔍 Worked example: exploration branches for Scenario E</strong></summary>

**Day 1 — Shared spec work:**

```text
$ specify constitution      # "A collaborative whiteboard for remote teams"
$ specify spec              # Includes NFRs: <100ms latency, 50 concurrent users
$ specify clarify           # Resolves: conflict resolution strategy = CRDT
```

**Day 2 — Branch divergence:**

```text
# Developer A
$ git checkout -b spec/ws-transport
$ specify plan              # WebSocket-based plan
$ specify tasks             # 12 tasks, ~3 days of work
# Implements thin vertical slice: 1 canvas, 2 users, draw + undo

# Developer B
$ git checkout -b spec/sse-transport
$ specify plan              # SSE + REST-based plan
$ specify tasks             # 14 tasks, ~3 days of work
# Implements same vertical slice with SSE
```

**Day 5 — Evaluation:**

| Criterion | WS Branch | SSE Branch | Winner |
|-----------|-----------|------------|--------|
| P95 latency (draw op) | 23 ms | 87 ms | WS |
| Horizontal scale cost | 3 pods | 1 pod | SSE |
| Code complexity (LOC) | 1,400 | 980 | SSE |
| Spec compliance | 100 % | 100 % | Tie |

Team decision: **WebSocket** wins on latency (the spec's primary NFR).
The SSE branch is archived; the WS branch is merged and becomes the baseline
for continued development.

</details>

---

### Brownfield (Scoped SDD)

Most real-world development happens in brownfield: you're adding a feature,
fixing a subsystem, or migrating a dependency inside an existing codebase.
Running the full six-phase SDD workflow from scratch would be overkill — you
don't need a new constitution for the whole product. Instead, you apply
**scoped SDD**: the six phases operate on the *feature*, not the *product*.

**Concrete example — Scenario C (OIDC SSO + RBAC):**

An existing SaaS app uses email-and-password authentication. The customer
demands OIDC single sign-on with role-based access control. The app has
150,000 lines of code, a PostgreSQL database, and a React front end.

Scoped SDD for this feature:

1. **Scoped Constitution** — "Add OIDC SSO and RBAC to the existing auth
   subsystem while maintaining backward compatibility with email/password
   login."
2. **Specify** — Detail the OIDC flow, token validation, role hierarchy, and
   migration path. The spec explicitly lists *inherited constraints*: existing
   session table schema, React router structure, deployment on AWS ECS.
3. **Clarify** — Resolve questions like: "Do existing users need to re-enroll?"
   "Which IdPs must we support on day one?" "How do roles map to existing
   permission flags?"
4. **Plan** — Milestones scoped to the auth subsystem only.
5. **Tasks** — Each task references both the new spec and the relevant existing
   code files.
6. **Implement** — Code changes are scoped; the spec acts as a safety net
   against unintended side effects.

> [!WARNING]
> The biggest risk in brownfield SDD is **implicit constraints** — things the
> existing codebase assumes but never documents. During the Specify phase, use
> `specify spec` with the `--context` flag to feed existing code into the
> specification process. In [Scenario I (API Versioning Migration)](../scenarios/I-APIVersioningMigration/),
> forgetting that the mobile client caches v1 responses for 24 hours caused a
> week of debugging.

**Introducing SDD incrementally:** Start with one well-scoped feature.
Capture inherited constraints (schemas, APIs, assumptions). Let specs grow
organically — each feature adds a chapter. When the SDD-specced feature ships
with fewer bugs and clearer PRs, the team will adopt the practice voluntarily.

---

### Comparing the Modes

| Dimension | Greenfield | Creative Exploration | Brownfield |
|-----------|-----------|---------------------|------------|
| **Starting point** | Blank canvas | Blank canvas + uncertainty | Existing codebase |
| **Constitution scope** | Whole product | Whole product | Single feature / subsystem |
| **Phases used** | All 6 | All 6 × N branches | All 6 (scoped) |
| **Typical team size** | 1–5 | 2–4 per branch | 1–3 per feature |
| **Key risk** | Over-specifying | Scope creep across branches | Missing implicit constraints |
| **Workshop examples** | [A-QuickRetro](../scenarios/A-QuickRetro/), [J-Pomodoro](../scenarios/J-PomodoroTimer/), [K-MarkdownPad](../scenarios/K-MarkdownPad/) | [E-Whiteboard](../scenarios/E-CollaborativeWhiteboard/), [N-KanbanFlow](../scenarios/N-KanbanFlow/) | [C-OIDC SSO](../scenarios/C-OIDCSSO/), [I-API Migration](../scenarios/I-APIVersioningMigration/) |
| **Spec-to-code ratio** | High (spec is the product's DNA) | Medium (spec shared, plans diverge) | Low-to-medium (scoped spec) |
| **When it shines** | New products, prototypes | Architectural decisions | Feature development, migrations |

---

## 2. SDD as a Team Process

SDD isn't just a solo developer's tool. Its biggest leverage appears when a
team uses specs as shared contracts — replacing long Slack threads, stale wiki
pages, and tribal knowledge.

### Spec Branches

Specs live in version control alongside code, following a standard branching
model:

1. **Create a spec branch** — `git checkout -b spec/payment-webhooks`
2. **Author the spec** — Run Constitution through Tasks on the branch.
3. **Open a spec PR** — Team reviews the specification *before* code is written.
4. **Merge the spec** — Once approved, the spec lands on `main`.
5. **Implement against the merged spec** — Implementation PRs reference the
   spec PR for traceability.

By the time code review happens, the reviewer already agrees on *what* the
code should do. Review shifts from "should we build this?" to "does this
correctly build what we agreed on?"

### Team Roles

In a team practising SDD, three roles emerge naturally. They are not job titles
— a single person can fill more than one role, and roles rotate between
features.

| Role | Responsibilities | When Active | Workshop Parallel |
|------|-----------------|-------------|-------------------|
| **Spec Author** | Writes the constitution and initial spec. Runs `specify constitution`, `specify spec`. Owns the narrative. | Constitution → Specify | The person who picks a scenario and starts writing |
| **Spec Reviewer** | Reviews the spec PR. Challenges assumptions, identifies missing edge cases, validates NFRs. | Specify → Clarify | A workshop partner reviewing your spec before you code |
| **Implementer** | Writes code against the tasks. Flags spec gaps discovered during implementation. Opens spec-amendment PRs. | Tasks → Implement | The person writing code in [Scenario L (RecipeBox)](../scenarios/L-RecipeBox/) after the spec is merged |

> [!TIP]
> Rotate the **Spec Author** role across team members. Writing specs builds
> product thinking and system design skills. In the workshop, try authoring a
> spec for [Scenario M (ShortLink)](../scenarios/M-ShortLink/) even if someone
> else will implement it.

### Enabling Parallel Work

A well-written spec with clearly defined module boundaries enables the team to
split implementation across multiple developers without constant
synchronisation. Consider [Scenario F (Event Ingestion Pipeline)](../scenarios/F-EventIngestionPipeline/):

- **Developer A** implements the ingestion API (HTTP endpoint + validation).
- **Developer B** implements the message broker consumer (Kafka/SQS).
- **Developer C** implements the storage layer (ClickHouse / TimescaleDB).

All three work from the same spec. The spec's interface contracts (request
schemas, message formats, table definitions) act as compile-time guarantees
that the pieces will fit together. Without the spec, developers A, B, and C
would need daily standups just to agree on JSON field names.

### Onboarding Through Specs

New team members typically face weeks of ramp-up: reading code, tracing call
stacks, and asking "why does this endpoint return a 422 here?" Specs shortcut
this by giving newcomers a readable map of the system.

With SDD, onboarding becomes: read `constitution.md` (product vision, 5 min) →
read `spec.md` (architecture + data model) → read `tasks.md` (what's built,
what remains) → pick a task and start contributing. A developer joining
[Scenario R (FlagShip Feature Flags)](../scenarios/R-FlagShipFeatureFlags/)
can understand the flag evaluation engine and rollout algorithm from the spec
alone — without reading a single line of code.

---

## 3. SDD in the SDLC

SDD is not a replacement for Agile, Scrum, or Kanban. It is a **practice**
that fits *inside* these frameworks, much like TDD or code review.

### Integration with Agile and Scrum

In Scrum, SDD adds structure to the *front half* of the sprint — the part
where the team figures out what to build — without affecting velocity tracking,
retrospectives, or ceremonies.

| Sprint Phase | Traditional | With SDD |
|--------------|------------|----------|
| **Backlog refinement** | PM writes user stories; team estimates | PM + Spec Author draft a scoped constitution; team reviews |
| **Sprint planning** | Team picks stories, discusses approach | Team picks stories that already have merged specs; planning focuses on task assignment |
| **Development** | Developer interprets story, designs on the fly | Developer implements against spec tasks with clear acceptance criteria |
| **Code review** | Reviewer must understand intent from code + story | Reviewer compares code against spec; intent is explicit |
| **Demo / Review** | PM validates output against mental model | PM validates output against spec; deviations are visible |

The key shift: **specifications replace tribal knowledge as the contract
between product and engineering.**

### Specs in the CI/CD Pipeline

Specs are not just documents — they are testable artifacts. As the team
matures, specs can be validated automatically:

- **Schema validation** — Ensure spec files conform to the expected structure.
- **Spec–code drift detection** — Compare API routes in code against routes
  declared in the spec. Flag undocumented endpoints.
- **Task completion tracking** — Parse `tasks.md` and cross-reference with
  merged PRs to generate a progress dashboard.
- **NFR validation** — Run performance benchmarks defined in the spec as part
  of the CI pipeline (e.g., "P95 latency < 100 ms" from
  [Scenario F](../scenarios/F-EventIngestionPipeline/)).

### Requirements as a Continuous Activity

In waterfall, requirements happen once at the start. In Agile, they are
"just-in-time" user stories. SDD takes a middle path: requirements are
**continuously refined artifacts** that evolve alongside the code. Every
implementation PR is an opportunity to update the spec — add a new edge case,
update a response format, or remove a dropped feature. The spec reflects
reality, not a frozen wish list from six months ago.

<details>
<summary><strong>📋 Mapping SDD phases to sprint activities</strong></summary>

**Two-week sprint timeline with SDD:**

| Day | Scrum Activity | SDD Activity | Artifacts Updated |
|-----|---------------|--------------|-------------------|
| 1 | Sprint planning | Assign spec-authoring for new features | — |
| 1–2 | — | Constitution + Specify for upcoming features | `constitution.md`, `spec.md` |
| 2–3 | — | Clarify (team Q&A, async review) | Clarify log in spec |
| 3 | Spec PR review | Team reviews specs; merges approved ones | Merged spec PRs |
| 3–4 | — | Plan + Tasks for merged specs | `plan.md`, `tasks.md` |
| 4–10 | Development | Implement against tasks | Code + tests |
| 10 | Code review | Review code against spec | — |
| 10 | Demo | Validate against spec NFRs | — |
| 10 | Retro | Discuss spec quality; update SDD practices | — |

**Key insight:** Spec work for Sprint N+1 can begin during Sprint N's
implementation phase, creating a smooth pipeline. The Spec Author for the next
feature can start writing the constitution while implementers are coding the
current feature.

This maps naturally to how teams tackle multi-scenario workshops: while one
pair implements [Scenario H (Log Analysis CLI)](../scenarios/H-LogAnalysisCLI/),
another pair specs out [Scenario G (Terraform + GitHub Actions)](../scenarios/G-TerraformGitHubActions/)
for the next iteration.

</details>

---

## 4. Real-World Workflow Scenarios

The development mode (greenfield, creative, brownfield) tells you *how* to
apply SDD. The workflow scenario tells you *who* does what and *when*. Below
are four common team shapes and how SDD adapts to each.

### Solo Developer

You wear all three hats: author, reviewer, and implementer. The spec is your
conversation with your future self.

**Workflow:**
1. Write the constitution and spec in a single session.
2. Run `specify clarify` and answer the AI's questions honestly — this is your
   self-review.
3. Generate the plan and tasks.
4. Implement task-by-task, checking each one off in `tasks.md`.
5. When you return to the project after a break, read the spec instead of
   re-reading code.

**Best for:** Side projects, hackathons, workshop scenarios like
[Scenario J (Pomodoro Timer)](../scenarios/J-PomodoroTimer/) and
[Scenario K (MarkdownPad)](../scenarios/K-MarkdownPad/).

### Small Team (2–5)

The sweet spot for SDD. The team is small enough that spec reviews are fast,
but large enough that specifications prevent miscommunication.

**Workflow:**
1. One person authors the spec; others review the spec PR.
2. Clarify phase happens as PR comments — async and documented.
3. After merge, tasks are distributed among the team.
4. Daily standups reference task IDs from `tasks.md`, not vague descriptions.
5. Implementation PRs link back to the spec PR for traceability.

**Best for:** Startup teams, feature squads, workshop scenarios like
[Scenario B (Field Inspection PWA)](../scenarios/B-FieldInspectionPWA/) and
[Scenario D (Stripe Subscriptions)](../scenarios/D-StripeSubscriptions/).

### Large Team

With 10+ developers, SDD becomes the coordination layer that replaces design
documents, architecture decision records (ADRs), and half of Confluence.

**Workflow:**
1. A tech lead or architect authors the constitution and high-level spec.
2. Sub-team leads flesh out spec sections for their domains.
3. Spec review involves cross-team stakeholders (security, SRE, product).
4. Tasks are generated per sub-team, with explicit interface contracts
   between teams.
5. Implementation follows trunk-based development; the spec acts as the
   integration contract.

**Best for:** Platform teams, multi-service architectures, scenarios like
[Scenario F (Event Ingestion Pipeline)](../scenarios/F-EventIngestionPipeline/)
and [Scenario P (OrderFlow Saga)](../scenarios/P-OrderFlowSaga/).

### Open-Source Project

In open source, contributors are distributed, asynchronous, and often
unfamiliar with the codebase. Specs lower the barrier to contribution
dramatically.

**Workflow:**
1. Maintainer writes the spec for a feature or improvement.
2. Spec is published as a GitHub Issue or Discussion with a "spec" label.
3. Contributors claim tasks from `tasks.md` via issue comments.
4. PRs reference both the task and the spec, making review faster.
5. New contributors read the spec to understand the subsystem before
   submitting their first PR.

**Best for:** Libraries, frameworks, CLI tools, scenarios like
[Scenario Q (PlugKit Runtime)](../scenarios/Q-PlugKit/) and
[Scenario R (FlagShip Feature Flags)](../scenarios/R-FlagShipFeatureFlags/).

### Comparing Workflows

| Dimension | Solo | Small Team | Large Team | Open Source |
|-----------|------|-----------|------------|-------------|
| **Spec author** | You | Rotating | Tech lead + sub-leads | Maintainer |
| **Review method** | Self-review via Clarify | PR comments | Cross-team review | Public discussion |
| **Task assignment** | Self-assigned | Team standup | Sub-team leads | Volunteer via issues |
| **Communication overhead** | None | Low | Medium | High (async) |
| **Spec formality** | Informal notes OK | Semi-formal | Formal, versioned | Formal, public |
| **Biggest benefit** | Future-self documentation | Prevents miscommunication | Replaces design docs | Lowers contribution barrier |
| **Workshop scenarios** | ⭐ scenarios | ⭐⭐ scenarios | ⭐⭐⭐ scenarios | ⭐⭐⭐⭐ scenarios |

<details>
<summary><strong>🗓️ A day in the life: small-team SDD workflow</strong></summary>

**9:00 AM — Standup (10 min)**

Three active features, each with a merged spec:

- **Feature A** ([Scenario O — MoneyTrail](../scenarios/O-MoneyTrail/)):
  6/8 tasks done. Dev 1 is on task 7 (CSV validation edge cases).
- **Feature B** ([Scenario M — ShortLink](../scenarios/M-ShortLink/)):
  Spec PR open, awaiting review. Dev 2 will review after standup.
- **Feature C** ([Scenario L — RecipeBox](../scenarios/L-RecipeBox/)):
  Dev 3 authored the constitution yesterday; today they run `specify spec`.

**9:15 AM — Spec review (Dev 2)**

Dev 2 opens the ShortLink spec PR and leaves three comments:

1. "What happens when a custom alias collides? 409 Conflict?"
2. "Click analytics: real-time or batched? Affects storage choice."
3. "Rate limit says 100 req/min — per-user or per-IP?"

These trigger a Clarify update. The spec author resolves all three; the PR
merges at 11:00 AM.

**11:30 AM — Task generation**

Dev 2 runs `specify plan` and `specify tasks` on the merged spec — 10 tasks
across 3 milestones. Quick huddle assigns them:

- Dev 2: URL creation + alias collision (tasks 1–3)
- Dev 4: Click analytics ingestion + storage (tasks 4–6)
- Dev 5: Link expiration scheduler (tasks 7–9)
- Task 10 (integration tests) waits for tasks 1–9.

**2:00 PM — Implementation**

All three devs code against their tasks. Dev 4 discovers the analytics schema
doesn't account for referrer URLs and opens a one-line spec amendment PR:

```diff
+ | referrer_url | TEXT | NULL | HTTP Referer header from the click |
```

Reviewed and merged in 15 minutes.

**4:30 PM — Code review**

Dev 1 finishes the MoneyTrail CSV validation task. Reviewer (Dev 3) checks
the PR against the spec's validation rules table — review takes 20 minutes
because both agree on *what*; discussion is only about *how*.

**5:00 PM — End of day**

Task statuses updated. Tomorrow's standup references the same task IDs. No
knowledge lost; no decisions forgotten.

</details>

---

## Chapter Summary

SDD is not a rigid, one-size-fits-all methodology. It adapts:

- **Greenfield** projects use the full six-phase workflow from a blank slate.
  See [Chapter 3](03-sdd-lifecycle.md) for a detailed phase-by-phase walkthrough.
- **Creative exploration** branches the spec into competing implementations,
  evaluates them empirically, and merges the winner.
- **Brownfield** projects scope SDD to individual features, respecting
  inherited constraints from the existing codebase.
- **Team workflows** scale from solo developers to large distributed teams,
  with specs replacing tribal knowledge as the coordination layer.
- **SDLC integration** maps SDD phases onto Agile sprints without replacing
  existing ceremonies.

The next chapter, [Chapter 7: Skill Progression](07-skill-progression.md),
maps the workshop's 18 scenarios onto a learning ladder — from your first
⭐ spec to a ⭐⭐⭐⭐ distributed-systems challenge.

---

[← Previous: Artifacts & Patterns](05-artifacts-and-patterns.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Skill Progression →](07-skill-progression.md)
