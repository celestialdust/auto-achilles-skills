---
name: acceptance-criteria
description: 'Turn a prd.md into acceptance.md — the Given/When/Then prose contract that is the ONLY oracle the entire autonomous run is graded against, written before any code exists and frozen the moment it is. Reach for this the MOMENT a prd.md exists (on a UI feature, once frontend-design has explored the interface) and BEFORE any planning, TDD, or QA — test-driven-development and quality-verification REFUSE to run without an auto-signed acceptance.md. If you are about to write "acceptance criteria", "definition of done", test scenarios, or Given/When/Then for a feature, you need this first. Behavioral-only: keep ALL design floors out (those belong to frontend-design''s contract).'
---

## Purpose

**Stage: Spec (autonomous — the agent drafts, a code-cold pass grades, the agent signs).** `acceptance-criteria` authors one feature's
`acceptance.md`: its observable behavior, written as Given/When/Then scenarios in plain prose.

This is the highest-leverage artifact in the whole suite, and in this suite it is load-bearing in a way
it was not in the one this was adapted from. There, a person signed it, and their signature was an
independent read of "what *done* means" before anybody went AFK. Here nobody signs anything, so
`acceptance.md` is **the only oracle the run has, and its independence comes from two facts instead of
a signature**: it was written by a skill that was not going to implement it, and it was frozen before
the code existed (safety rail 4).

Notice what that does and does not buy. It buys *independence from the implementer* — the property
every gate downstream actually leans on. It does not buy *externality*: nothing outside the system
checked that these scenarios are the right ones, which is why Step 7's code-cold grading pass is not
optional and why a behavior missing from this file is a behavior nothing will ever check. `test-driven-development`
realizes each scenario as a RED test; `quality-verification` grades the running app against these scenarios and keeps an
exercised/not-reachable ledger by id; `pull-request` forces an ack line and a HIGH risk band for any scenario the run
could not reach, so an unproven behavior cannot merge quietly. **A behavior you forget to write here is a behavior no gate will ever check.** Completeness is the
job.

It is a **prose contract, not a test framework**: no Cucumber, no step-defs, no `.feature` engine.
Rigid frameworks are anti-boring-tech and brittle on UI; the agent realizes each scenario as a test
through `test-driven-development` **by judgment**. Drift control is the intelligent Verify gate reading
`acceptance.md`, not a mechanical scenario↔test mapping.

## When to use / when to skip

**Use** after `to-prd` lands `prd.md`, for every feature, before `plan-breakdown`/`test-driven-development`/`quality-verification`. On a UI
feature one skill sits in between: `frontend-design` runs in Spec after `to-prd` and **before
`acceptance-criteria` and `environment-manifest` run** — not merely before they are signed. Exploring an
interface surfaces behaviour a `prd.md` omits (the empty state, the failed save), and that has to reach
`acceptance.md` while it is being written rather than after it exists. If you are reaching
for the words "acceptance criteria", "definition of done", or "let me write some test scenarios", you are
in this skill's territory — use it.

**Skip / don't** when:
- the change is a **pure refactor** with zero product-observable behavior change — there is no new
  behavior to pin. (Refactors are still covered by existing scenarios + regression tests.)
- you are tempted to write a **design** scenario ("the button is blue", "the modal slides in", "the focus
  ring is visible"). **STOP** — design floors, rubric, and prototype-fidelity live in
  `frontend-design`'s signed design contract, never here. Zero design content enters `acceptance.md`. The two
  signed artifacts must never be able to contradict each other.

**Escape hatch — `depth: lite`:** a one-story feature still writes the happy path **plus at least one
error/edge scenario**. Never zero error coverage; "the happy path is obvious" is the failure mode this
skill exists to prevent.

## Inputs

Refuse-to-run unless these resolve:

- **REQUIRED — `docs/features/<slug>/prd.md`** (from `to-prd`) with a populated **`## User Stories`**
  section (numbered list, `As an <actor>, I want <feature>, so that <benefit>`). The story numbers are the
  ids your scenarios back-reference. If `prd.md` is **absent** or has **no `## User Stories`** → **STOP**
  and send the user to `to-prd`. There is nothing to derive scenarios from.
- Also read (context, not back-referenced): `## Problem` / `## Solution` (to frame the happy paths) and
  `## Out of Scope` (the not-doing boundary — these are **never** scenarios; an out-of-scope item that
  needs a guarantee is a *security-observable* scenario stated as a behavior the system must refuse).

If `STATE.md` / `docs/features/` do not exist, the repo was never set up → run `project-setup` first.

## Process

1. **Read `prd.md` fully.** Note every numbered story id under `## User Stories`. Frame the user-observable
   happy paths from `## Problem` / `## Solution`. Read `## Out of Scope` to know the boundary.

2. **Enumerate behaviors per story — three classes (see below).** For each story, ask: what does the user
   observe when it works? when input/state is wrong? what must the system refuse or protect? Do **not**
   stop at the happy path — error/edge and security-observable are *required classes*, not extras.

3. **Write each behavior as a Given/When/Then scenario, behavioral-only.** Assert *outcomes the user or
   system can observe* — never a file path, signature, table name, library, or design token. Plain prose.

4. **Id every scenario.** Use the feature's PRD namespace + `A` + number: `PWR-A1`, `PWR-A2`, …
   (matching the STATE.md PRD-namespacing). Tag each scenario with the **story id it realizes**
   (`realizes: story 3`). Multiple scenarios may realize one story; every story must have ≥1 scenario.

5. **Set frontmatter `status: draft`.** It stays draft until Step 7's grading pass clears it. Flipping it
   yourself, here, on the strength of having just written it, is forging the oracle (Red flags) — the
   whole point of the status is that something *other than the author* moved it.

6. **Self-check coverage + the behavioral-only boundary** (Verification below). Every story id → ≥1
   scenario; three classes present where applicable; zero design/impl/engine content.

7. **Grade it code-cold, then sign.** Dispatch a **fresh subagent that did not write this file** and
   hand it only `prd.md`, `intent.md`, and the draft `acceptance.md`. It answers three questions and
   returns findings, not edits:

   - **Coverage** — does every `## User Stories` id have at least one scenario realizing it?
   - **Testability** — could somebody exercise each scenario against a running app without asking the
     author what it meant? A scenario needing its author present is not an oracle.
   - **Boundary** — is there any design, implementation, or engine content in here that belongs to
     `frontend-design`'s contract or to the plan?

   Findings come back to you; you fix them and re-grade. A clean pass flips
   `status: draft → auto-signed` and that is the signature.

   **Why a separate agent rather than a careful re-read.** This file is the only thing the entire run is
   graded against, and the failure it must not have is a scenario that is *satisfiable by the
   implementation the author was already imagining*. An author cannot see that in their own prose,
   because the imagined implementation is what made the prose feel complete. A reader who has never seen
   it can. That substitution — independent reader for absent signer — is the whole mechanism, and
   skipping it leaves the run with an oracle that agrees with the code by construction.

   `architecture-design` runs against the **draft** and the two sign together, so scenarios cannot move
   between the trace and the signature. A scenario that traces through nothing comes back here while it
   is still editable; the round trip is bounded at one, and anything still unresolved after it becomes a
   ledger entry (`auto-answer` §1) rather than an open question nobody will answer. What a later
   `prd.md` edit un-signs is stated once, in `using-agent-skills`'s *What an edit un-signs*.

## The three required scenario classes

Every feature covers these classes (a story may not touch all three, but the feature must):

- **Happy path** — the feature working as intended, the user's main goal achieved. (≥1 per story.)
- **Error / edge** — invalid input, wrong state, boundary values, expiry, concurrency, empty/limit cases.
  The behavior the user observes when things go wrong (clear failure, no data loss, safe state).
- **Security-observable** — behavior a user/attacker can observe that proves a boundary holds: an expired
  token is rejected, an unauthorized actor is refused, a secret never appears in a response, rate limits
  trip. **Observable** only — not "the code uses bcrypt" (that is implementation, and design/threat
  rationale lives in ADRs/`security-and-hardening`, not here).

## Behavioral-only boundary

`acceptance.md` asserts **what is observable**, and nothing else:

- **NO design content** — no color, typography, spacing, layout, motion, focus-ring, pixel, breakpoint.
  All of that is `frontend-design`'s signed design contract (a Spec artifact UI features add to the
  bundle) and, for an axis that contract marks inherited, `docs/design.md`. `quality-verification`'s
  design gate grades those; `acceptance.md` grades behavior. Neither ever carries the other's content.
- **NO implementation content** — no file path, function/type signature, schema-as-code, table/column
  name, driver or library internal. Scenarios survive a rewrite of the implementation.
- **NO engine** — no `.feature` files, no `@given`/`@when` step definitions, no Cucumber/Behave/SpecFlow.
  Prose only; `test-driven-development` turns prose into tests by judgment.

## Scenario anatomy

```
### PWR-A2 — reset link rejected after expiry        realizes: story 3   class: error/edge
Given a password-reset link issued more than 1 hour ago
When the user opens that link and submits a new password
Then the system refuses the reset and tells the user the link has expired
And the user's existing password is unchanged
```

Keep ids stable once written (downstream `qa.md` ledgers reference them). Append new scenarios with new
ids rather than renumbering.

## Rationalizations

Stop signals disguised as good reasons:

- "I'll just cover the happy path; the errors are obvious." → No. Error/edge is a **required class**, and
  "obvious" failures are exactly where the autonomous run ships silent defects. Enumerate them.
- "This UI scenario needs the button colour / the modal animation." → No. Design lives in
  `frontend-design`'s contract, not here. Behavioral-only here — assert what the user *does*, not how it looks.
- "I'll name the function / endpoint path so the test is precise." → No. Outcomes only. Signatures and
  paths go stale and turn the oracle into an implementation mirror; `test-driven-development`/`plan-breakdown` own those.
- "It looks right — I'll mark it `auto-signed`." → Not on your own reading. The status moves when the
  code-cold pass clears it, and the pass is the entire difference between an oracle and a restatement of
  what you already meant to build.
- "Nobody signs this now, so the status is bookkeeping." → It is the opposite. With no human signature
  behind it, `auto-signed` is the *only* record that anything independent ever read this file. Every
  downstream refusal — `test-driven-development`, `quality-verification`, the orchestrator's dispatch
  gate — keys off it.
- "Cucumber would make this executable." → No engine. Executability comes from `test-driven-development` realizing the
  prose, not from a brittle step-def framework.
- "The PRD has 8 stories but 3 are similar — I'll write 3 scenarios total." → Every **story id** needs
  ≥1 scenario. Coverage is the load-bearing property; thin it and a gate goes blind.

## Red flags

Stop and fix before presenting if any are true:

- A scenario mentions a `/` file path, a `function`/`def`/type signature, a table/column name, or a
  library/driver name. → Strip it; restate as an observable outcome.
- A scenario describes colour, font, pixel, spacing, layout, motion, or focus styling. → Move the intent
  to `frontend-design`'s design contract; delete it here.
- A `.feature` file or step-definition code was generated. → Delete; this is a prose contract.
- Any `## User Stories` id has **zero** scenarios. → The oracle has a hole; add scenarios.
- A feature with risky paths has **only** happy-path scenarios (no error/edge, no security-observable).
- Frontmatter says `status: auto-signed` and no code-cold pass ran, or it ran and its findings are unfixed. → Revert to `draft`; that flag is a claim about a check, and setting it without the check is the same act as weakening one.

## Verification (ending criteria)

Done when ALL hold:

- `docs/features/<slug>/acceptance.md` exists; frontmatter reads `auto-signed`, and it got there through a clean code-cold pass, never through the author's own re-read.
- **Coverage:** every numbered id in `prd.md`'s `## User Stories` is named by ≥1 scenario's `realizes:`
  tag. (This is the completeness invariant `spec-review` re-checks: every story id → ≥1 reachable
  exercised scenario.)
- Every scenario has a feature-namespaced id matching `^### [A-Z]{2,}-A[0-9]+` and a `realizes: story <n>`
  back-reference and a `class:` of happy / error/edge / security-observable.
- The three classes are represented across the feature (happy + ≥1 error/edge + ≥1 security-observable
  where the feature has any boundary to protect).
- **Behavioral-only grep is clean:** no file paths, signatures, schemas-as-code, library internals, or
  design tokens (colour/font/px/layout/motion). No `.feature`/step-def artifacts exist.
- The code-cold grading pass ran against coverage, testability, and the behavioral-only boundary; its findings were fixed and it re-passed.

## Outputs & handoff contract

- **Emits:** `docs/features/<slug>/acceptance.md` — per-scenario `id` · `realizes: story <n>` · `class:` ·
  Given/When/Then prose; frontmatter `status: draft → auto-signed`. Change the shape of a scenario id or the
  status field → update its consumers (`architecture-design`, `test-driven-development`, `quality-verification`, `spec-review`, `pull-request`) in the same commit.
- **STATE.md update:** add `acceptance.md` to the feature's `origin:` line; feature state stays `spec`;
  gate stays `agent`. No slice rows yet (slices are born in Plan).
- **Downstream consumers:** `architecture-design` (traces every scenario through the structure while this
  file is still `draft`) · `test-driven-development` (realizes each scenario as a RED test, test-first; refuses an
  unsigned/absent contract) · `quality-verification` (grades the running app per scenario, keeps an exercised/not-reachable
  ledger by id in `qa.md`; refuses an unsigned contract) · `spec-review` (checks every story id → ≥1
  reachable scenario before the bundle auto-signs) · `pull-request` (any "not-reachable" classification at run time
  → a required ack line in the PR body *and* a HIGH risk band, so the slice stands as a PR instead of merging).
- **Frozen-under-retry invariant** — safety rail 4, `references/safety-rails.md`. What this skill owns is
  the way out: the contract changes only by **re-running this skill end to end, including the code-cold
  pass**, never by an in-place edit from a slice that found it inconvenient. That re-run happens between
  runs, where the change is the subject; the freeze is exactly what makes an agent-written oracle worth
  anything.
- **Boundary with `frontend-design`:** design floors/rubric/prototype-fidelity live in its signed design
  contract and, for an axis that contract marks inherited, in `docs/design.md`; `acceptance.md` carries
  zero design content. No two signed artifacts can contradict. `frontend-design` running *before* this
  skill makes the boundary matter more, not less: what the exploration surfaces about **behaviour** (the
  empty state, the failed save) belongs here, and what it decides about **look** never does.
