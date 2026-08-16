# auto-achilles-skills

**A self-contained skill suite that takes one idea from `Ideate` to merged code, unattended. You describe what you want; the agent designs it, plans it, builds it, proves it, reviews it, and lands it — coming back to you only for credentials, money, and publishing.**

```
   ◀╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴  /auto — all of it, unattended  ╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴╴▶
   ┌────────┐   ┌──────┐   ┌──────┐   ┌───────────┐   ┌────────┐   ┌────────┐   ┌──────┐
   │ Ideate │──▶│ Spec │──▶│ Plan │──▶│ Implement │──▶│ Verify │──▶│ Review │──▶│ Ship │
   └────────┘   └──────┘   └──────┘   └───────────┘   └────────┘   └────────┘   └──────┘
    /ideate      /spec      /plan      /implement       /verify      /review      /ship
       ▲                          └──────────── /orchestrate ───────────────┘
       │                    (one autonomous wave-parallel DAG run → merged or banded)
       └─ the ONE batched round of questions. Everything after this runs silent.

   LANDING       gates green + band LOW/MEDIUM  ──▶  squash-merge to main + merge-log row
                 gates green + band HIGH        ──▶  open draft PR, left standing
                 any gate red or unrun          ──▶  halt and report

   /setup — one-time repo ecosystem (STATE.md · CONTEXT.md · docs/adr/ · docs/features/ ·
            docs/session-state.md · docs/session-log.md · docs/progress.md · docs/lessons.md · the
            "## Agent skills" block in one of CLAUDE.md / AGENTS.md + a pointer in the other)
```

**The agent owns every stage.** Each one still generates the questions it would have put to a person — that work *is* the design work — then answers them from its own recommendation and writes each to `docs/features/<slug>/assumptions.md` ([auto-answer](./references/auto-answer.md)). That ledger, read afterwards, is what replaces watching.

**Three things still need you**, and the list is closed: **credentials and accounts, spending money, publishing to the public** ([safety rail 7](./references/safety-rails.md)). Not "risky" and not "important" — the acts an agent physically cannot perform. Everything else it decides, bands, and records. A run never blocks: where a stop condition fires it terminates and reports ([orchestrator](./skills/orchestrator/SKILL.md), *What stops a run*, lists them).

---

## Why this exists

Coding agents are fast, and that speed amplifies three failure modes. auto-achilles-skills is built to close each one.

- **Misalignment — "the agent built the wrong thing."** The most common failure isn't bad code; it's confidently-built code that answers the wrong question. auto-achilles forces the disagreement *upward*, into an Ideate → Spec → Plan phase that produces an `acceptance.md`, ADRs, and a shared `CONTEXT.md` glossary before a line is written — and, because nobody is watching it happen, an `assumptions.md` recording every fork it closed on your behalf. The agent still guesses; it just cannot guess *silently*.

- **The ball of mud — entropy at machine speed.** Agents accelerate coding, which means they accelerate decay. auto-achilles bakes design discipline into the work itself: deep-module interfaces, contract-first API boundaries, behavior-preserving simplification, and a thin-vertical-slice implementer that ships rollback-friendly increments instead of sprawling rewrites.

- **The silent false-green — "all tests pass" that proves nothing.** A green run is only evidence if the tests test outcomes. auto-achilles separates the *method* (test-driven-development) from an independent, code-cold Verify pass (quality-verification) and a fan-out Review wave (correctness, simplicity, security, performance, plus an adversarial skeptic). The maker never grades their own homework.

The result is an autonomy model you can audit rather than supervise: one round of questions at the front, a run you do not watch, and afterwards three short files — the run report, `assumptions.md`, and `docs/merge-log.md` — that say what was decided, what landed, and what is still waiting for you.

**This trade suits an indie repo before launch and stops suiting it after.** The merge rail rests on one condition: undoing a bad merge costs a `git revert` because nobody is running the code yet. When that stops being true, the rail should be reconsidered in the open rather than leaned on.

### Finding your unknowns

Misalignment starts before the first question is asked: a prompt only contains what's already on your map. The discovery-stage skills (`interview-me`, `idea-refine`, `spec-grilling`) work all four quadrants of the **unknowns matrix** — what you stated (known knowns), what you know you haven't resolved (known unknowns), what you'd only recognize on sight (unknown knowns), and what you haven't considered at all (unknown unknowns):

- **Blind-spot pass** (`interview-me`, `spec-grilling`) — scan the territory *before* the first question and brief you on decisions your ask never mentions.
- **Reactable options** (`idea-refine`) — wildly different throwaway mock-ups to react to when the answer is "I'd know it when I see it."
- **Leverage-ordered questions** — architecture-changing questions first; uncontested defaults stated inline, not asked.

The shared playbook is [`references/finding-unknowns.md`](./references/finding-unknowns.md). Discovery effort follows ignorance: novel territory gets the full treatment, familiar ground gets compressed.

---

## Repository layout

| Path | What it is |
|---|---|
| `skills/` | The 40 skills — one discipline per `SKILL.md` |
| `agents/` | The 5 fresh-context personas |
| `commands/` | The 13 slash commands — thin wrappers over the skills |
| `references/` | Shared reference material: checklists (security, performance, accessibility, …), `safety-rails.md` (the seven things an agent does not decide for itself — every skill cites it rather than restating a rail), `auto-answer.md` (how it decides everything else with nobody to ask, and the ledger format), and `write-ownership.md` (the write table `scripts/check-write-table.mjs` reads) |
| `docs/` | Reader-facing documentation: getting started + per-agent setup guides. `CONTEXT.md` at the root is a different case: the suite runs its own process, so it carries the glossary that process produces |
| `scripts/` | The six checks a change to this repo is measured against — see *How a change here is checked* in [CLAUDE.md](./CLAUDE.md) |
| `.claude-plugin/` | `plugin.json` and `marketplace.json`, the install manifests. `plugin.json` is the only file that states the version, and the only path the plugin loader reads |
| `CONTRIBUTING.md` | What a change to a skill, command, or persona has to satisfy — the `SKILL.md` envelope, the artifact-chain contract, and the list to run before opening a PR |

`docs/` is for readers of this repo. The pipeline artifacts the suite produces (`STATE.md`, `docs/adr/`, `docs/features/`, `docs/session-state.md`, `docs/session-log.md`, `docs/progress.md`, `docs/lessons.md`) live in **your** project once `/setup` scaffolds them there — not in this one. One is an exception, and it is here for the same reason: this repo runs the same loop, so it carries it. `/setup` scaffolds a copy of `CONTEXT.md` into your project; this repo keeps its own.

`docs/design.md` — the decided look — is in neither list. Nothing scaffolds it: the first user interface built in a repo writes it. This repo builds no interface, so it has none. That absence is a look nobody has decided yet, which is the correct state here rather than a gap.

Two contracts sit outside `docs/`, for different reasons. `using-agent-skills` carries **Source-of-truth order**, which ranks a repository's own documents so a reader whose files disagree knows which one governs instead of picking — it sits there because that is the file an agent already loads to route. `references/write-ownership.md` carries **Who writes what**, a write table keyed by zone — one part of a file, with one writer named for it — and **deny-by-default**: a write with no row permitting it is a write nobody may make. That one is maintainer-only and never scaffolded, because what it constrains is this suite's own integrity rather than anything about how your work ships. Between them they are why a skill can be read on its own, rather than only alongside every other file in the repo.

---

## Commands

Thirteen slash commands: ten lifecycle commands — the full-chain runner, one per stage, the autonomous runner, and the one-time setup — and three standalone commands outside the lifecycle. Each is a thin wrapper that activates the right skill(s).

| Command | What you're doing | Invokes |
|---|---|---|
| `/auto` | **Describe an idea, come back to shipped code.** The whole chain, unattended | interview-me → idea-refine → /spec → /plan → preflight-readiness → orchestrator |
| `/ideate` | Front-door a fresh idea → `intent.md` (the one batched round of questions) | interview-me, then idea-refine |
| `/spec` | Survey the code as-is, then design the product: ADRs, PRD, UI, acceptance, environment, structure | codebase-research first, then spec-grilling (+ to-prd, frontend-design, acceptance-criteria, environment-manifest, architecture-design, spec-review) |
| `/plan` | Survey the aspect the decisions now point at, then the concrete plan → vertical slices + dependency DAG | codebase-research (second pass), then plan-breakdown |
| `/implement` | One thin vertical slice, skeleton-first, test-driven | incremental-implementation (applies test-driven-development) |
| `/verify` | Fresh code-cold proof a slice meets acceptance | quality-verification |
| `/review` | Quality gate before the merge decision (parallel fan-out) | code-review (+ code-simplification, security-and-hardening, performance-optimization) |
| `/ship` | Open one slice's PR, then land it by risk band — merged on LOW/MEDIUM, left standing on HIGH | pull-request as the spine (shipping-and-launch follows on merged work) |
| `/orchestrate` | **The autonomous wave-parallel DAG runner** — drives Implement → Ship, landing each slice by risk band | orchestrator |
| `/setup` | One-time repo ecosystem scaffold | project-setup |
| `/explain` | Standalone, no stage: teaching artifact for a diff or a whole repo | literate-explainer |
| `/quiz` | Standalone, no stage: retrieval practice, graded before reveal → learning ledger | comprehension-quiz |
| `/gauntlet-loop` | Standalone, no stage: a throwaway proof of concept against a named outside bar, in the `.gauntlet/` scratch — offered, never auto-selected | gauntlet-loop |

---

## Quick Start

<details>
<summary><b>Claude Code (recommended)</b></summary>

**Marketplace install:**

```
/plugin marketplace add celestialdust/auto-achilles-skills
/plugin install auto-achilles-skills@auto-achilles-skills
```

**Local / development:**

```bash
git clone https://github.com/celestialdust/auto-achilles-skills.git
claude --plugin-dir /path/to/auto-achilles-skills
```

</details>

<details>
<summary><b>Cursor</b></summary>

Copy any `SKILL.md` into `.cursor/rules/`, or reference the full `skills/` directory. See [docs/cursor-setup.md](docs/cursor-setup.md).

</details>

<details>
<summary><b>Antigravity CLI</b></summary>

Install as a native plugin for skills, subagents, and slash commands. See [docs/antigravity-setup.md](docs/antigravity-setup.md).

**Install from the repo:**

```bash
agy plugin install https://github.com/celestialdust/auto-achilles-skills.git
```

**Install from a local clone:**

```bash
git clone https://github.com/celestialdust/auto-achilles-skills.git
agy plugin install ./auto-achilles-skills
```

</details>

<details>
<summary><b>Gemini CLI</b></summary>

Install as native skills for auto-discovery, or add to `GEMINI.md` for persistent context. See [docs/gemini-cli-setup.md](docs/gemini-cli-setup.md).

**Install from the repo:**

```bash
gemini skills install https://github.com/celestialdust/auto-achilles-skills.git --path skills
```

**Install from a local clone:**

```bash
gemini skills install ./auto-achilles-skills/skills/
```

</details>

<details>
<summary><b>Windsurf</b></summary>

Add skill contents to your Windsurf rules configuration. See [docs/windsurf-setup.md](docs/windsurf-setup.md).

</details>

<details>
<summary><b>OpenCode</b></summary>

Uses agent-driven skill execution via the `skill` tool, against the rules in `CLAUDE.md`. See [docs/opencode-setup.md](docs/opencode-setup.md).

</details>

<details>
<summary><b>GitHub Copilot</b></summary>

Use the definitions in `agents/` as Copilot personas and skill content in `.github/copilot-instructions.md`. See [docs/copilot-setup.md](docs/copilot-setup.md).

</details>

<details>
<summary><b>Kiro IDE &amp; CLI</b></summary>

Skills for Kiro live under `.kiro/skills/` and can be stored at Project or Global level. Kiro also reads `AGENTS.md`, which sends it to `CLAUDE.md`, where the rules are. Copy the `skills/` directory into `.kiro/skills/` and the personas from `agents/` alongside them. See the Kiro docs at <https://kiro.dev/docs/skills/>.

</details>

<details>
<summary><b>Codex / Other Agents</b></summary>

Skills are plain Markdown — they work with any agent that accepts system prompts or instruction files. Point your agent at `skills/` and `CLAUDE.md`, which holds the rules whatever the tool; an agent that reads `AGENTS.md` instead finds a pointer to the same file. There is no separate setup file for these agents, because there is no separate mechanism: see [docs/getting-started.md](docs/getting-started.md).

</details>

---

## Your first run

```bash
/setup                      # once per repo — scaffolds the board, the records, the glossary
/auto add magic-link sign-in to the settings page
```

`/auto` is the whole thing. What happens, in order:

1. **It asks you up to four questions, once.** Only the ones where a different answer builds a different
   product — who it's for, what success looks like, the binding constraint. Each carries a recommended
   answer. Answer them, or don't: unanswered ones take the recommendation, get logged, and it continues.
2. **Then it goes quiet.** Survey → design decisions and ADRs → PRD → UI exploration → acceptance
   scenarios → environment manifest → architecture → a code-cold pass over the whole spec → plan and
   slice DAG → environment probe → waves of implement/verify/review.
3. **Each slice lands by risk band.** Gates green and LOW or MEDIUM: squash-merged to `main`. HIGH: an
   open draft PR, left standing for you.

Then read three short things, in this order:

| Where | What it tells you |
|---|---|
| the run report | halts first, then any HIGH-band PR waiting, then what merged |
| `docs/features/<slug>/assumptions.md` | **every decision it took in your place** — the question, the options, the branch, why, and what unwinding it costs. Sorted `costly` first |
| `docs/merge-log.md` | what reached `main`, under which band, with which gates green |

That ledger is the trade this suite makes. You spend one round of attention at the front instead of a
dozen sign-offs spread over an afternoon, and you get the decisions back afterwards as a file you can
scan — or overrule, which appends a new entry and re-derives what depended on it.

**Prefer to drive it stage by stage?** Every stage still has its own command — `/ideate`, `/spec`,
`/plan`, `/implement`, `/verify`, `/review`, `/ship`. `/auto` just removes the stop between them.

---

## All 40 Skills

Every skill is a structured workflow — purpose, when-to-use, process, rationalizations, red flags, and verification gates — not a reference doc. The commands above are entry points; you can also reach for any skill directly.

### Cross-cutting / setup

| Skill | Responsibility |
|---|---|
| [using-agent-skills](./skills/using-agent-skills/SKILL.md) | Meta-dispatcher: maps a task → the right skill + its place in the lifecycle |
| [project-setup](./skills/project-setup/SKILL.md) | One-time repo ecosystem: `STATE.md` · `CONTEXT.md` · `docs/adr/` · `docs/features/` · `docs/session-state.md` · `docs/session-log.md` · `docs/progress.md` · `docs/lessons.md` · the `## Agent skills` block in one of `CLAUDE.md` / `AGENTS.md` + a short pointer to it in the other |
| [orchestrator](./skills/orchestrator/SKILL.md) | Default wave-parallel DAG executor; platform-adaptive; autonomous to open PRs |
| [preflight-readiness](./skills/preflight-readiness/SKILL.md) | Environment-readiness gate; blocks the wave until everything is provisioned |
| [handoff](./skills/handoff/SKILL.md) | Per-session compaction into a fresh-agent handoff doc |

### Ideate — the one batched round of questions

| Skill | Responsibility |
|---|---|
| [interview-me](./skills/interview-me/SKILL.md) | Optional front door: blind-spot scan + one-question-at-a-time interview → signed `intent.md` |
| [idea-refine](./skills/idea-refine/SKILL.md) | Refine the idea (divergent/convergent, reactable throwaway variants, an explicit "Not Doing" list) |

### Spec — autonomous

| Skill | Responsibility |
|---|---|
| [codebase-research](./skills/codebase-research/SKILL.md) | Head of Spec and again at the head of Plan: goal-blind parallel map of the codebase/DB as-is → one `research/<axis>.md` per sub-agent plus the `research.md` that compresses them. Pass 1 runs before any design decision; pass 2 surveys the aspect those decisions point at |
| [spec-grilling](./skills/spec-grilling/SKILL.md) | Design the product from intent + the survey → ADRs + `CONTEXT.md` glossary; refuses without `research.md`; a blind-spot pass surfaces decisions you haven't considered |
| [to-prd](./skills/to-prd/SKILL.md) | Light dual-audience PRD at product altitude; references the ADRs |
| [frontend-design](./skills/frontend-design/SKILL.md) | Spec, **UI only** — after `to-prd` and before `acceptance-criteria` and `environment-manifest` run. The one UI skill: explore variants in a clickable browser companion → commit a reference-spec prototype + design contract; the repo's first UI surface also writes `docs/design.md` |
| [acceptance-criteria](./skills/acceptance-criteria/SKILL.md) | BDD prose contract (Given/When/Then), behavioral-only, signed |
| [environment-manifest](./skills/environment-manifest/SKILL.md) | Typed-kind environment manifest (no values, no commands) |
| [architecture-design](./skills/architecture-design/SKILL.md) | Reconciles and renders — traces every scenario, records the invariants, cites the decisions taken in `spec-grilling`; takes none itself. Writes one feature's `architecture.md` + the committed `architecture.html` read at the Spec gate |
| [spec-review](./skills/spec-review/SKILL.md) | Fresh code-cold agent fixes the spec before the user reviews it |

### Plan — autonomous

| Skill | Responsibility |
|---|---|
| [plan-breakdown](./skills/plan-breakdown/SKILL.md) | THE planner: concrete plan → vertical slices + dependency DAG. Writes `plan.md` as the map and one `plan/<slice-id>.md` per slice for its steps; reads the Plan-stage `research.md` the second `codebase-research` pass writes |

### Spec · Plan — referenced disciplines, not a stage

| Skill | Responsibility |
|---|---|
| [codebase-design](./skills/codebase-design/SKILL.md) | Deep-module interfaces (the deletion test). Proposes a structural variant in Spec, pins the interface into `plan.md` in Plan; owns no artifact of its own |
| [api-design](./skills/api-design/SKILL.md) | Contract-first interface design. Proposes a structural variant in Spec, pins the interface into `plan.md` in Plan; owns no artifact of its own |

### Implement — agent

| Skill | Responsibility |
|---|---|
| [incremental-implementation](./skills/incremental-implementation/SKILL.md) | THE implementer: one thin vertical slice; skeleton-first |
| [test-driven-development](./skills/test-driven-development/SKILL.md) | Rigid RED-GREEN-REFACTOR core loop; realizes acceptance scenarios |
| [source-driven-development](./skills/source-driven-development/SKILL.md) | Ground framework decisions in fetched official docs |
| [worktree](./skills/worktree/SKILL.md) | Per-slice isolation mechanism (orchestrator-owned) |

### Plan · Implement — in-flight, not a gate

| Skill | Responsibility |
|---|---|
| [doubt-driven-development](./skills/doubt-driven-development/SKILL.md) | Independent skeptic for a confident or high-stakes in-flight call; **not** part of the Review gate |

### Verify — agent

| Skill | Responsibility |
|---|---|
| [quality-verification](./skills/quality-verification/SKILL.md) | Fresh code-cold agent: behavioral acceptance tests + design gate |
| [browser-testing-with-devtools](./skills/browser-testing-with-devtools/SKILL.md) | The live-runtime engine quality-verification drives (Chrome DevTools MCP) |
| [debugging-and-error-recovery](./skills/debugging-and-error-recovery/SKILL.md) | Five-step triage; stop-the-line; safe fallbacks |

### Review — agent (parallel fan-out)

| Skill | Responsibility |
|---|---|
| [code-review](./skills/code-review/SKILL.md) | Five-axis review including test quality; severity labels |
| [code-simplification](./skills/code-simplification/SKILL.md) | Behavior-preserving reduction; Chesterton's Fence |
| [security-and-hardening](./skills/security-and-hardening/SKILL.md) | OWASP Top 10; secrets; dependency audit |
| [performance-optimization](./skills/performance-optimization/SKILL.md) | Measure-first; Core Web Vitals; profiling |

### Ship — agent

| Skill | Responsibility |
|---|---|
| [pull-request](./skills/pull-request/SKILL.md) | Per-slice design-anchored PR; read-the-code checklist; risk band; lands the slice |
| [shipping-and-launch](./skills/shipping-and-launch/SKILL.md) | Release-level, on merged work, stopping before any deploy: pre-launch checklist; staged rollout; rollback |
| [git-workflow](./skills/git-workflow/SKILL.md) | Trunk-based; atomic commits; secret hygiene |
| [ci-cd](./skills/ci-cd/SKILL.md) | Shift Left; quality-gate pipeline; feature flags |
| [observability-and-instrumentation](./skills/observability-and-instrumentation/SKILL.md) | Structured logging; RED metrics; OTel tracing |
| [deprecation-and-migration](./skills/deprecation-and-migration/SKILL.md) | Code-as-liability; migration patterns |
| [documentation-and-adrs](./skills/documentation-and-adrs/SKILL.md) | The ADR + doc standard, referenced cross-cutting |

### Comprehension — standalone, for you

Understand code you didn't write. A standalone loop — diff → explainer → quiz → record — that runs outside the lifecycle and never gates a merge, a stage, or an `/orchestrate` wave.

| Skill | Responsibility |
|---|---|
| [literate-explainer](./skills/literate-explainer/SKILL.md) | Turn a diff or a whole unfamiliar repo into a self-contained teaching artifact — background → intuition → literate tour, Feynman-plain |
| [comprehension-quiz](./skills/comprehension-quiz/SKILL.md) | Agent-administered retrieval practice — ~5 questions one at a time, graded before the answer, recorded in the learning ledger |

### Throwaway — standalone, you invoke it

The fast path for work that gets deleted. It runs outside the lifecycle and gates nothing, and the dispatcher never selects it: it names this path and the full loop side by side and stops until the human picks.

| Skill | Responsibility |
|---|---|
| [gauntlet-loop](./skills/gauntlet-loop/SKILL.md) | Beat a named outside bar — a builder against a separate blind critic, per piece, until the critic picks ours; everything lands in the `.gauntlet/` scratch the repository ignores |

---

## Personas

Five specialist agents apply a Review/Verify skill with a **fresh, code-cold context** — preserving maker ≠ checker. A persona is the *role*; the skill it points to is the *method*.

| Persona | Source skill(s) | Role |
|---|---|---|
| [code-reviewer](./agents/code-reviewer.md) | code-review | Staff-engineer five-axis review before merge |
| [security-auditor](./agents/security-auditor.md) | security-and-hardening | Fresh code-cold OWASP / secrets / dependency audit of a diff |
| [test-engineer](./agents/test-engineer.md) | test-driven-development + quality-verification | Designs honest tests; proves a slice behaviorally |
| [performance-auditor](./agents/performance-auditor.md) | performance-optimization | Measure-first profiler; Core Web Vitals; hot paths |
| [adversarial-reviewer](./agents/adversarial-reviewer.md) | doubt-driven-development | Independent skeptic for confident / high-stakes in-flight decisions |

---

## References

Shared material in [`references/`](./references/) that skills pull in on demand: the checklists (security, performance, accessibility, observability, definition-of-done), the unknowns pass, and the artifact shapes the design, teaching, and comprehension skills read. [docs/getting-started.md](./docs/getting-started.md) maps each file to the skills that use it — one list, so a new reference cannot go missing from a second one.

## License

[MIT](./LICENSE) © 2026 Joey — use these skills in your projects, teams, and tools.

## Acknowledgments

auto-achilles-skills is an adaptation of **[celestialdust/achilles-skills](https://github.com/celestialdust/achilles-skills)**, which owns the
engineering method this suite runs on — the question trees, the artifact chain, the maker≠checker
discipline, the slice DAG, all of it. What changed here is narrow and deliberate: where achilles asks a
person, this one answers itself and writes the answer down; where achilles ends at a pull request, this
one merges what passed. If you want a human in the loop at Ideate, Spec, and Plan, use achilles — it is
the better tool for work that has users on it.

It also stands on the shoulders of the open-source agent-skills community, and is modeled on — and owes
a real debt to — the work of:

- **Matt Pocock — [mattpocock/skills](https://github.com/mattpocock/skills)**
- **Jesse Vincent — [obra/superpowers](https://github.com/obra/superpowers)**
- **Addy Osmani — [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills)**
- **[multica-ai/andrej-karpathy-skills](https://github.com/multica-ai/andrej-karpathy-skills)**
- **Matt Shumer & Jay E — [robonuggets/gauntlet-loop](https://github.com/robonuggets/gauntlet-loop)** (CC BY 4.0)

And a sincere thank-you to the broader **open-source community** — the authors, maintainers, and contributors
whose tools, patterns, and hard-won lessons make work like this possible.
