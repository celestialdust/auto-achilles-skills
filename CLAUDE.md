# auto-achilles-skills — repository guidance

The rules for working in this repository. They hold for every coding agent, whatever tool you run —
the filename is the one Claude Code reads, and nothing below is specific to it. `auto-achilles-skills` is
a self-contained skill suite that automates the development loop
**Ideate → Spec → Plan → Implement → Verify → Review → Ship**.

## Start here: the meta-dispatcher

Before writing any plan, spec, or code — and at the start of every session — invoke the
[using-agent-skills](./skills/using-agent-skills/SKILL.md) skill. It is the meta-dispatcher: it maps the
task to the right stage skill and keeps the artifact chain
(`intent.md → research.md → prd.md → plan.md → … → qa.md`) intact. Acting without consulting it is how
the wrong skill runs and a stage gets skipped.

## Project Structure

```
skills/          → 40 skills, one discipline each (skills/<name>/SKILL.md)
agents/          → 5 review personas (code-cold subagents)
commands/        → 13 slash commands (*.md) — 10 lifecycle + 3 standalone
references/      → shared reference material: checklists (security, performance, accessibility, …),
                   safety-rails.md, the seven things an agent does not decide for itself,
                   auto-answer.md, how it decides everything else without asking, and
                   write-ownership.md, the write table check-write-table.mjs reads
docs/            → per-agent setup guides
scripts/         → the six consistency checks CI runs over the whole tree — see *How a change here is
                   checked*
.claude-plugin/  → plugin.json + marketplace.json (install manifests)
```

There is exactly **one** plugin manifest: `.claude-plugin/plugin.json`. It is the only file that states
the version, and the only path the plugin loader reads. Never add a second manifest at the repo root —
two files that both claim to be the manifest drift apart silently, because nothing forces them to agree.

`AGENTS.md` at the repo root is a pointer to this file and holds no rules of its own. It is short on
purpose: an agent whose tool reads that filename is sent here, so the rules stay written once. Never
answer a change to a rule by editing `AGENTS.md`.

## Where things are

The durable files this suite reads and writes, so a cold agent does not have to guess where something
lives.

| File | Holds | Written by |
|---|---|---|
| `STATE.md` | the work board — one block per feature, one row per slice, and a `gate` column naming who owns the next action | `plan-breakdown` adds the rows; the orchestrator drives them |
| `CONTEXT.md` | the glossary — one plain-language definition per domain term, no implementation detail | `project-setup` seeds it; `spec-grilling` appends terms |
| `docs/session-state.md` | where the work stands — five fields, rewritten each time, holding no history | `handoff` |
| `docs/session-log.md` | why it stands there — the append-only record of decisions, one entry each, never edited | `handoff` |
| `docs/design.md` | the repository's decided look — what every interface shares, as against what one screen decides for itself | the **first** UI surface built in the repo, via `frontend-design`; nothing scaffolds it |
| `docs/adr/` | one file per architectural decision, with the reasoning and what was ruled out | `spec-grilling`, `plan-breakdown`, `documentation-and-adrs` |
| `docs/progress.md` | the run record — what each slice actually executed: the commands, their real output, and what was not run and why | `project-setup` seeds it; whichever skill runs a slice appends one entry per slice |
| `docs/lessons.md` | root-caused defects, seven fields each, naming the guard that would catch a recurrence | `project-setup` seeds it; `debugging-and-error-recovery` and `code-review` append |
| `docs/merge-log.md` | what the agent merged to `main` unattended — one row per merge, naming the risk band that let it through, the gates that actually ran, and the assumption range behind it | `project-setup` seeds it; `pull-request` appends one row per merge |
| `docs/features/<slug>/assumptions.md` | every decision the run took in place of a person — the question, the options, the branch taken, why, and what unwinding it would cost | whichever stage closed the fork, per [auto-answer](./references/auto-answer.md); append-only |
| `docs/features/<slug>/` | one feature's `intent.md`, `research.md` (synthesis) and `research/<axis>.md` (the per-axis evidence behind it), `prd.md`, `acceptance.md`, `environment.md`, `architecture.md`, `architecture.html`, `plan.md` (the map) and `plan/<slice-id>.md` (one slice's concrete steps), `qa.md` | the stage that produces each one |
| `references/auto-answer.md` | how a question gets answered when there is nobody to ask, and the ledger format every stage appends to | a person; it ships with the plugin and is never scaffolded into a consumer's repo |
| `references/write-ownership.md` | the write table — every file a skill may write, cut into zones, one writer named per zone; `scripts/check-write-table.mjs` parses it | a person; it ships with the plugin and is never scaffolded into a consumer's repo |
| `CONTRIBUTING.md` | what a change to a skill, command, or persona must satisfy — naming, the `SKILL.md` envelope, structure rules, the artifact-chain contract, and the pre-PR list | a person; contributor-facing, never scaffolded into a consumer's repo |

This repository is the suite, not a repo the suite runs in, so several of these rows have no file here.
[README.md](./README.md) under Repository layout says which ones this repo keeps and why.

**Never run `project-setup` against this repository.** `using-agent-skills` routes to it whenever
`STATE.md` is absent, which is right in every repo the suite is installed into — and wrong here. This
repo has no `STATE.md` and must not get one: the suite is not a feature it runs on, so a scaffolded
board would have nothing to track. Finding no `STATE.md` here is the expected state, not a missing one;
route the task to its own stage skill instead.

## The 13 commands → which skill they run

Slash commands are thin entry points. `/auto` runs the whole chain; the next nine each map one lifecycle
stage to its skill(s); the last three are standalone and belong to no stage. **Owner** now says which
party performs the command, and for all but one the answer is the agent.

| Command | Runs | Owner |
|---|---|---|
| `/auto` | the whole chain — interview-me → idea-refine → /spec → /plan → preflight-readiness → orchestrator | agent (asks one batched round at the start) |
| `/ideate` | interview-me, then idea-refine | agent (the one batched round) |
| `/spec` | codebase-research first, then spec-grilling (+ to-prd, frontend-design, acceptance-criteria, environment-manifest, architecture-design, spec-review) | agent |
| `/plan` | codebase-research again (second pass, scoped to the aspect the recorded decisions point at), then plan-breakdown | agent |
| `/implement` | incremental-implementation (applies test-driven-development) | agent |
| `/verify` | quality-verification | agent |
| `/review` | code-review (+ code-simplification, security-and-hardening, performance-optimization fan-out) | agent |
| `/ship` | pull-request — opens the PR and lands it by risk band; shipping-and-launch is release-level and stops before any deploy | agent |
| `/orchestrate` | orchestrator — the autonomous wave-parallel DAG runner | agent |
| `/setup` | project-setup — one-time repo ecosystem | agent |
| `/explain` | literate-explainer — **standalone**, not a lifecycle stage | human |
| `/quiz` | comprehension-quiz — **standalone**, not a lifecycle stage | human |
| `/gauntlet-loop` | gauntlet-loop — **standalone**, not a lifecycle stage; offered, never auto-selected | human |

`frontend-design` runs in Spec after `to-prd` and **before `acceptance-criteria` and
`environment-manifest` run** — not merely before they are signed. Exploring an interface surfaces
behaviour a `prd.md` omits (the empty state, the failed save), and that has to reach `acceptance.md`
while it is being written rather than after it exists.

**The agent owns every stage.** Ideate through Ship, unattended. Each stage still generates the
questions it would have put to a person — that work *is* the design work — then answers them from its
own recommendation and logs each one to `docs/features/<slug>/assumptions.md`
([auto-answer](./references/auto-answer.md)). Artifacts a person used to sign are **auto-signed** by the
stage that wrote them, after a code-cold grading pass by an agent that did not write them.

The human does three things and reads one file. The three are **credentials and accounts, spending
money, and publishing to the public** (safety rail 7) — the only acts the agent cannot perform at all,
and the only things that stop a run. The file is `assumptions.md`, read afterwards. `interview-me` also
puts **one batched round of at most four questions** at the very front, and proceeds on its own
recommendations if nobody answers.

`/explain`, `/quiz`, and `/gauntlet-loop` sit outside the loop entirely — run any of them at any time
without advancing a stage.

## The 5 personas (agents/)

Personas are *roles* dispatched as fresh, code-cold subagents; the skill they point at is the *method*.
They exist to preserve **maker≠checker** — the reviewer never shares the maker's context.

| Persona | Method skill | Role |
|---|---|---|
| [code-reviewer](./agents/code-reviewer.md) | code-review | five-axis review before merge |
| [security-auditor](./agents/security-auditor.md) | security-and-hardening | OWASP / secrets / dependency audit of a diff |
| [test-engineer](./agents/test-engineer.md) | test-driven-development + quality-verification | designs honest tests; proves a slice behaviorally |
| [performance-auditor](./agents/performance-auditor.md) | performance-optimization | measure-first profiler; Core Web Vitals; hot paths |
| [adversarial-reviewer](./agents/adversarial-reviewer.md) | doubt-driven-development | independent skeptic for confident / high-stakes in-flight calls |

Composition rule: **a slash command (or the user) is the orchestrator; personas do not invoke other
personas.** A persona may invoke skills.

`/review` is **not** a multi-persona pattern. It dispatches each review *skill* — `code-review`,
`code-simplification`, `security-and-hardening`, `performance-optimization`, plus any specialist the
diff's facts add — as its own fresh-context, code-cold subagent, in parallel, over the union of the diffs
under review. Those four are a floor, not a list: a fact about the diff can add a reviewer, and nothing
removes one. The skill is the method; there is no role to play on top of it. Findings are attributed to
their owning slice **by file**, then merged into one ranked list. Reach for a persona when a human wants a single code-cold pass outside a run, or on
a platform with no skill tool — not to build the `/review` fan-out.

## Safety & autonomy rules (must-follow)

- **The risk band decides where work lands.** Every gate green and a LOW or MEDIUM band → the agent
  squash-merges to `main` and appends a `docs/merge-log.md` row. A HIGH band → an open draft PR, left
  standing. A gate that did not run counts as failed. `pull-request` Step 2 computes the band and nothing
  downstream re-derives it (safety rail 1).
- **Never block waiting for input.** Named conditions do stop a run early, but a stopped run terminates
  and reports rather than waiting — [orchestrator](./skills/orchestrator/SKILL.md), *What stops a run*,
  lists them.
- **Three things need a person, and the list is closed.** Credentials and accounts, spending money,
  publishing to the public (safety rail 7). Not "risky", not "important" — things the agent physically
  cannot do. Anything else, it decides and logs.
- **Never deploy, release, or publish.** No band unlocks it. `shipping-and-launch` writes the runbook and
  runs none of it.
- **maker≠checker.** Verify and Review run as fresh, code-cold subagents that do not share the
  implementer's context — each one dispatched as the skill itself, not as a role played on top of it.
  The maker never grades its own work.
- **TDD order.** Write the failing test before implementation (`test-driven-development`, applied by
  `incremental-implementation`). One thin vertical slice at a time, skeleton-first.

## Conventions

- Every skill lives at `skills/<kebab-case-name>/SKILL.md`.
- Reference other skills rather than duplicating their content.
- The `SKILL.md` envelope is defined in [CONTRIBUTING.md](./CONTRIBUTING.md). Read it there before you add
  or reshape a skill. Its **eight body slots and their order** are stated there in prose and encoded once
  in code, in `scripts/check-envelope.mjs` — do not add a third copy here, because a copy nothing executes
  is the one that drifts. Those two are meant to agree: change the envelope and you change both, in the
  same commit, or the check starts enforcing the old contract while the prose describes the new one. The
  frontmatter keys and how a `description` is written have it worse: the per-agent setup guides state
  those too, so changing either means finding every site rather than editing one.
- Use the **new** skill names everywhere (e.g. `performance-optimization`, not `perf`; `quality-verification`,
  not `qa`). Artifact filenames (`qa.md`, `acceptance.md`, `environment.md`, …) and the `git` VCS tool keep
  their names — they are not skill pointers.

## How a change here is checked

Most of this repo is prose, and prose is where its defects live: a registry row naming a stage the skill
no longer runs in, a hand-counted "38 skills" that is now 40, a link to a file somebody renamed. Six
checks under `scripts/` read the whole tree for exactly those, and
`.github/workflows/repo-checks.yml` runs them on every push and pull request. It is deliberately **not**
path-filtered — the drift these catch is usually introduced by a file far from the claim it invalidates.

Run all six before you open a PR. Five must exit 0:

```
node scripts/check-envelope.mjs        # every SKILL.md has the eight body slots, in order
node scripts/check-registries.mjs      # no registry lists a skill that is not there, and none omits one
node scripts/check-references.mjs      # every relative link resolves
node scripts/check-enumerations.mjs    # every hand-written count matches what is there
node scripts/check-stages.mjs          # the stage a registry assigns matches the stage the skill declares
```

The sixth, `node scripts/check-write-table.mjs`, **exits 1 by design**: 65 write claims in `skills/` are
not yet settled against the table in `references/write-ownership.md`. That is pre-existing debt, so CI
enforces a ratchet rather than exit 0 — the counts may fall, never rise. The pass condition is the summary
line reading `0 in the table, 37 conflicts, 28 unresolved`, matching `scripts/write-table-baseline.txt`.
Never edit those numbers to make a build green.

The second workflow, `.github/workflows/companion-tests.yml`, covers the vendored companion engine under
`skills/frontend-design/scripts/` — Node and Bash code with real tests, run on Linux and macOS. That one
*is* path-filtered to its directory, because only changes there can break it. Run its four steps yourself
when you touch it, from `skills/frontend-design/scripts/`:

```
npm ci
npm test                          # node --test tests/*.test.js
bash tests/start-server.test.sh
bash tests/stop-server.test.sh
```

There is no root `package.json`, `Makefile`, or `pyproject.toml` — the six checks are plain Node scripts
you run directly. What they cannot check is whether the prose is any good: for that the checker is still
you, via the pre-PR list in [CONTRIBUTING.md](./CONTRIBUTING.md).

## Boundaries

- Always: invoke `using-agent-skills` first to pick the stage skill; follow the matched skill exactly.
- Always: run Verify and Review as code-cold subagents before opening a PR.
- Never: auto-merge, push to main, or skip the failing-test-first order.
- Never: add a skill that is vague advice instead of an actionable process, or duplicate another skill.
