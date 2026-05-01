# Chapter 1: Why Spec-Driven Development?

> **The problem that SDD solves — and why it matters now more than ever**

Something paradoxical happened when AI learned to write code. We didn't get *faster* at building software — we got faster at building the *wrong* software. The bottleneck shifted, and most of us didn't notice. This chapter explains what changed, why it matters, and why Spec-Driven Development is the answer.

---

## Table of Contents

- [The AI Coding Paradox](#the-ai-coding-paradox)
- [What Is Vibe Coding?](#what-is-vibe-coding)
- [The 4 Failure Patterns](#the-4-failure-patterns)
  - [Pattern 1: AI Decides Business Rules Without Asking](#pattern-1-ai-decides-business-rules-without-asking)
  - [Pattern 2: Edge Cases Become Production Bugs](#pattern-2-edge-cases-become-production-bugs)
  - [Pattern 3: Over-Engineered Tech Stack](#pattern-3-over-engineered-tech-stack)
  - [Pattern 4: Intent Buried in Code — Unmaintainable](#pattern-4-intent-buried-in-code--unmaintainable)
- [Why SDD Matters NOW — The 3 Trends](#why-sdd-matters-now--the-3-trends)
- [Vibe Coding vs SDD — Comprehensive Comparison](#vibe-coding-vs-sdd--comprehensive-comparison)
- [Who Should Use SDD?](#who-should-use-sdd)
- [Chapter Summary](#chapter-summary)

---

## The AI Coding Paradox

For decades, the hardest part of software development was *writing the code*. You needed to know syntax, data structures, algorithms, framework APIs, and a hundred other things just to turn an idea into a working program. AI changed that overnight.

Today, you can describe what you want in plain English and receive working code in seconds. GitHub Copilot, ChatGPT, and other AI coding assistants have made code generation almost trivially easy. The bottleneck has shifted — **from "writing code" to "defining what to build."**

But here's the paradox: most developers haven't updated their workflow to match. They still start by writing (or prompting for) code. They skip the most critical step — *specifying what they actually want* — and jump straight into generation. The result is a new kind of failure mode that feels like productivity but isn't.

> [!WARNING]
> AI didn't eliminate the hard part of software development. It *moved* it. If you don't adapt your workflow, you'll produce buggy software faster than ever before.

This is what we call **false productivity**. Vibe coding feels fast because code appears instantly. But that speed is an illusion. The design decisions that used to happen in your head — as you wrote each line of code — now happen inside the AI, silently. You get working code that **encodes assumptions you never reviewed**. Those assumptions become bugs, architectural debt, and maintenance nightmares.

The following diagram illustrates how the bottleneck has shifted from code writing to intent definition:

```mermaid
graph LR
    subgraph BEFORE["Before AI"]
        B1["💡 Idea"] --> B2["🧠 Design"]
        B2 --> B3["⌨️ Write Code<br/>(BOTTLENECK)"]
        B3 --> B4["🧪 Test"]
    end
    subgraph AFTER["After AI"]
        A1["💡 Idea"] --> A2["🤖 Prompt AI"]
        A2 --> A3["📦 Instant Code"]
        A3 --> A4["❓ What did<br/>AI decide?<br/>(BOTTLENECK)"]
    end
```

The bottleneck didn't disappear. It migrated upstream — to the place where intent lives.

---

## What Is Vibe Coding?

**Vibe coding** is the practice of prompting an AI with vague, high-level instructions and accepting whatever it produces — without a specification, without explicit requirements, and without reviewing the decisions the AI made on your behalf.

It looks like this:

> **You:** "Build me a team retrospective board with voting."
>
> **AI:** *Generates 2,400 lines of code across 18 files — a full Express.js backend, React frontend, PostgreSQL schema, WebSocket real-time updates, JWT authentication, and a voting system.*

The code works. The app loads. You can create cards and vote on them. It *feels* like you just saved three days of work.

But buried inside those 2,400 lines are **dozens of decisions you never made**:

| Decision | What AI Chose | Did You Review It? |
|----------|--------------|-------------------|
| Can users vote on their own cards? | Yes | ❌ |
| Is voting anonymous? | No | ❌ |
| Can a user vote more than once per card? | No (1 vote limit) | ❌ |
| What happens when voting time expires? | Nothing — no timer exists | ❌ |
| How are cards sorted? | By creation date | ❌ |
| What's the max card length? | 500 characters | ❌ |
| Can you edit a card after someone voted on it? | Yes | ❌ |
| Are deleted cards soft-deleted or hard-deleted? | Hard-deleted | ❌ |

> [!IMPORTANT]
> None of these decisions are *wrong*. Every single one is reasonable. The problem is that **you didn't make them** — and you don't know they were made until something breaks in production.

This is the **illusion of productivity**. The real measure of productivity isn't "how fast did code appear?" — it's "how closely does the code match what I actually need?" Vibe coding optimizes for speed of generation. SDD optimizes for **correctness of intent**.

---

## The 4 Failure Patterns

Vibe coding doesn't produce random failures. It produces **predictable categories** of failure. Understanding these patterns is the first step toward preventing them.

### Pattern 1: AI Decides Business Rules Without Asking

This is the most dangerous pattern because it's invisible. The code works. The tests pass (if there are tests). The bug only surfaces when a stakeholder says, "Wait — users shouldn't be able to vote on their own cards."

Consider this prompt:

> "Build a team retrospective board where team members can add cards and vote on them."

The AI must decide: **Can you vote on your own card?** There's no "correct" default. Both answers are valid business rules — but they create fundamentally different products.

**Version A — Self-voting allowed (AI's silent choice):**

```javascript
// AI decided: users CAN vote on their own cards
router.post('/cards/:id/vote', auth, async (req, res) => {
  const existing = await db.get(
    'SELECT id FROM votes WHERE card_id = ? AND user_id = ?',
    [req.params.id, req.user.id]
  );
  if (existing) {
    return res.status(409).json({ error: 'Already voted' });
  }
  await db.run(
    'INSERT INTO votes (card_id, user_id) VALUES (?, ?)',
    [req.params.id, req.user.id]
  );
  res.json({ success: true });
});
```

**Version B — Self-voting prevented:**

```javascript
// Spec says: "Users MUST NOT vote on cards they authored"
router.post('/cards/:id/vote', auth, async (req, res) => {
  const card = await db.get('SELECT author_id FROM cards WHERE id = ?', [req.params.id]);
  if (card.author_id === req.user.id) {
    return res.status(403).json({ error: 'Cannot vote on your own card' });
  }
  const existing = await db.get(
    'SELECT id FROM votes WHERE card_id = ? AND user_id = ?',
    [req.params.id, req.user.id]
  );
  if (existing) {
    return res.status(409).json({ error: 'Already voted' });
  }
  await db.run(
    'INSERT INTO votes (card_id, user_id) VALUES (?, ?)',
    [req.params.id, req.user.id]
  );
  res.json({ success: true });
});
```

Both versions compile. Both pass basic tests. But they encode **completely different business intent**.

<details>
<summary><strong>🔍 Full permission matrix — ALL the silent decisions AI makes</strong></summary>

Here's the complete set of permissions the AI must decide for just the voting feature alone:

| Permission | Option A | Option B | Option C |
|-----------|----------|----------|----------|
| Self-voting | ✅ Allowed | ❌ Blocked | ⚠️ Allowed but flagged |
| Vote visibility | 👤 Public (names shown) | 🕶️ Anonymous | 🔒 Visible to facilitator only |
| Vote limit per card | 1 vote | 3 votes (dot voting) | Unlimited |
| Vote change | 🔄 Can change vote | 🔒 Vote is final | ⏰ Can change within 5 min |
| Voting window | ♾️ Always open | ⏱️ Time-boxed | 🚪 Facilitator controls |
| Vote on edited card | ✅ Votes preserved | 🗑️ Votes reset on edit | ⚠️ Voters notified |
| Deleted card votes | 🗑️ Cascade delete | 📦 Archive with votes | ❌ Block deletion if voted |

That's **7 decisions × 3 options = 2,187 possible combinations** for a single feature. The AI picks one combination silently. Without a spec, you'll discover the wrong choice in production.

</details>

> [!NOTE]
> This isn't an AI quality problem. Even the best AI cannot read your mind. The issue is that **business rules require human decisions**, and vibe coding skips that step entirely.

---

### Pattern 2: Edge Cases Become Production Bugs

AI generates code that works for the "happy path." Edge cases — the boundaries, the unusual inputs, the race conditions — are where vibe-coded software breaks.

**Example 1: Floating-point money**

A billing system needs to calculate totals. The AI writes:

```javascript
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price * item.quantity, 0);
}

// Looks correct, but:
console.log(0.1 + 0.2);          // 0.30000000000000004
console.log(1.005 * 100);        // 100.49999999999999
console.log(Math.round(1.005 * 100)); // 100, not 101!
```

The `parseCents()` problem is a classic trap:

```javascript
// AI-generated: naive cent conversion
function parseCents(dollarString) {
  return Math.round(parseFloat(dollarString) * 100);
}

parseCents('1.005');  // Returns 100, should be 101
parseCents('19.99');  // Returns 1999 — correct (by luck)
parseCents('0.1');    // Returns 10 — correct (by luck)
parseCents('0.015');  // Returns 1, should be 2
```

An SDD spec would state: *"All monetary values MUST be stored and calculated as integer cents. Conversion from decimal strings MUST use banker's rounding (round half to even)."*

**Example 2: State machine gaps**

A Pomodoro timer app has three states: `working`, `break`, and `paused`. The AI generates transitions for the obvious cases but leaves gaps:

```javascript
// AI-generated state machine (incomplete)
function transition(currentState, action) {
  if (currentState === 'working' && action === 'complete') return 'break';
  if (currentState === 'working' && action === 'pause') return 'paused';
  if (currentState === 'paused' && action === 'resume') return 'working';
  if (currentState === 'break' && action === 'complete') return 'working';
  // What happens if you try to pause during a break?
  // What happens if you try to resume when not paused?
  // What happens if the timer expires while paused?
  return currentState; // Silent no-op — the worst kind of bug
}
```

> [!WARNING]
> The silent `return currentState` fallback means invalid transitions don't error — they silently do nothing. Users click "pause" during a break and nothing happens. No error message. No feedback. Just confusion.

An SDD spec would define a complete state transition table, making every edge case explicit:

| Current State | Action | Next State | Notes |
|--------------|--------|------------|-------|
| `working` | `complete` | `break` | Timer reaches zero |
| `working` | `pause` | `paused` | Manual pause |
| `paused` | `resume` | `working` | Resume from where paused |
| `break` | `complete` | `working` | Break timer reaches zero |
| `break` | `pause` | ❌ ERROR | Breaks cannot be paused |
| `paused` | `complete` | ❌ ERROR | Cannot complete while paused |

---

### Pattern 3: Over-Engineered Tech Stack

AI coding assistants have a bias toward complexity. They've been trained on millions of repositories, and the most popular ones use sophisticated architectures. When you ask AI for a TODO app, you might get:

```
📁 todo-app/
├── docker-compose.yml          # Docker orchestration
├── k8s/                        # Kubernetes manifests
│   ├── deployment.yaml
│   ├── service.yaml
│   └── ingress.yaml
├── services/
│   ├── api-gateway/            # GraphQL API gateway
│   ├── todo-service/           # CRUD microservice
│   ├── auth-service/           # JWT authentication
│   └── notification-service/   # WebSocket notifications
├── infrastructure/
│   ├── redis/                  # Caching layer
│   └── postgres/               # Database
└── frontend/
    └── src/                    # React + Redux + TypeScript
```

For a **TODO app**. A personal TODO app. That could have been:

```javascript
// What the spec would have produced: 42 lines of vanilla JS
const todos = JSON.parse(localStorage.getItem('todos') || '[]');

function render() {
  document.getElementById('list').innerHTML = todos
    .map((t, i) => `<li class="${t.done ? 'done' : ''}">
      <input type="checkbox" ${t.done ? 'checked' : ''}
        onchange="toggle(${i})"> ${t.text}
      <button onclick="remove(${i})">×</button></li>`)
    .join('');
  localStorage.setItem('todos', JSON.stringify(todos));
}

function add(text) { todos.push({ text, done: false }); render(); }
function toggle(i) { todos[i].done = !todos[i].done; render(); }
function remove(i) { todos.splice(i, 1); render(); }
```

> [!TIP]
> SDD includes a concept called the **Simplicity Gate** (covered in depth in [Chapter 4](04-six-phases.md)). It forces you to justify every technology choice against actual requirements. If the spec says "single-user, offline, local storage" — Kubernetes is disqualified in 3 seconds.

<details>
<summary><strong>📊 Complexity comparison: Vibe-coded vs Spec-driven TODO app</strong></summary>

| Metric | Vibe-Coded TODO | Spec-Driven TODO |
|--------|----------------|-----------------|
| Files | 47 | 3 (HTML, CSS, JS) |
| Lines of code | ~3,200 | ~80 |
| Dependencies | 34 npm packages | 0 |
| Build step required | Yes (webpack, TypeScript) | No |
| Requires Docker | Yes | No |
| Requires database | Yes (PostgreSQL) | No (localStorage) |
| Time to deploy | ~30 minutes | Open the HTML file |
| Time to understand | ~2 hours | ~5 minutes |
| Monthly hosting cost | ~$25/mo (cloud) | $0 (static file) |
| Matches requirements | Technically yes | Exactly yes |

</details>

The Simplicity Gate doesn't ban complex architectures. It demands that complexity be **justified by requirements**, not inherited from AI training data.

---

### Pattern 4: Intent Buried in Code — Unmaintainable

Three months after deployment, a new developer joins the team and asks: *"Why is this a 301 redirect and not a 302?"*

Nobody knows. The developer who wrote (or prompted for) the code has left. The Git blame shows it was part of a large AI-generated commit. The commit message says "Add redirect handling." There's no spec, no decision record, no ADR — just code.

```javascript
// Why 301 and not 302? Why this specific path? Why not a regex?
app.get('/old-dashboard', (req, res) => {
  res.redirect(301, '/app/dashboard/v2');
});
```

Now multiply this across an entire codebase. Every routing decision, every permission check, every data model choice, every error handling strategy — all of them are **decisions encoded as code** with no trace of the reasoning behind them.

Compare this to an SDD approach:

```markdown
<!-- In the spec: redirects.md -->
## URL Migration Rules

| Old Path | New Path | Type | Reason |
|----------|----------|------|--------|
| `/old-dashboard` | `/app/dashboard/v2` | 301 (Permanent) | SEO: old URL indexed by Google; permanent redirect preserves page rank |
| `/beta-feature` | `/features/beta` | 302 (Temporary) | Feature may revert to old URL structure after A/B test concludes |
```

> [!IMPORTANT]
> Code tells you **what** the system does. Only a spec tells you **why**. Without the "why," every future change is a gamble — you might break an invariant you didn't know existed.

The cost compounds over time:

| Timeline | With Spec | Without Spec |
|----------|-----------|-------------|
| Day 1 | Both approaches: developer understands the code (they just wrote it) | Same |
| Month 1 | Read the spec section for context | Re-read the code, check Git blame |
| Month 3 | Read the spec section for context | Ask on Slack, get partial answers |
| Month 6 | Read the spec section for context | Schedule a meeting, still unclear |
| Year 1 | Read the spec section for context | Treat as "legacy code," afraid to touch |

Specs survive developer turnover. Code comments rot. Slack messages disappear. Specs are **the only artifact designed to carry intent across time**.

---

## Why SDD Matters NOW — The 3 Trends

SDD isn't a new idea wrapped in a trendy name. Three converging trends make it not just possible but **necessary** right now.

The following diagram shows the three trends converging to make SDD essential:

```mermaid
graph TD
    T1["🤖 AI Capabilities<br/>Crossed a Threshold"] --> C["🎯 SDD Becomes<br/>Essential"]
    T2["🏗️ Software Complexity<br/>Grows Exponentially"] --> C
    T3["⚡ Pace of Change<br/>Demands Rapid Pivoting"] --> C
    C --> R1["Specs as the<br/>primary artifact"]
    C --> R2["AI as the<br/>code generator"]
    C --> R3["Humans as the<br/>intent owners"]
```

### Trend 1: AI Capabilities Crossed a Threshold

Five years ago, AI code generation was a novelty — autocomplete on steroids. Today, AI can take a natural-language description and produce a complete, working application. This isn't a gradual improvement; it's a **phase transition**. The gap between "describe what you want" and "get working code" has shrunk to nearly zero.

This changes the economics of software development fundamentally. When code generation is cheap, the value shifts upstream — to the *specification* of what to generate. Writing code is no longer the scarce skill. **Defining intent precisely** is the new bottleneck, and SDD is a methodology purpose-built for that bottleneck.

Without SDD, the power of AI code generation is wasted — or worse, actively harmful. You generate code faster, but you generate the *wrong* code faster. SDD channels AI's generative power through a structured spec, ensuring that speed and correctness advance together.

### Trend 2: Software Complexity Grows Exponentially

A typical web application in 2015 had a frontend, a backend, and a database. A typical web application today might involve a React frontend, a Node.js API, a PostgreSQL database, a Redis cache, a message queue, three third-party APIs, a CI/CD pipeline, container orchestration, monitoring, and logging infrastructure. The number of decisions required to build even a "simple" app has exploded.

This complexity makes vibe coding exponentially more dangerous. Every additional component is another surface area for silent AI decisions. A vibe-coded app with 3 components might have 20 silent decisions. A vibe-coded app with 12 components might have 200. The probability that *all* of them match your intent approaches zero.

SDD scales with complexity because it forces each decision to be explicit. A spec for a complex system is longer — but it's *proportionally* longer. The spec grows linearly with complexity; the risk of vibe coding grows exponentially. SDD is the only approach where complexity doesn't erode confidence.

### Trend 3: Pace of Change Demands Rapid Pivoting

Requirements change faster than ever. Market conditions shift. User feedback arrives in days, not months. Regulatory requirements update. A startup might pivot its core product three times in a year.

In a vibe-coded codebase, a pivot means starting over. The decisions are embedded in the code, tangled together, and undocumented. Changing direction requires understanding every implicit decision the AI made — and that understanding doesn't exist.

In an SDD codebase, a pivot means *updating the spec*. Because the spec is a structured, human-readable document, you can identify which decisions are affected by the pivot, update them, and regenerate the code. The cost of a pivot drops from "rewrite" to "revise." In a world where the ability to pivot quickly is a competitive advantage, SDD provides that advantage structurally.

---

## Vibe Coding vs SDD — Comprehensive Comparison

The differences between vibe coding and SDD span every dimension of software development:

| Axis | Vibe Coding | Spec-Driven Development |
|------|-------------|------------------------|
| **Starting point** | A vague prompt or idea | A structured specification |
| **Who decides business rules?** | AI (silently) | Humans (explicitly, in the spec) |
| **Edge case discovery** | In production, via bug reports | In the Clarify phase, before code exists |
| **Tech stack selection** | AI defaults (often over-engineered) | Justified by spec requirements |
| **Documentation** | None, or afterthought | The spec *is* the documentation |
| **Pivot cost** | Rewrite from scratch | Update the spec, regenerate |
| **Onboarding** | "Read the codebase" | "Read the spec" |
| **Reproducibility** | Low — different prompts, different code | High — same spec, consistent output |
| **Where does intent live?** | Buried in code (or lost entirely) | In the spec (explicit, versioned) |
| **3-month maintainability** | Reverse-engineer the code | Read the spec |
| **Testability** | Test what was built (whatever that is) | Test against spec requirements |
| **Collaboration** | "Look at my PR" | "Review the spec, then the PR" |
| **Audit trail** | Git blame + guesswork | Spec history + decision records |

> [!NOTE]
> SDD doesn't eliminate code review — it makes code review *meaningful*. Instead of reviewing whether the code "looks right," you review whether it matches the spec. That's a tractable question.

---

## Who Should Use SDD?

SDD isn't the right tool for every situation. Here's an honest assessment:

### Best for

- **Production systems** — anything that will serve real users and persist beyond a prototype
- **Team projects** — where multiple developers need to understand decisions
- **AI-assisted development** — where you're generating code from natural language
- **External service integration** — APIs, webhooks, third-party dependencies with specific contracts
- **Financial or security-critical systems** — where silent assumptions can cause real harm
- **Long-lived codebases** — where the code will be maintained for months or years

### Overkill for

- **Throwaway scripts** — a one-time data migration script doesn't need a spec
- **Learning exercises** — when the goal is to learn a language or framework, just write code
- **Solo prototypes you'll discard** — if you're exploring an idea and will throw away the code, vibe coding is fine
- **Competitive programming** — speed matters more than maintainability

### The Transition Point

The question isn't "Should I use SDD or not?" — it's "When should I switch?"

> [!TIP]
> **The transition rule:** If you're going to show the code to someone else, or if you'll need to maintain it next month, write a spec. If it's just for you and just for today, prompt away.

A common workflow is to start with vibe coding for rapid exploration, then switch to SDD when the idea solidifies. The key is recognizing the transition point — the moment when the cost of *not* having a spec exceeds the cost of writing one. For most projects, that moment comes sooner than you think.

---

## Industry Recognition & Adoption

SDD has rapidly moved from experimental technique to mainstream recognition across the software industry.

### Thoughtworks Technology Radar

The [Thoughtworks Technology Radar Vol 33 (November 2025)](https://www.thoughtworks.com/radar/techniques/spec-driven-development) classifies Spec-Driven Development as an **"Assess"** technique — meaning it's promising and worth exploring for teams building with AI assistants. Martin Fowler's team published a detailed [analysis of SDD tools](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html) comparing approaches like GitHub Spec Kit, Amazon Kiro, and Tessl.

> [!NOTE]
> The Technology Radar "Assess" ring means: "Worth exploring with the goal of understanding how it will affect your enterprise." This places SDD alongside other emerging practices that Thoughtworks considers important to watch.

### Adoption by Numbers

| Metric | Data Point | Source |
|--------|-----------|--------|
| **YC Startups** | 25% of Y Combinator startups base 95%+ of their code on SDD-driven, AI-generated approaches | [dplooy, 2025](https://www.dplooy.com/blog/spec-driven-development-with-ai-complete-2025-guide) |
| **Upfront Overhead** | 20–40% initial time investment in writing specs | [InfoQ Enterprise SDD](https://www.infoq.com/articles/enterprise-spec-driven-development/) |
| **ROI** | Net positive — reduced rework, tech debt, and onboarding time | Thoughtworks, InfoQ |
| **Tool Ecosystem** | 7+ competing frameworks, 85+ Spec Kit extensions in the community catalog | Community catalogs |

### Key Industry Publications

- **[GitHub Blog](https://github.blog/ai-and-ml/generative-ai/spec-driven-development-with-ai-get-started-with-a-new-open-source-toolkit/)** — Official Spec Kit announcement: "Spec-driven development with AI"
- **[Microsoft Dev Blog](https://developer.microsoft.com/blog/spec-driven-development-spec-kit)** — "Diving Into Spec-Driven Development With GitHub Spec Kit"
- **[InfoQ](https://www.infoq.com/articles/enterprise-spec-driven-development/)** — "Spec-Driven Development — Adoption at Enterprise Scale"
- **[Red Hat](https://developers.redhat.com/articles/2026/03/30/vibes-specs-skills-agents-ai-coding)** — "Vibes, specs, skills, and agents: The four pillars of AI coding"
- **[Wikipedia](https://en.wikipedia.org/wiki/Spec-driven_development)** — Spec-driven development now has its own Wikipedia article

> [!IMPORTANT]
> SDD is not a niche experiment. It has been validated by Thoughtworks, covered by major tech publications, adopted by enterprise organizations, and recognized by the broader developer community as a foundational practice for AI-assisted software development.

> [!TIP]
> For the full historical arc — from 1960s formal methods through vibe coding to agentic SDD — see [Chapter 9: The Evolution of SDD](09-sdd-evolution.md).

---

## Chapter Summary

- **AI shifted the bottleneck** from writing code to defining what to build. Vibe coding ignores this shift — it generates code fast but transfers all design decisions to the AI silently. You get working software that encodes assumptions you never reviewed.

- **The 4 failure patterns are predictable:** (1) AI decides business rules without asking, (2) edge cases become production bugs, (3) the tech stack is over-engineered, and (4) intent is buried in code, making the codebase unmaintainable within months.

- **Three converging trends** — AI capabilities crossing a threshold, exponentially growing software complexity, and the demand for rapid pivoting — make SDD not just possible but necessary right now.

- **SDD is for production software and teams.** It's deliberately overkill for throwaway scripts and learning exercises. The transition point is when you need someone else to understand your code — or when *future you* counts as someone else.

> **Next up:** Now that we understand the problem, [Chapter 2: The Power Inversion](02-power-inversion.md) introduces the central insight of SDD — the radical idea that specifications, not code, should be the primary artifact of software development. This single inversion changes everything.

---

[Index](../SPEC-DRIVEN-DEVELOPMENT.md) | [Next: The Power Inversion →](02-power-inversion.md)
