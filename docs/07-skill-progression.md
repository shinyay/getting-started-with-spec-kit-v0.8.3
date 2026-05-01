# Chapter 7: SDD Skill Progression — From Beginner to Distributed Systems

> **How SDD skills deepen across 4 difficulty levels, with concrete examples**

Spec-Driven Development isn't a single skill — it's a spectrum. A beginner specifying "users must not vote on their own cards" and an expert specifying "saga step compensation must be idempotent with per-step keys" are both doing SDD. But the depth of what they specify, and the consequences of what they miss, are worlds apart. This chapter maps that progression across the workshop's 18 scenarios and shows exactly which skills unlock at each level.

[← Previous: Development Modes](06-development-modes.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Practicing SDD →](08-practicing-sdd.md)

---

## Table of Contents

- [The SDD Learning Path](#the-sdd-learning-path)
- [⭐ Beginner — Four Core Specification Skills](#-beginner--four-core-specification-skills)
- [⭐⭐ Intermediate — Server Contracts and Shared Conventions](#-intermediate--server-contracts-and-shared-conventions)
- [⭐⭐⭐ Intermediate-Advanced — Where Missing Specs Cause Real Damage](#-intermediate-advanced--where-missing-specs-cause-real-damage)
- [⭐⭐⭐⭐ Advanced — Distributed Systems](#-advanced--distributed-systems)
- [SDD Skill Growth Map](#sdd-skill-growth-map)
- [Recommended Progressions](#recommended-progressions)

---

## The SDD Learning Path

The 18 workshop scenarios are organized into 4 difficulty levels. Each level doesn't just add *more* features — it adds *more dimensions to what must be specified*. At ⭐, you spec behavior. At ⭐⭐⭐⭐, you spec failure.

The following table compares what changes across all four levels on 8 critical axes:

| Axis | ⭐ Beginner | ⭐⭐ Intermediate | ⭐⭐⭐ Inter-Advanced | ⭐⭐⭐⭐ Advanced |
|---|---|---|---|---|
| **Tech stack** | Pure frontend / single file | Node + Express + SQLite | + External services, auth | + Concurrency, real-time, pipelines |
| **Spec center** | One entity, one rule | API contracts, HTTP semantics | Cross-service invariants | Failure models, safety properties |
| **Testing** | Manual verification | HTTP status codes, JSON shape | Idempotency, dedup, isolation | Convergence proofs, SLO validation |
| **Constitution density** | 3–5 principles | 5–8 principles + shared baseline | 8–12 principles + domain safety | 12+ principles + failure axioms |
| **State complexity** | 3–5 states, linear | Multi-entity, relational | State machines + external deps | Sagas, CRDTs, distributed consensus |
| **Failure model** | None (happy path) | Input validation, error envelope | Partial failure, retry, dedup | Timeout ≠ failure, compensation |
| **Idempotency** | Not applicable | API-level (same input → same result) | Per-operation keys (Stripe) | Per-step keys in multi-step flows |
| **Aha moment** | "Can you vote on your own card?" | "301 vs 302 breaks analytics!" | "0.1 + 0.2 ≠ 0.3" | "Timeout ≠ Failure" |

> [!NOTE]
> Every level builds on the previous one. ⭐⭐ scenarios don't abandon the permission-thinking from ⭐ — they add API contract thinking *on top of it*. The skill stack is cumulative.

---

## ⭐ Beginner — Four Core Specification Skills

Beginner scenarios use no server and no database — pure frontend or single-file apps. The goal is to learn *the SDD workflow itself* before adding infrastructure complexity. Each scenario teaches one fundamental specification skill.

| Scenario | Skill | Core Question |
|---|---|---|
| [A — QuickRetro](../scenarios/A-quick-retro.md) | Permission specs | "Who can do what?" |
| [J — Pomodoro Timer](../scenarios/J-pomodoro-timer.md) | Behavior specs | "What happens when?" |
| [K — MarkdownPad](../scenarios/K-markdown-notes.md) | Output specs | "What should render?" |
| [L — RecipeBox](../scenarios/L-recipe-collection.md) | Calculation specs | "Is the math correct?" |

### Skill 1: Permission Specs — QuickRetro Voting Matrix

The simplest spec question — and the one vibe coding always gets wrong — is *"who can do what?"*. Scenario A forces this into the open with a voting permission matrix.

**The QuickRetro permission matrix:**

| Action | Card Author | Other Participant | Facilitator | Observer |
|---|---|---|---|---|
| Create card | ✅ | ✅ | ✅ | ❌ |
| Edit card text | ✅ Own only | ❌ | ✅ Any | ❌ |
| Delete card | ✅ Own only | ❌ | ✅ Any | ❌ |
| Vote on card | ❌ Own cards | ✅ | ✅ | ❌ |
| Reveal cards | ❌ | ❌ | ✅ | ❌ |
| Export results | ❌ | ❌ | ✅ | ✅ Read-only |

Without this matrix, AI will invent permission rules silently. The spec makes every cell a *conscious design decision*.

```javascript
// What the SPEC produces — explicit self-vote prevention
router.post('/cards/:id/vote', auth, async (req, res) => {
  const card = await db.get('SELECT author_id FROM cards WHERE id = ?', req.params.id);
  if (card.author_id === req.user.id) {
    return res.status(403).json({ error: 'Cannot vote on own card' });
  }
  // ...
});
```

### Skill 2: Behavior Specs — Pomodoro State Machine

Scenario J teaches that behavior is best specified as a **state machine** — not as a list of features, but as states and transitions. The Pomodoro timer has 5 states with explicit transition rules.

The following state diagram shows the complete Pomodoro timer lifecycle with all valid transitions between states:

```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> Running : start()
    Running --> Paused : pause()
    Paused --> Running : resume()
    Running --> ShortBreak : timer reaches 0
    Running --> Idle : cancel()
    Paused --> Idle : cancel()
    ShortBreak --> Running : start()
    ShortBreak --> LongBreak : every 4th cycle
    LongBreak --> Idle : break ends
    LongBreak --> Running : skip break
```

> [!TIP]
> When specifying state machines, always answer three questions: (1) What are the **valid states**? (2) What **triggers** each transition? (3) What happens to **in-flight data** during a transition? For Pomodoro: if the user pauses at 12:47, should elapsed time catch up when they resume, or freeze?

**Catch-up logic** is the hidden spec decision here. The spec must state: *"When resuming from Paused, remaining time continues from the paused value — elapsed wall-clock time during pause is discarded."* Without this, AI might implement catch-up (subtracting pause duration from remaining time), which would produce confusing behavior.

### Skill 3: Output Specs — MarkdownPad Whitelist

Scenario K teaches the principle of specifying *what TO render* rather than *what NOT to render*. This is a security pattern: a whitelist is always safer than a blocklist because new attack vectors can't bypass a whitelist.

**What MarkdownPad renders (whitelist):**
- Headings (`#` through `###`)
- Bold, italic, inline code
- Unordered and ordered lists
- Links (with `rel="noopener noreferrer"`)
- Fenced code blocks with syntax highlighting

**What MarkdownPad does NOT render:**
- Raw HTML tags (stripped entirely)
- `<script>`, `<iframe>`, `<object>`, `<embed>` (XSS vectors)
- `javascript:` URLs (sanitized to `#`)
- Images from external domains (CSP violation)

> [!WARNING]
> A blocklist approach ("don't render `<script>` tags") is fragile. Attackers use encoding tricks (`<scr<script>ipt>`), case variations (`<ScRiPt>`), and novel vectors. A whitelist approach ("only render these 8 Markdown constructs") is immune to unknown attack vectors. Always specify output as a whitelist.

### Skill 4: Calculation Specs — RecipeBox Fraction Arithmetic

Scenario L teaches that *"the computer will do the math"* is not a spec. You must specify **how** calculations are performed — particularly for fractions and money.

The core insight is **integer representation**: store `¾ cup` as `{ numerator: 3, denominator: 4, unit: "cup" }` and scale with integer multiplication. The `parseCents` concept from [MoneyTrail (⭐⭐)](../scenarios/O-csv-importer.md) applies here: represent all quantities as integers to avoid floating-point drift.

```
Recipe serves 4, user wants 6 servings:
  ¾ cup × (6/4) = ¾ × 3/2 = 9/8 = 1⅛ cups  ← integer arithmetic, exact
  0.75 × 1.5 = 1.125                          ← floating point, also exact here
  But: ⅓ × 3 = 1.0  vs  0.333... × 3 = 0.999...  ← floating point FAILS
```

### Common Beginner Pitfalls

1. **Specifying features instead of rules** — "The app has voting" vs. "Users MUST NOT vote on their own cards"
2. **Forgetting the negative case** — Specifying what happens on success but not on invalid input
3. **Implicit state** — Not defining what state the app starts in, or what happens when state is lost
4. **Assuming AI knows your domain** — "Standard retrospective rules" means nothing to an AI; spell out every rule

<details>
<summary><strong>💡 Beginner "Aha Moment": "Can you vote on your own card?"</strong></summary>

This is the canonical SDD moment. You prompt AI with *"Build a retrospective board with voting"* and it generates a complete app. But did it allow self-voting? Did it limit votes per person? Did it prevent voting before the reveal phase?

Nobody knows — because nobody specified it. The AI made three business decisions silently, and any of them could be wrong for your team's context.

**The lesson:** Every question the AI answers silently is a spec you didn't write. At ⭐ level, these are permission questions. At ⭐⭐⭐⭐, they become failure-mode questions — and the consequences are orders of magnitude higher.

</details>

---

## ⭐⭐ Intermediate — Server Contracts and Shared Conventions

Intermediate scenarios add a real server (Node.js + Express + SQLite). The fundamental shift: you're now specifying **contracts that clients depend on**. A frontend team, a mobile app, or a third-party integration will build against your API. If the contract is ambiguous, they break.

### The Shared Baseline Contract

All ⭐⭐ scenarios share a common set of conventions so you focus on the SDD lesson, not boilerplate. These conventions are specified once in the [constitution](../WORKSHOP.md) and inherited by every scenario:

| Convention | Specification | Why It Matters |
|---|---|---|
| **Error envelope** | `{ "error": { "code": "SLUG", "message": "..." } }` | Clients parse errors programmatically, not by string matching |
| **Cursor pagination** | `?cursor=<opaque>&limit=N` → `{ data: [], next_cursor }` | Offset pagination breaks on insert; cursor is stable |
| **Timestamps** | ISO 8601 with UTC timezone (`2025-01-15T09:30:00Z`) | No timezone ambiguity between server and client |
| **Database** | SQLite with WAL mode, `INTEGER` for booleans | Zero-config, single-file, deterministic in tests |

> [!IMPORTANT]
> The shared baseline is itself a specification skill. At ⭐⭐ level, you learn that many API conventions should be decided *once* in the constitution and never revisited per-endpoint. This is **constitution-level DRY** — don't repeat design decisions.

### CLI Output Contracts — Scenario H: Log Analysis CLI

[Scenario H](../scenarios/H-cross-platform-cli.md) teaches that CLI output IS the contract. When your tool's output is piped to `grep`, `awk`, or another program, every byte matters.

**The output contract specifies:**
- **stdout** = parseable data (JSON lines or structured text)
- **stderr** = human-readable diagnostics, progress, errors
- **Exit codes**: `0` = success, `1` = usage error, `2` = runtime error, `3` = partial success
- **`--json` flag**: switches stdout to JSON Lines format for machine consumption

```bash
# Human mode (default) — stderr shows progress, stdout shows results
$ logparse analyze ./logs/ 2>/dev/null
WARN  2025-01-15T09:30:00Z  Memory threshold exceeded (92%)
ERROR 2025-01-15T09:31:15Z  Connection timeout to db-primary

# Machine mode — pure JSON on stdout, safe for piping
$ logparse analyze ./logs/ --json | jq '.level'
"WARN"
"ERROR"
```

### API Contract Design — Scenario M: ShortLink

[Scenario M](../scenarios/M-url-shortener.md) looks simple — "make a URL shortener." But the spec reveals 4 hidden contract decisions:

**301 vs 302 redirects:** A `301 Moved Permanently` tells browsers and CDNs to cache the redirect forever. A `302 Found` forces re-evaluation on every visit. If you use `301` and later want to change the destination, cached clients will never see the update. If you use `302`, your analytics are accurate but every click hits your server.

**Idempotent creation:** `POST /shorten` with the same URL twice — should it return the existing short code or create a new one? The spec must choose.

**Deletion semantics:** Deleting a short link — should the slug return `404` or `410 Gone`? A `410` tells search engines to de-index permanently.

**Error format split:** Validation errors (`400`) use a different shape than conflict errors (`409`):
```json
// 400 — field-level errors
{ "error": { "code": "VALIDATION_FAILED", "fields": { "url": "Invalid URL format" } } }

// 409 — resource conflict
{ "error": { "code": "SLUG_TAKEN", "message": "Slug 'abc' already exists" } }
```

### Ordering Algorithms — Scenario N: KanbanFlow

[Scenario N](../scenarios/N-kanban-board.md) teaches that card ordering is an invisible spec problem. If you use integer positions (`1, 2, 3`), moving a card requires renumbering everything after it — an O(n) write operation that causes conflicts in concurrent use.

**Fractional indexing** solves this: positions are strings that sort lexicographically. Moving card B between A and C computes a midpoint without touching A or C:

| Card | Before Move | After (B moved between D and E) |
|---|---|---|
| A | `"a"` | `"a"` |
| B | `"b"` | `"dV"` ← midpoint of d and e |
| C | `"c"` | `"c"` |
| D | `"d"` | `"d"` |
| E | `"e"` | `"e"` |

The API is intent-based: `PATCH /cards/:id/move { after: "card-d-id" }` — not position-based.

### Data Validation Pipelines — Scenario O: MoneyTrail

[Scenario O](../scenarios/O-csv-importer.md) teaches the `parseCents` pattern and the **row verdict** system. Every imported CSV row receives one of four verdicts:

- **success** — row parsed and imported correctly
- **warning** — row imported but with data quality concerns (e.g., future-dated transaction)
- **error** — row rejected, reason recorded, other rows continue
- **skipped** — row is a duplicate (idempotent re-import)

The `parseCents` function converts `"$1,234.56"` → `123456` (integer cents) at the boundary. All internal calculations use integer arithmetic. Display formatting happens only at output.

<details>
<summary><strong>💡 Intermediate "Aha Moment": "301 vs 302 breaks your analytics!"</strong></summary>

A workshop participant implemented their URL shortener with `301 Moved Permanently` because "it's faster — the browser caches it." Three days later, they changed a destination URL. Users who had visited the old link still went to the old destination — their browsers had cached the `301` and never asked the server again.

The fix was in the spec: *"Short links MUST use 302 Found redirects to preserve click analytics and allow destination changes."* This is a one-line specification decision with permanent architectural consequences. No amount of debugging the code would have revealed the problem — it was a *spec* bug, not a *code* bug.

This is the ⭐⭐ lesson: API contracts have consequences that outlive your code.

</details>

---

## ⭐⭐⭐ Intermediate-Advanced — Where Missing Specs Cause Real Damage

At ⭐⭐⭐, the stakes change. You're no longer specifying conveniences — you're specifying **invariants that prevent real-world harm**. Double billing. Data leaks. Offline data loss. Each scenario is a case study in what goes wrong when a critical spec is missing.

### Case Study 1: Double Billing — Scenario D (Stripe Subscriptions)

[Scenario D](../scenarios/D-stripe-subscriptions.md) teaches the "money must be exact" constraint. Three spec decisions prevent double billing:

1. **Integer cents:** All monetary values are stored as integers (`$12.99` → `1299`). The constitution states: *"No floating-point arithmetic for monetary values. All money represented as integer cents."*
2. **Idempotency keys:** Every charge request includes a unique key. Retrying the same charge with the same key is a no-op. The spec defines key format: `idem_{userId}_{invoiceId}_{timestamp}`.
3. **Webhook deduplication:** Stripe may deliver the same webhook event multiple times. The spec requires storing processed event IDs and skipping duplicates.

### Case Study 2: Cross-Tenant Data Leak — Scenario C (OIDC SSO + RBAC)

[Scenario C](../scenarios/C-oidc-sso-rbac.md) teaches **fail-closed** security: if the tenant context is missing or ambiguous, deny access — never fall through to a default tenant.

The spec requires: *"Every database query MUST include a `tenant_id` filter. Queries without tenant scoping MUST be rejected at the ORM layer, not the application layer."*

### Case Study 3: Offline Data Loss — Scenario B (Field Inspection PWA)

[Scenario B](../scenarios/B-field-inspection-pwa.md) teaches sync specification. When a field inspector fills out a form offline and syncs later, what happens if someone else edited the same record? The spec must define a conflict resolution strategy:

- **Last-write-wins** (simple but lossy)
- **Field-level merge** (complex but preserves both changes)
- **Conflict queue** (user resolves manually)

### Case Study 4: API Shutdown — Scenario I (API Versioning v1→v2)

[Scenario I](../scenarios/I-api-versioning-migration.md) teaches deprecation governance. When 200 consumers depend on v1, you can't just delete endpoints. The spec defines:

- **Deprecation timeline:** v1 endpoints return `Deprecation: true` header for 90 days before removal
- **Shim layer:** v2 internally translates v1 requests, so both versions share one implementation
- **Sunset header:** `Sunset: 2025-06-01T00:00:00Z` gives clients a machine-readable deadline

### Case Study 5: Infrastructure Drift — Scenario G (Terraform + GitHub Actions)

[Scenario G](../scenarios/G-terraform-github-actions.md) teaches that infrastructure IS the spec. The constitution defines:

- **Drift detection:** Scheduled `terraform plan` runs detect manual changes to cloud resources
- **Blast radius limits:** No single PR may modify more than 3 resource types without explicit approval
- **Governance gates:** `terraform apply` requires plan approval from a second engineer

### Constitution Density Growth

At ⭐ level, a constitution has 3–5 broad principles. At ⭐⭐⭐, the constitution grows to 8–12 principles that include domain-specific safety constraints:

| Level | Example Principles | Count |
|---|---|---|
| ⭐ | "Mobile-first," "No external services," "Accessible" | 3–5 |
| ⭐⭐ | + "Error envelope format," "Cursor pagination," "ISO 8601" | 5–8 |
| ⭐⭐⭐ | + "Integer cents," "Fail-closed auth," "Idempotency keys," "Tenant isolation" | 8–12 |
| ⭐⭐⭐⭐ | + "Failure model required," "Safety invariants," "SLO targets," "Compensation semantics" | 12+ |

> [!WARNING]
> Constitution density isn't about adding words — it's about adding **constraints that prevent damage**. Each ⭐⭐⭐ principle exists because someone, somewhere, shipped a production bug that the principle would have prevented. `"Integer cents"` exists because `0.1 + 0.2 ≠ 0.3` in IEEE 754 floating point.

---

## ⭐⭐⭐⭐ Advanced — Distributed Systems

Advanced scenarios push SDD to its limits. The spec must define what happens when things go wrong — because in distributed systems, **things always go wrong**. Networks partition, services crash, messages arrive out of order, and timeouts don't mean failure.

### The Advanced Baseline

All ⭐⭐⭐⭐ scenarios share these requirements (see the [Workshop Guide](../WORKSHOP.md)):

| Requirement | What You Specify | Why |
|---|---|---|
| **Failure model** | What failures are possible, how each is detected, how each is handled | Distributed systems fail partially — you must spec each failure mode |
| **Safety invariants** | Things that must NEVER happen, regardless of failure | These are your non-negotiable correctness properties |
| **Liveness goals** | Things that must EVENTUALLY happen | These are your progress guarantees (with bounded time) |
| **Observability** | What metrics, traces, and logs are emitted | You can't debug distributed systems without telemetry |
| **Idempotency** | Every operation must be safe to retry | Network retries are inevitable; duplicate execution must be harmless |

### Safety Invariants — "Things That Must NEVER Happen"

Safety invariants are the most critical specifications at the ⭐⭐⭐⭐ level. They are **negative properties** — they specify what the system must prevent, not what it must do:

- **Scenario E (Whiteboard):** *"No user shall see another user's cursor position from a different document session."* Cross-document state leakage violates isolation.
- **Scenario F (Pipeline):** *"No event shall be silently dropped. Every event must be either processed, dead-lettered, or explicitly rejected with a reason."*
- **Scenario P (OrderFlow):** *"A customer must never be charged without a corresponding order record. Payment without order is the critical safety violation."*
- **Scenario R (FlagShip):** *"A feature flag evaluation must never block the request path. If the flag service is unavailable, the default value is returned within 50ms."*

### Liveness Goals — "Things That Must EVENTUALLY Happen"

Where safety says "never," liveness says "eventually." Liveness properties guarantee that the system makes progress:

- **Scenario E:** *"All connected clients must converge to the same document state within 2 seconds of the last edit."*
- **Scenario F:** *"Every ingested event must reach its final state (processed or dead-lettered) within 30 seconds."*
- **Scenario P:** *"A timed-out saga must reach a terminal state (completed or fully compensated) within 5 minutes."*

The following diagram shows how safety invariants and liveness goals work together to define system correctness in distributed scenarios:

```mermaid
graph TD
    SPEC["📋 System Specification"]
    SPEC --> SAFETY["🛡️ Safety Invariants<br/>(must NEVER happen)"]
    SPEC --> LIVENESS["⚡ Liveness Goals<br/>(must EVENTUALLY happen)"]
    SAFETY --> S1["No charge without order"]
    SAFETY --> S2["No silent event drops"]
    SAFETY --> S3["No cross-session leaks"]
    LIVENESS --> L1["Clients converge ≤ 2s"]
    LIVENESS --> L2["Events finalize ≤ 30s"]
    LIVENESS --> L3["Sagas terminate ≤ 5min"]
    S1 -.->|"tension"| L3
    S2 -.->|"tension"| L2
```

> [!NOTE]
> Safety and liveness are often in tension. Stronger safety (more checks, more locks) can slow liveness (longer convergence). The spec must define **both** and acknowledge the trade-off. For example, Scenario P's saga may take longer to complete (liveness) because it must verify payment-order consistency (safety) at every step.

### Scenario Highlights

**Scenario E — Collaborative Whiteboard:** The spec's core decision is the **consistency model**. Operational Transform (OT) guarantees total ordering but requires a central server. CRDTs allow peer-to-peer convergence but have higher storage overhead. The spec must choose one and define the convergence guarantee.

**Scenario F — Event Ingestion Pipeline:** The spec defines concrete **SLOs** — not vague "high throughput" but `"≥10,000 events/second at p99 latency ≤ 200ms"`. Schema evolution rules specify that new fields are always optional, removed fields enter a 90-day deprecation window, and field type changes are prohibited.

**Scenario P — OrderFlow Saga:** The spec defines **compensation semantics** for each saga step. If payment succeeds but inventory reservation fails, the compensation is "refund payment." If inventory is reserved but shipping fails, the compensation is "release inventory, then refund payment" — in reverse order.

**Scenario Q — PlugKit Runtime:** The spec IS the product — external developers build against it. The spec defines the **sandbox boundary**: what APIs plugins can call, what resources they can access, maximum execution time (5s), and memory limits (128MB).

**Scenario R — FlagShip Experimentation:** The spec defines **deterministic bucketing** (`hash(userId + flagKey) % 10000`) so the same user always sees the same variant. It also specifies **SRM detection** (Sample Ratio Mismatch) — if the observed traffic split deviates from the expected split by >2σ, the experiment is automatically flagged as invalid.

<details>
<summary><strong>💡 Advanced "Aha Moment": "Timeout ≠ Failure"</strong></summary>

In Scenario P (OrderFlow Saga), a workshop participant wrote this spec: *"If the payment service times out, cancel the order."*

The facilitator asked: *"What if the payment actually succeeded, but the response was slow?"*

The participant had equated timeout with failure. But in distributed systems, a timeout means **unknown** — the operation may have succeeded, failed, or still be in progress. The corrected spec reads:

*"If the payment service times out, the saga enters a `PAYMENT_UNCERTAIN` state. The reconciliation worker queries the payment service for the transaction status. If confirmed, continue. If not found, retry with the same idempotency key. If the payment service is unreachable after 3 retries, escalate to manual review — do NOT automatically cancel."*

This is the ⭐⭐⭐⭐ lesson: in distributed systems, the spec must handle *three* outcomes for every operation — success, failure, and **unknown**.

</details>

---

## SDD Skill Growth Map

SDD skills grow along 5 axes. Each axis starts simple at ⭐ and reaches full complexity at ⭐⭐⭐⭐. The following table maps each axis across all four levels:

| Axis | ⭐ Beginner | ⭐⭐ Intermediate | ⭐⭐⭐ Inter-Advanced | ⭐⭐⭐⭐ Advanced |
|---|---|---|---|---|
| **State machines** | 5 states, linear transitions (Pomodoro) | Multi-entity with relations (Kanban columns + cards) | Webhook-driven state (Stripe subscription lifecycle) | Saga + compensation chains, CRDT convergence |
| **Permissions** | Boolean allow/deny matrix (QuickRetro) | Role-based API auth | RBAC + tenant isolation, fail-closed (OIDC) | Capability-based sandboxing (PlugKit) |
| **Idempotency** | Not applicable | API-level: same request → same response | Per-operation keys: `idem_{user}_{invoice}` | Per-step keys in multi-step sagas |
| **Consistency** | `localStorage` (single user) | Single SQLite DB (single server) | Eventual consistency with dedup (webhooks) | CRDT convergence, causal ordering |
| **Constitution** | Generic: "mobile-first, accessible" | + Shared baseline conventions | + Domain safety: "integer cents," "fail-closed" | + Failure axioms: "timeout ≠ failure," "compensate in reverse" |

The following diagram shows how the 5 skill axes progress through difficulty levels, with each level building on the foundation of the previous:

```mermaid
graph LR
    subgraph BEG["⭐ Beginner"]
        B1["Boolean Permissions"]
        B2["Linear States"]
        B3["localStorage"]
    end
    subgraph INT["⭐⭐ Intermediate"]
        I1["Role-based Auth"]
        I2["Multi-entity Relations"]
        I3["Single DB + API"]
    end
    subgraph ADV["⭐⭐⭐ Inter-Advanced"]
        A1["RBAC + Tenants"]
        A2["Webhook State Machines"]
        A3["Dedup + Idempotency"]
    end
    subgraph EXP["⭐⭐⭐⭐ Advanced"]
        E1["Capability Sandbox"]
        E2["Saga Compensation"]
        E3["CRDT Convergence"]
    end
    B1 --> I1 --> A1 --> E1
    B2 --> I2 --> A2 --> E2
    B3 --> I3 --> A3 --> E3
```

### How to Read the Growth Map

- **Horizontal:** Each row is a skill axis. Read left-to-right to see how that skill deepens.
- **Vertical:** Each column is a difficulty level. Read top-to-bottom to see all skills expected at that level.
- **Diagonal:** The fastest learners often jump diagonally — mastering one axis at a higher level (e.g., state machines at ⭐⭐⭐) while other axes remain at a lower level. This is fine. The growth map is a compass, not a gate.

> [!TIP]
> Use the growth map to identify your **weakest axis**. If you're comfortable with state machines but have never thought about idempotency, choose a scenario that stretches that specific axis. Scenario D (Stripe) is excellent for idempotency. Scenario E (Whiteboard) is excellent for consistency models.

---

## Recommended Progressions

Choose a path based on your available time. Each path is designed to build skills in the most effective order — each scenario's lessons prepare you for the next.

| Time | Path | What You Learn |
|---|---|---|
| **90 minutes** | **A** (QuickRetro) | The full SDD workflow: constitution → specify → clarify → plan → tasks → implement |
| **Half day** | **A** → **M** (ShortLink) | + API contracts, HTTP semantics, shared conventions |
| **Full day** | **A** → **J** or **K** → **M** → **N** → pick one ⭐⭐⭐ | + State machines or output specs, then ordering + one advanced case study |
| **Advanced track** | **M** → **D** → **P** → **R** | API contracts → money correctness → saga compensation → statistical correctness |

### Detailed Path Descriptions

**90 minutes — "First taste of SDD":**
Scenario A (QuickRetro) is the safest starting point. Simplest domain, fewest moving parts, but teaches the complete 6-phase lifecycle. You'll experience the "Can you vote on your own card?" aha moment firsthand.

**Half day — "Add a real server":**
After A, Scenario M (ShortLink) introduces the shared baseline contract (error envelope, cursor pagination, ISO 8601). The jump from "frontend-only" to "API + database" is where most developers first see why API contracts matter — because `301 vs 302` is invisible until it breaks.

**Full day — "Breadth across skill axes":**
Add Scenario J (state machines) or K (output specs) to cover a second beginner skill, then M and N (fractional indexing). Finish with one ⭐⭐⭐ scenario — D (Stripe) if you want money correctness, B (Field Inspection) if you want offline sync, or I (API Versioning) if you want backward compatibility.

**Advanced track — "The money → saga → stats pipeline":**
This path focuses on the hardest SDD problems. M establishes API contract skills. D adds money correctness and idempotency. P extends idempotency to multi-step distributed workflows. R caps it with statistical correctness — where "correct" means *"within the expected distribution."* This path is ideal for backend engineers working on payment, workflow, or experimentation systems.

> [!IMPORTANT]
> Every path starts at ⭐ or ⭐⭐ — even the advanced track. This is intentional. The SDD fundamentals (constitution, clarify phase, permission matrix) are the foundation that advanced skills build on. Skipping them is like skipping scales before playing a concerto.

---

[← Previous: Development Modes](06-development-modes.md) | [Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: Practicing SDD →](08-practicing-sdd.md)
