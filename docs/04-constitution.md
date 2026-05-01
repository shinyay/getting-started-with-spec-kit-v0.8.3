# Chapter 4: The Constitution — Architectural DNA

*Immutable principles that govern how specifications become code*

Every nation has a constitution — a set of non-negotiable rules that constrain what government can and cannot do. Without one, power is exercised ad hoc, decisions are inconsistent, and citizens can't predict what comes next.

SDD projects face the same challenge. Without a constitution, AI becomes the unconstrained government: it makes architectural decisions silently, picks frameworks on a whim, invents abstractions you never asked for, and scatters patterns that conflict with each other. **The constitution is your check on that power.**

It is the **first artifact you write** — before any spec, before any plan, before a single line of code. Everything downstream inherits from it.

---

## Why Constitutions Matter

Consider what happens without one:

```
You: "Build a REST API for user management."
AI:  (silently decides) → ORM with 4 layers of abstraction
                        → custom middleware framework
                        → microservice architecture for 200 users
                        → mocks instead of real database tests
```

None of those decisions were in your prompt. The AI filled the gaps with *its own* architectural opinions — and you won't discover the consequences until week three.

> [!WARNING]
> Without a constitution, **every ambiguity becomes an AI decision**. You don't get errors — you get silent architectural drift that compounds over time.

A constitution eliminates this by declaring the rules upfront:

```mermaid
graph LR
    C["🏛️ Constitution"] --> S["📋 Spec"]
    C --> P["📐 Plan"]
    C --> T["✅ Tasks"]
    C --> I["💻 Implementation"]

    S -.->|"constrained by"| C
    P -.->|"validated against"| C
    T -.->|"checked by gates"| C
    I -.->|"enforced via tests"| C
```

The constitution shapes every subsequent phase:
- **What the spec can contain** — no features that violate principles
- **What the plan must address** — architecture must satisfy all articles
- **What tasks look like** — each task inherits constraints
- **What implementation must prove** — tests validate constitutional compliance

> [!IMPORTANT]
> The constitution is Phase 1 of SDD for a reason. It is not documentation — it is **the architectural DNA** that every other artifact inherits.

---

## The 9 Articles of Development

These articles form the core governance of an SDD project. Each article constrains a specific dimension of development.

| # | Article | One-Line Summary |
|---|---------|-----------------|
| I | Library-First | Features begin as standalone, reusable libraries |
| II | CLI Interface Mandate | All functionality accessible via command line |
| III | Test-First Imperative | Tests before code — no exceptions |
| IV | Data Management Standards | Explicit schemas, migrations, validation |
| V | Error Handling Standards | Structured errors with codes, context, recovery |
| VI | Documentation Requirements | Living docs generated from code and specs |
| VII | Minimal Project Structure | Start with ≤3 projects; justify additions |
| VIII | Anti-Abstraction | Use frameworks directly; no premature wrappers |
| IX | Integration-First Testing | Real databases, actual services, true contracts |

---

### Article I: Library-First Principle

> Features begin as standalone libraries — modular, testable, independently deployable.

**Rationale:** When functionality lives inside a monolithic application, it can't be reused, tested in isolation, or replaced without surgery. Libraries enforce boundaries naturally.

**Example:** Building a notification system? Don't embed it in your API controller. Create a `notifications` library with its own interface, tests, and configuration. The API controller *consumes* it.

| Without Library-First | With Library-First |
|----------------------|-------------------|
| Notification logic embedded in API routes | `notifications` library with clean interface |
| Can't test without spinning up the full app | Test the library independently |
| Can't reuse in a CLI tool or worker | Import the library anywhere |
| Replacing email with SMS requires API changes | Swap the provider; interface stays stable |

**What it prevents:** God objects, circular dependencies, untestable business logic, vendor lock-in at the application layer.

---

### Article II: CLI Interface Mandate

> All functionality must be accessible via CLI — text in, text out, JSON for machines.

**Rationale:** If a feature can only be tested through a browser or a GUI, you've coupled your logic to your presentation layer. CLI access guarantees that business logic is separable.

**Example:**
```bash
# Create a user via CLI — same logic as the web form
$ app users create --name "Alice" --email "alice@example.com" --output json
{"id": "u_abc123", "name": "Alice", "status": "active"}
```

> [!TIP]
> The CLI mandate doesn't mean you *only* use CLI. It means every feature **can** be exercised via CLI. This makes automation, testing, and debugging dramatically simpler.

> [!NOTE]
> **A note on terminology — "integration" in this chapter vs. Spec Kit's `--integration` flag:** This chapter uses "integration testing" in the classical sense — testing components together in a realistic environment. Spec Kit v0.7 separately introduced a CLI flag called `--integration <agent>` that selects which AI coding agent (Copilot, Claude, Codex, etc.) the project is scaffolded for. The two senses are unrelated; the testing concept predates Spec Kit by several decades.

**What it prevents:** Business logic hidden inside UI components, features that can only be tested manually, integration testing nightmares.

---

### Article III: Test-First Imperative

> TDD is non-negotiable. Tests are written before implementation. Red → Green → Refactor.

**Rationale:** Tests written after implementation confirm what you built, not what you intended. Tests written *before* implementation define the contract — they are executable specifications.

```mermaid
graph LR
    R["🔴 Red<br/>Write failing test"] --> G["🟢 Green<br/>Minimal code to pass"]
    G --> RF["🔵 Refactor<br/>Clean up, keep green"]
    RF --> R

    style R fill:#fee,stroke:#c00
    style G fill:#efe,stroke:#0a0
    style RF fill:#eef,stroke:#00c
```

| Phase | What Happens | Key Question |
|-------|-------------|-------------|
| 🔴 Red | Write a test that describes desired behavior | "What should this do?" |
| 🟢 Green | Write the *minimum* code to pass the test | "What's the simplest thing that works?" |
| 🔵 Refactor | Improve structure without changing behavior | "Can this be cleaner?" |

**What it prevents:** Untested edge cases, specs that diverge from implementation, "it works on my machine" syndrome.

---

### Articles IV–VI: Data, Errors, and Documentation

These three articles address cross-cutting concerns that AI frequently gets wrong when left unconstrained.

| Article | Domain | Key Requirement | AI Without It |
|---------|--------|----------------|---------------|
| **IV** — Data Management | Schemas, migrations, validation | Explicit schemas with versioned migrations | Generates inline SQL, skips migrations, no validation |
| **V** — Error Handling | Error structure, codes, recovery | Structured errors with codes + context + recovery path | Returns raw strings, swallows exceptions, no error codes |
| **VI** — Documentation | Living docs, API docs, decisions | Docs generated from code/specs, decision records kept | No docs, or docs that drift from reality within a week |

> [!NOTE]
> Articles IV–VI are where most "it works in demo but breaks in production" bugs originate. They're boring. They're critical. They're the articles AI skips first.

---

### Article VII: Minimal Project Structure

> Start with ≤3 projects. Every additional project requires documented justification.

**Rationale:** AI loves to generate elaborate multi-project architectures. For an MVP with 200 users, you don't need 12 microservices. You need a working product.

**Example justification for a 4th project:**

| Question | Answer |
|----------|--------|
| What problem does this project solve? | Background job processing requires different scaling |
| Why can't it live in an existing project? | Long-running jobs block the API event loop |
| What's the cost of adding it? | New deployment, new monitoring, new failure mode |
| What's the cost of NOT adding it? | API latency exceeds SLA during batch operations |

**What it prevents:** Premature microservices, deployment complexity, "architecture astronaut" syndrome.

---

### Article VIII: Anti-Abstraction

> Use frameworks directly. No premature wrappers. No abstraction without 3+ concrete use cases.

**Rationale:** Every abstraction is a bet that the future will need it. Most bets lose. The wrapper you write today becomes the legacy code you maintain tomorrow.

```
❌  class DatabaseWrapper { ... }     // Wraps pg for "flexibility"
✅  import { Pool } from 'pg';        // Use pg directly
```

> [!WARNING]
> "But what if we need to swap databases later?" — You probably won't. And if you do, a wrapper you wrote before understanding the new database will be worse than no wrapper at all.

**What it prevents:** Premature abstraction, leaky wrappers that mask framework behavior, increased surface area for bugs.

---

### Article IX: Integration-First Testing

> Real databases over mocks. Actual services over stubs. Test contracts, not assumptions.

**Rationale:** Mocks tell you that your code calls the right *functions*. Integration tests tell you that your system produces the right *outcomes*. Users experience outcomes, not function calls.

| Mock Testing | Integration-First Testing |
|-------------|--------------------------|
| Tests pass even when DB schema changes | Tests fail immediately on schema drift |
| Mock returns `{ok: true}` regardless | Real service returns actual error codes |
| 100% coverage, 0% confidence | Fewer tests, real confidence |
| Fast but fragile | Slower but trustworthy |

**What it prevents:** False confidence from green mocks, schema drift, API contract violations, "the tests pass but production is broken."

---

## The 4 Design Philosophies (Immutable)

While articles are specific constraints, design philosophies are the **values** that inform every decision. They don't tell you *what* to do — they tell you *which direction to lean* when trade-offs arise.

| Philosophy | Meaning | When You'll Feel It |
|-----------|---------|-------------------|
| **Modularity > Monoliths** | Isolated components over tangled systems | Choosing between one big file and several focused ones |
| **Observability > Opacity** | Visible behavior over black boxes | Deciding whether to add structured logging |
| **Simplicity > Cleverness** | Straightforward over sophisticated | Choosing between a one-liner and readable code |
| **Integration > Isolation** | System-level truth over unit-level assumptions | Choosing between mocks and real services |

---

### Modularity > Monoliths

Isolated components are easier to test, replace, and reason about. When a module fails, you know *which* module failed. When a monolith fails, you go spelunking.

**Real-world scenario:** Your notification system needs to support email, SMS, and Slack. In a monolith, you add three `if` branches in one function. With modularity, you define a `Notifier` interface and three implementations. Adding push notifications becomes *adding a file*, not *editing a god function*.

---

### Observability > Opacity

If you can't see what the system does, you can't debug it. Observability isn't logging — it's **structured insight** into system behavior at every layer.

**Real-world scenario:** A user reports that their payment failed. With opacity, you search through unstructured log files for 30 minutes. With observability, you query: `trace_id=abc123` and see every step — API received request → validation passed → payment provider returned `insufficient_funds` → user notified.

---

### Simplicity > Cleverness

Clever code impresses in code reviews. Simple code survives in production. Every clever trick is a maintenance burden for the next developer (who might be you, six months from now).

**Real-world scenario:** You could use a recursive generic type with conditional inference to validate API payloads at compile time. Or you could use a straightforward validation function with clear error messages. The second one ships faster, fails with better errors, and can be debugged by any team member.

> [!TIP]
> A useful test: **Can a junior developer understand this code in 5 minutes?** If not, it's probably too clever.

---

### Integration > Isolation

Test the system as users experience it. A unit test that mocks every dependency proves that your code works *with those mocks*. An integration test proves it works *in reality*.

**Real-world scenario:** Your unit tests mock the database and all pass. You deploy. The production database has a different collation setting — string comparisons behave differently. Integration tests with a real database would have caught this on day one.

---

## Phase -1 Gates — Pre-Implementation Quality Checks

Phase -1 gates run **before any implementation begins**. They are constitutional enforcement checkpoints that validate your plan against your principles.

```mermaid
graph TD
    SPEC["📋 Specification"] --> PLAN["📐 Implementation Plan"]
    PLAN --> G1{"🚪 Simplicity Gate"}
    G1 -->|Pass| G2{"🚪 Anti-Abstraction Gate"}
    G1 -->|Fail| FIX1["Simplify & resubmit"]
    FIX1 --> G1
    G2 -->|Pass| G3{"🚪 Integration-First Gate"}
    G2 -->|Fail| FIX2["Remove abstraction & resubmit"]
    FIX2 --> G2
    G3 -->|Pass| IMPL["💻 Begin Implementation"]
    G3 -->|Fail| FIX3["Define contracts & resubmit"]
    FIX3 --> G3

    style G1 fill:#ffd,stroke:#cc0
    style G2 fill:#ffd,stroke:#cc0
    style G3 fill:#ffd,stroke:#cc0
    style IMPL fill:#dfd,stroke:#0a0
```

---

### Simplicity Gate: "Can this be simpler?"

For every component in the plan, ask: *Is there a simpler alternative that meets the same requirements?*

**Worked example:**

| Plan says | Gate challenge | Outcome |
|----------|--------------|---------|
| "Use Redis for session caching" | Do we have >10K concurrent users? | No — use an in-memory `Map` |
| "Deploy Kubernetes cluster" | Do we have >3 services to orchestrate? | No — use a single server with PM2 |
| "Implement event sourcing" | Do we need full audit trail and replay? | No — use a simple `events` table |

> [!IMPORTANT]
> The simplicity gate isn't about being anti-technology. It's about **matching complexity to requirements**. Redis is the right answer — when you actually need Redis.

---

### Anti-Abstraction Gate: "Are there 3+ concrete use cases?"

Every abstraction in the plan must justify itself with three real, current (not hypothetical future) use cases.

**Example:**

| Proposed Abstraction | Use Case 1 | Use Case 2 | Use Case 3 | Verdict |
|---------------------|-----------|-----------|-----------|---------|
| `StorageProvider` interface | S3 uploads | Local disk in dev | — | ❌ Fail — only 2 cases, use S3 directly |
| `NotificationChannel` interface | Email alerts | Slack integration | SMS verification | ✅ Pass — 3 concrete cases today |

---

### Integration-First Gate: "Are contracts defined and tested?"

Every external boundary in the plan must have a defined contract and a strategy for testing it with real services.

**Example:**

| Boundary | Contract Defined? | Test Strategy | Verdict |
|----------|------------------|---------------|---------|
| Payment API | OpenAPI spec from provider | Sandbox environment with test cards | ✅ Pass |
| User database | Schema migration files | Docker Postgres in CI | ✅ Pass |
| Email delivery | "It sends emails" | Mock the email service | ❌ Fail — no contract, no real test |

### When Gates Fail

A gate failure isn't a rejection — it's a request for justification. If your design genuinely needs the complexity, document it:

```markdown
## Complexity Tracking

### Redis for Session Storage
- **Gate failed:** Simplicity Gate
- **Justification:** Regulatory requirement for session persistence across 
  server restarts. In-memory Map would lose sessions on deployment.
- **Reviewed by:** [Architect name]
- **Date:** 2024-01-15
```

> [!NOTE]
> The goal isn't zero complexity — it's **justified complexity**. Every exception gets documented so future developers understand *why* the decision was made.

---

## Constitution Density by Project Risk

Not all projects need the same constitutional rigor. A weekend hackathon and a banking platform have different risk profiles.

| Risk Level | Articles | Example Articles | When to Use |
|-----------|---------|-----------------|-------------|
| ⭐ Beginner (4-5) | Core only | Library-First, Test-First, Minimal Structure, Anti-Abstraction | Personal projects, hackathons, MVPs |
| ⭐⭐ Intermediate (7-8) | Core + domain | + Error Handling, Data Management, Documentation, CLI Mandate | Team projects, internal tools, SaaS v1 |
| ⭐⭐⭐ Advanced (11+) | Core + domain + compliance | + Idempotency, Audit Logging, Tenant Isolation, Secret Rotation | Financial systems, healthcare, multi-tenant SaaS |

> [!TIP]
> **Key insight: More money at stake → more principles required.** A bug in a todo app wastes minutes. A bug in a payment system wastes dollars — or trust.

### Domain-Specific Constitutional Additions

| Domain | Additional Articles | Why |
|--------|-------------------|-----|
| **Financial Systems** | Idempotency, Integer Cents, Audit Logs | Double-charges destroy trust; rounding errors compound; regulators require trails |
| **Auth / Identity** | Fail-Closed, Tenant Isolation, Secret Rotation | Open-by-default is a breach; leaked secrets must expire; data must not leak across tenants |
| **Healthcare** | Data Encryption at Rest, Access Logging, Consent Tracking | HIPAA compliance; audit requirements; patient rights |
| **Real-time Systems** | Backpressure Handling, Graceful Degradation, Circuit Breakers | Overload cascades; partial failure must not become total failure |

---

## Writing Your Own Constitution

### Start Minimal, Grow With Risk

Your first constitution should have **4-5 articles**. Add articles only when you encounter the problem they solve — not before.

**Be specific and actionable:**

| ❌ Vague | ✅ Specific |
|---------|-----------|
| "Write good tests" | "Test coverage > 80%, integration tests for all API endpoints" |
| "Handle errors properly" | "All errors return `{code, message, details}` with HTTP-appropriate status" |
| "Keep it simple" | "No ORMs for MVP; raw SQL with parameterized queries" |
| "Document everything" | "Every public function has JSDoc; every API endpoint has OpenAPI spec" |

### Include Constraints (What NOT to Do)

Constraints are often more valuable than prescriptions. They close doors that AI would otherwise walk through.

**Example constraints:**
- "No ORMs for MVP" — forces understanding of your data layer
- "No microservices until >3 teams" — prevents premature distribution
- "No custom auth — use an established provider" — prevents security vulnerabilities
- "No GraphQL for internal APIs" — prevents unnecessary complexity

<details>
<summary><strong>📋 Beginner Constitution Template (5 Articles)</strong></summary>

```markdown
# Project Constitution

## Design Philosophies
- Simplicity > Cleverness
- Modularity > Monoliths

## Articles

### Article I: Test-First
All features require tests before implementation.
Coverage target: 80%. Integration tests for all API endpoints.

### Article II: Minimal Structure
Maximum 2 projects: `app` and `lib`. 
Any additional project requires documented justification.

### Article III: Anti-Abstraction
No abstraction without 3+ concrete current use cases.
Use frameworks directly. No wrapper classes.

### Article IV: Error Handling
All errors return structured JSON: `{code, message, details}`.
No raw string errors. No swallowed exceptions.

### Article V: CLI Access
All features must be testable via CLI.
JSON output for all commands.

## Phase -1 Gates
- [ ] Simplicity Gate: Can every component be simpler?
- [ ] Anti-Abstraction Gate: Does every abstraction have 3+ use cases?
```

</details>

<details>
<summary><strong>📋 Advanced Constitution Template (Financial SaaS, 12 Articles)</strong></summary>

```markdown
# Project Constitution — FinPay Platform

## Design Philosophies
- Modularity > Monoliths
- Observability > Opacity
- Simplicity > Cleverness
- Integration > Isolation

## Core Articles

### Article I: Library-First
All business logic lives in libraries. API layer is a thin adapter.

### Article II: CLI Interface Mandate
Every operation available via CLI with JSON output. 
Used for debugging, migration scripts, and automated testing.

### Article III: Test-First Imperative
Red-Green-Refactor. No exceptions. Coverage target: 90%.
Integration tests with real Postgres and real Stripe sandbox.

### Article IV: Data Management
All schema changes via versioned migrations (no manual DDL).
All monetary values stored as integer cents. No floating point.

### Article V: Error Handling
Structured errors: `{code, message, details, trace_id}`.
All errors logged with correlation ID. No swallowed exceptions.

### Article VI: Documentation
OpenAPI spec for all endpoints. Decision records for all 
architecture choices. Auto-generated from code annotations.

### Article VII: Minimal Structure
3 projects max: `api`, `core-lib`, `worker`. 
4th project requires architecture review.

### Article VIII: Anti-Abstraction
Direct framework usage. No wrappers. No "just in case" interfaces.

### Article IX: Integration-First Testing
Real Postgres in CI. Real Stripe sandbox. Real Redis.
Mocks allowed only for third-party rate-limited APIs.

## Domain Articles

### Article X: Idempotency
All payment operations use idempotency keys.
Retry-safe by design. Duplicate detection at API boundary.

### Article XI: Audit Logging
Every state change logged with: who, what, when, before, after.
Audit logs are append-only. Retention: 7 years.

### Article XII: Tenant Isolation
Row-level security on all tables. No cross-tenant data leakage.
Tenant context required for every database query.

## Phase -1 Gates
- [ ] Simplicity Gate: Can every component be simpler?
- [ ] Anti-Abstraction Gate: 3+ concrete use cases per abstraction?
- [ ] Integration-First Gate: Contracts defined and testable?
- [ ] Idempotency Gate: All mutations retry-safe?
- [ ] Security Gate: Fail-closed? Tenant-isolated? Secrets rotated?
```

</details>

---

## Constitutional Evolution

### Principles Are Immutable; Application Evolves

The 4 design philosophies never change. **Simplicity > Cleverness** doesn't have an expiration date. But *how* you apply simplicity evolves as your system grows:

- **Month 1:** Simplicity means a single Postgres database
- **Month 6:** Simplicity means read replicas (simpler than re-architecting queries)
- **Month 12:** Simplicity means a managed cache (simpler than optimizing every query)

### Amendment Process

When an article needs updating, follow a formal process:

| Step | Action | Purpose |
|------|--------|---------|
| 1 | Document the problem the current article can't handle | Evidence-based change |
| 2 | Propose the amendment with rationale | Justify the change |
| 3 | Review for backward compatibility | Don't break existing code |
| 4 | Date the amendment | Track evolution |

**Example amendment:**

```markdown
## Amendment: Article IX — Integration-First Testing
**Date:** 2024-06-15
**Rationale:** Third-party geocoding API has strict rate limits (100/day) 
that make integration testing impractical in CI.
**Amendment:** Mocks are permitted for rate-limited external APIs when:
  1. A contract test validates the mock against real API responses monthly
  2. The mock is auto-generated from the provider's OpenAPI spec
  3. Integration tests run in a nightly (non-CI) pipeline
**Backward compatibility:** All existing integration tests remain unchanged.
```

> [!NOTE]
> Dated amendments create a **learning history**. Six months from now, when someone asks "why do we mock the geocoding API?", the amendment tells the full story.

---

## Constitutional Enforcement Through Templates

A constitution that lives only in a document is a constitution that gets ignored. **Templates operationalize articles** by embedding them into the workflow.

### How Templates Enforce Articles

| Article | Template Enforcement |
|---------|---------------------|
| Test-First (III) | Task template requires test file to be listed before implementation file |
| Minimal Structure (VII) | Plan template has a "Project Justification" section for any project beyond 3 |
| Anti-Abstraction (VIII) | Plan template includes "Abstraction Justification" checklist |
| Integration-First (IX) | Task template requires "Test Strategy" field: `mock` / `integration` / `contract` |

### The Enforcement Loop

The constitution doesn't enforce itself once — it enforces itself at **every phase transition**:

1. **Constitution → Spec:** Spec authors know what's allowed
2. **Spec → Plan:** Plan must address every applicable article
3. **Plan → Gates:** Phase -1 gates validate the plan against articles
4. **Gates → Tasks:** Tasks inherit constraints from the approved plan
5. **Tasks → Implementation:** Code is generated within constitutional bounds
6. **Implementation → Validation:** Tests confirm constitutional compliance

> [!IMPORTANT]
> The feedback loop is the mechanism that turns principles into practice. Without it, your constitution is a wish list. With it, it's **law**.

---

## Key Takeaways

| Concept | Remember This |
|---------|--------------|
| **Purpose** | The constitution constrains AI — preventing silent architectural decisions |
| **Timing** | Write it FIRST — before any spec, plan, or code |
| **9 Articles** | Specific, enforceable rules covering libraries, testing, structure, and more |
| **4 Philosophies** | Immutable values: Modularity, Observability, Simplicity, Integration |
| **Phase -1 Gates** | Quality checks that run BEFORE implementation begins |
| **Density** | Match constitutional rigor to project risk (4-5 → 7-8 → 11+) |
| **Evolution** | Principles don't change; their application does. Amend formally. |
| **Enforcement** | Templates operationalize articles; the loop makes them real |

---

[← Previous: The 6 Phases](03-six-phases.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Artifacts & Patterns →](05-artifacts-and-patterns.md)
