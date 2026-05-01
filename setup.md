---
layout: step
title: "Setup — Getting Started"
step_number: 0
permalink: /setup/
---

# Setup — Getting Started

Get your workshop environment ready in under 5 minutes. No local installation required.

---

## Prerequisites

- ✅ A **GitHub account**
- ✅ Access to **[GitHub Copilot](https://github.com/features/copilot)** (Free, Pro, or Enterprise)
- ✅ A modern web browser (Chrome, Edge, Firefox, or Safari)

> **That's it!** No local tools, no downloads, no configuration. Everything runs in GitHub Codespaces.

---

## Step 1: Launch Codespaces

Click the button below to open a fully configured development environment:

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/shinyay/getting-started-with-spec-kit-v0.8.3)

The Dev Container automatically installs:
- **Python 3.13** + uv package manager
- **Node.js** LTS
- **Spec Kit CLI** (`specify`) **v0.8.3**
- **GitHub Copilot** + Copilot Chat extensions
- **GitLens** + Git Graph

---

## Step 2: Verify Your Setup

Once Codespaces is ready, open the terminal and run:

```bash
specify --version
```

You should see `0.8.3`. If the command is not found, run:

```bash
uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v0.8.3
```

---

## Step 3: Initialize Spec Kit

In the terminal, initialize Spec Kit with Copilot as the integration:

```bash
specify init . --integration copilot
```

> 💡 **v0.8.3 note:** The flag is now `--integration` (not `--ai`). The legacy `--ai copilot` form still works in 0.8.x with a deprecation warning, but it is removed in 0.10.0 — adopt `--integration` now.

This configures your workspace for Spec-Driven Development. You will see Spec Kit generate **9 prompts**, **9 agent skills**, **5 templates**, and **workflow configuration** under `.specify/`.

### Discover the new subsystems

Spec Kit v0.8.3 organises capabilities into four subsystems:

```bash
specify integration list   # 29 AI integrations (Copilot, Claude, Gemini, …)
specify extension list     # 85 community extensions
specify preset list        # 13 built-in presets
specify workflow list      # 1 bundled workflow (speckit)
```

---

## Step 4: Pick a Scenario

Open the **Scenarios** directory and choose one based on your experience level:

| Level | Recommended First Scenario |
|-------|---------------------------|
| ⭐ **Beginner** | [A: QuickRetro](../steps/1/) — Simplest domain, teaches the full workflow |
| ⭐⭐ **Intermediate** | [M: ShortLink](../steps/6/) — API contracts, HTTP semantics |
| ⭐⭐⭐ **Advanced** | [D: Stripe Subscriptions](../steps/11/) — State machines, billing |
| ⭐⭐⭐⭐ **Expert** | [P: OrderFlow Saga](../steps/16/) — Distributed transactions |

---

## Step 5: Follow the SDD Workflow

Every scenario follows the same 6-phase workflow using `/speckit.*` commands in Copilot Chat:

1. **`/speckit.constitution`** — Define project principles and constraints
2. **`/speckit.specify`** — Describe what you want to build
3. **`/speckit.clarify`** — Surface hidden assumptions (up to 5 questions per session, one at a time)
4. **`/speckit.plan`** — Choose architecture and technology
5. **`/speckit.tasks`** — Break down into executable steps
6. **`/speckit.implement`** — Generate code from specifications

> 💡 **Tip:** The **Clarify** phase is where SDD pays off. Run `/speckit.clarify` again after answering — each session surfaces up to 5 new questions you hadn't thought about.

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| `specify` command not found | Run `uv tool install specify-cli --from git+https://github.com/github/spec-kit.git@v0.8.3` |
| Copilot Chat not available | Ensure you have Copilot access and the extension is installed |
| Codespaces won't start | Try creating a new Codespace from the repository page |
| `/speckit.*` commands don't work | Run `specify init . --integration copilot` first |
| `--ai copilot` shows a deprecation warning | Expected in 0.8.x — switch to `--integration copilot` |

👉 **Ready?** [Choose a scenario and start building →](../steps/1/)
