# Spec Kit v0.8.3 — Reference Card

> **Scope:** A compact reference for the four post-v0.5 subsystems (`integration`, `extension`, `preset`, `workflow`) plus skills mode. For hands-on practice use [SCENARIOS.md](../SCENARIOS.md); for upstream depth follow the "Upstream" links at the end of each section.
>
> **Pinned to:** `specify-cli @ v0.8.3` (workshop refresh, 2026-05). Re-validate when upstream pins move.

## Contents

1. [Integration lifecycle](#1--integration-lifecycle)
2. [Extension catalog management](#2--extension-catalog-management)
3. [Preset stacking](#3--preset-stacking)
4. [Workflow YAML overview](#4--workflow-yaml-overview)
5. [Skills mode summary](#5--skills-mode-summary)

---

## 1 · Integration lifecycle

The `integration` subsystem manages the **coding-agent surface** — which agent's prompt/agent/skill files are written into your project. As of v0.8.3, **29 integrations** ship in the default catalog (Copilot, Claude, Gemini, Cursor, Codex, Windsurf, Qwen, Opencode, Kilocode, Auggie, Roo, Codebuddy, Amp, Shai, Q, Bob, Qodercli, Agy, Junie, Kiro, Tabnine, Vibe, Kimi, Iflow, Pi, Forge, Trae, Jules, plus Generic). Lifecycle is **install once, upgrade often, switch as needed**; manifests track SHA-256 hashes so upgrades can detect locally-modified files and skip them.

| Command | Purpose | Notes |
|---|---|---|
| `specify init . --integration <name>` | Bootstrap a project with a chosen integration | Replaces legacy `--ai <name>`; both work in v0.8.3, only `--integration` survives v0.10.0 |
| `specify integration list` | Show installed integrations in the current project | Requires `.specify/` |
| `specify integration list --catalog` | Show all 29 integrations available for install | Includes ID / Name / Version / Source / Status |
| `specify integration install <key>` | Add an additional integration to an existing project | Multiple integrations can coexist |
| `specify integration switch <key>` | Change the active integration | Updates `.specify/integration.json` |
| `specify integration upgrade` | Re-run install against latest version, diffing manifests | Skips files you've locally modified |
| `specify integration info <key>` | Show metadata + included files for an integration | Read-only |
| `specify integration catalog` | Dump catalog as machine-readable | For tooling |

**Upstream:** [github/spec-kit @ v0.8.3](https://github.com/github/spec-kit/tree/v0.8.3) → `docs/` and `--help` output of any subcommand.

---

## 2 · Extension catalog management

Extensions add **commands, hooks, validators, or post-processors** on top of any integration. The default catalog surfaces **85 entries**, but most are *discovery-only references* (a community ZIP URL or approved catalog entry is required to install). At workshop time, **only `git` is directly installable** from the default catalog without additional configuration. Treat the catalog as a curated index, not as an install-anything app store.

| Command | Purpose | Scope / output |
|---|---|---|
| `specify extension list` | Show extensions installed in the current project | Empty by default |
| `specify extension search <query>` | Search the 85-entry catalog | Returns name + description + install hint |
| `specify extension info <key>` | Show extension metadata, scope (e.g. `Read-only`), and installation requirements | Read-only |
| `specify extension add <key>` | Install an extension into the project | Most require `--from <zip-url>` |
| `specify extension enable <key>` / `disable <key>` | Toggle an installed extension | Without uninstalling |
| `specify extension set-priority <key> <n>` | Reorder for hook execution | Lower number runs first |
| `specify extension catalog` | Dump catalog as machine-readable | For tooling |

> [!NOTE]
> "Discovery-only" entries exist so the catalog can publicly track the ecosystem even when an extension's source isn't reachable from the CLI. Don't promise a workshop participant that they can install a specific community extension without verifying its install path first.

**Upstream:** [github/spec-kit @ v0.8.3](https://github.com/github/spec-kit/tree/v0.8.3) — extension authoring is documented in the upstream `docs/` tree.

---

## 3 · Preset stacking

A preset is a **named bundle of init-time customizations** — extra prompts, instruction snippets, configuration overrides — that layers on top of an integration. The default catalog ships **13 presets** (e.g. `jira`, `claude-ask-questions`, `pirate`, `screenwriting`, `fiction-book-writing`, `aide-in-place`, `multi-repo-branching`, plus 6 more). v0.8.x introduced explicit **composition strategies** so multiple presets can stack with predictable conflict resolution.

| Composition strategy | Effect when two presets touch the same file/key | When to use |
|---|---|---|
| `replace` (default) | Later preset wins entirely | Simple overlays where the later author owns the result |
| `append` | Later preset's content is added after the existing content | Adding extra instruction sections without removing baseline |
| `prepend` | Later preset's content is added before the existing content | Inserting org-wide guardrails ahead of project-specific text |
| `fail` | Init aborts on conflict | High-trust setups where any unintended overlap is a bug |

| Command | Purpose | Notes |
|---|---|---|
| `specify init . --integration <i> --preset <p>` | Apply a preset during bootstrap | Multiple `--preset` flags compose in order |
| `specify preset list` / `list --catalog` | Inspect installed vs available presets | 13 in default catalog |
| `specify preset add <key>` / `remove <key>` | Modify the project's preset stack post-init | Preserves manifest |
| `specify preset resolve` | Show the final composition result | Useful for debugging stacking conflicts |
| `specify preset info <key>` | Metadata + files contributed by the preset | Read-only |

**Upstream:** [github/spec-kit @ v0.8.3](https://github.com/github/spec-kit/tree/v0.8.3) — preset authoring lives under `presets/` in the repo.

---

## 4 · Workflow YAML overview

The `workflow` subsystem orchestrates **multi-step pipelines with explicit gates**. v0.8.3 ships **one bundled workflow** (`speckit`, the "Full SDD Cycle") and the framework for community-contributed workflows. Workflow state lives under `.specify/workflows/runs/<run_id>/state.json`, making runs resumable, inspectable, and auditable.

| YAML field | Type | Purpose |
|---|---|---|
| `name` | string | Workflow identifier (matches directory name under `.specify/workflows/`) |
| `description` | string | Human-readable summary surfaced by `workflow list` |
| `steps` | list | Ordered phase definitions; each `step` invokes a slash command or sub-workflow |
| `steps[].name` | string | Step label (used in resume / status output) |
| `steps[].command` | string | The slash command to invoke (e.g. `/speckit.specify`) |
| `steps[].gate` | string | Optional `review` to require human approval before continuing |
| `steps[].on_failure` | string | `pause` (default) or `abort` |

| Command | Purpose | Notes |
|---|---|---|
| `specify workflow list` / `catalog` | Show installed and available workflows | `speckit` is bundled |
| `specify workflow run <name>` | Start a new run | Creates `runs/<run_id>/state.json` |
| `specify workflow status` | Show in-progress runs | Includes current step, last gate, errors |
| `specify workflow resume <run_id>` | Continue a paused or failed run | Honors gate decisions |
| `specify workflow info <name>` | Show step graph + gates | Read-only |

> [!TIP]
> The bundled `speckit` workflow is the simplest mental model: `specify → review-gate → plan → review-gate → tasks → implement`. Every other workflow you read or author is a variation on this skeleton.

**Upstream:** [github/spec-kit @ v0.8.3](https://github.com/github/spec-kit/tree/v0.8.3) — bundled workflow lives at `templates/.specify/workflows/speckit/workflow.yml`.

---

## 5 · Skills mode summary

Skills mode (`--integration-options="--skills"`) is an **alternative output layout** for integrations that support agent skills. As of v0.8.3 it is available for Copilot (in addition to Claude). Choose based on which surface your agent expects, not on a hierarchy of "old vs new" — both are first-class.

| Aspect | Prompt mode (default) | Skills mode |
|---|---|---|
| Trigger | `--integration copilot` | `--integration copilot --integration-options="--skills"` |
| File layout | `.github/prompts/<cmd>.prompt.md` + `.github/agents/<cmd>.agent.md` (9 + 9) | `.github/skills/<cmd>/SKILL.md` (9 directories) |
| Slash command syntax | **Dot:** `/speckit.constitution` | **Dash:** `/speckit-constitution` |
| Init "Next Steps" wording | "Start using slash commands" | "Start using skills" |
| Workshop default | ✅ Used by all 18 scenarios | Optional / advanced |

> [!IMPORTANT]
> All workshop scenarios assume the default prompt mode and dot-syntax commands. If a participant invokes `--integration-options="--skills"`, the commands rename to dashes and the file layout changes — flag this in facilitation. The workshop does not require skills mode for any scenario.

**Upstream:** [github/spec-kit @ v0.8.3](https://github.com/github/spec-kit/tree/v0.8.3) — skills templates live alongside prompt templates in the integration's source tree.

---

[← Index](../SPEC-DRIVEN-DEVELOPMENT.md) · [Workshop Guide](../WORKSHOP.md) · [Scenarios](../SCENARIOS.md)
