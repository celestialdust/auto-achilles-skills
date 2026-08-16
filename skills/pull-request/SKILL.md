---
name: pull-request
description: LAND a slice — open a design-anchored pull request, compute its risk band, and then either squash-merge it to main or leave it standing for a person, according to that band. Reach for this the moment a slice's three internal gates are green (qa.md pass · review fan-out clear · evaluator floors met). It anchors the Summary to prd.md + ADRs (NEVER a commit-log dump), names the 3-5 highest-risk files as a code-reading checklist, builds the test plan from qa.md's ledger with a REQUIRED ack line for every not-reachable scenario, computes the inverted risk band that decides the slice's fate, and merges on LOW/MEDIUM or stops at an open draft PR on HIGH. It NEVER merges a red or unrun gate, never recomputes a band to clear one, and never deploys. If you are tempted to skip the read-the-code checklist, merge without a passing verify gate, band a diff down so it can land, or "just merge it to move on", use this instead.
---

## Purpose

Stage: **Ship — per-slice workhorse.** A slice ends here, one way or the other.

Source: QRSPI p.2/p.7 — after six months of "don't read the code," Dex's team had to rip out and
replace large parts of their system. The PR is the enforcement point for the **read-the-code**
principle. In this suite it does one more job, and it is the heavier one: **the risk band this skill
computes decides whether the work reaches `main` with nobody having looked at it** (safety rail 1).
LOW or MEDIUM and it squash-merges. HIGH and it stops at an open draft PR. So the band is no longer a
sort key on somebody's queue — it is a fork in the road, and this skill is the only thing standing at
it.

Two consequences worth stating plainly, because they change how carefully this runs:

- **Nobody will catch a wrong band.** There is no downstream reader. The orchestrator reproduces this
  number and never re-derives it, precisely so there is one place to get it right.
- **The PR body is still worth writing on a diff that merges.** It is the durable record of *why* the
  slice exists, what was risky in it, and which scenarios went unproven — searchable long after the
  branch is gone. A merge with no body behind it is a commit nobody can reconstruct the reasoning for.

Three reasons this is its own skill, not a cleanup step inside implement/review:
1. **The code-reading gate is skipped under pressure if it's a footnote.** A dedicated skill with
   fresh focus makes the checklist non-optional.
2. **Banding is a judgement that must not sit next to the pressure to ship.** Whoever wants the slice
   done should not also be the one deciding how closely it gets read.
3. **The internal gates are already closed.** `quality-verification` + the Review fan-out + the
   evaluator floors ran before this skill; `pull-request` lands the result, it is not a second
   evaluation pass.

## When to use / when to skip

**Use** to close a slice: its code is committed on the slice branch and all **three agent-internal
gates are green** — `qa.md` `## Verdict` = pass · the Review fan-out is clear · the evaluator floors
are met (correctness≥8, testing_strategy≥7, plan_adherence≥8, regression_surface≥9).

**Skip / refuse:**
- Any internal gate is not green → **no PR** (route back per `qa.md` / Review findings).
- A security **CRITICAL/HIGH** or a **secret in the diff** → **hard halt, no PR ever** (safety rails 2 and 3, `references/safety-rails.md`); top the report, and for a committed secret fire **PushNotification** + freeze the
  next barrier.
- `depth: lite` — a docs-only or config-only slice still gets a PR, but the code-reading checklist may
  name **fewer than 3** files: name what is actually risky, do not pad.

**Never** merge on a red or unrun gate, push straight to `main` without the branch and its checks, or
trigger a deploy. A deploy is safety rail 7's third call and belongs to nobody in this suite; the
merge rule is safety rail 1 (`references/safety-rails.md`).

## Inputs

Resolve each in order: (1) inline in the prompt, (2) a path in the prompt, (3) the canonical
per-feature/repo path. **Refuse to run, naming the missing input**, if any required value cannot be
resolved from any source.

| Input | Source artifact (path) | Used for |
|---|---|---|
| Verify ledger | `qa.md` (`docs/features/<slug>/qa.md`): `## Behavioral ledger` · `## Verdict` | the **Test plan** + the human-ack lines; `## Verdict` = pass is a hard gate |
| Product anchor | `prd.md` (`## Solution` / `## User Stories`) + referenced **ADRs** by id | the **Summary** "why" — never from commit messages |
| Plan + slice | `plan.md` + the slice row (id · Story-ref · Blocked by; the human title lives in `STATE.md`, not `plan.md`) | the **Diff narration** + the slice id in the title |
| Behavioral contract | `acceptance.md` (scenario ids, e.g. `PWR-A1`) | cross-check the ledger; each `not-reachable` id ⇒ a human-ack line |
| The slice diff | `git diff <base>..HEAD` + `git log --oneline <base>..HEAD` (base = the slice branch's base; `--base <ref>` overrides) | highest-risk-file selection + secret scan + the **blast-radius input to the risk band** (Step 2) — what the diff touches is read off the diff itself, so no upstream skill has to hand it over |
| Evaluator floors (a gate, **not** a `pull-request` input) | **orchestrator-enforced agent-internal gate** — there is no `evaluator` skill in the roster; the orchestrator checks correctness≥8 · testing_strategy≥7 · plan_adherence≥8 · regression_surface≥9 *before* dispatching `pull-request` | the hard refuse-to-run gate below — `pull-request` reads the verdict, it does not compute the floors |

**Refuse-to-run gate (hard):** the resolved `qa.md` `## Verdict` records **pass**, the Review fan-out
is clear, and the evaluator floors are met. Without a passing internal-gate set, `pull-request` opens no PR.
Recovery message names the missing/failing gate and points at `qa.md` / the Review findings.

## Process

### Step 1 — Identify the highest-risk files
Read the diff. Pick the **3-5 files** most likely to hide a subtle correctness defect: new
abstractions, complex logic, side effects, or the largest line-count changes. These become the
reviewer code-reading checklist. "All changed files" is **not** a checklist.

### Step 2 — Compute the risk band (inverted risk report)
The load-bearing addition over cr-pr. **This skill owns the risk-band rule; the rule is stated here and
nowhere else, and every other file points at this step rather than restating it** — a band computed one
way in the producer and described another way in a doc is a band nobody can trust.

Two independent inputs feed it: what the diff **touches**, and how the slice **passed**. The band is the
**higher** of the two.

**Read this step knowing what it decides.** The band is not advice any more — LOW or MEDIUM squash-merges
to `main` at Step 5 and HIGH does not (safety rail 1). Every "when in doubt, band it up" below is
therefore a bias toward *somebody looks*, and every shortcut is a bias toward *nobody ever does*. There is
no reader downstream to catch a number that came out one notch low.

**Input 1 — blast radius: what the diff touches.** Read the diff. Each row below is a fact you settle by
reading it, exactly as the orchestrator's reviewer-trigger rows are, and **any row that fires makes the
band HIGH**:

| The fact about the diff that fires the row | Why it outranks a clean record |
|---|---|
| It changes authentication, authorization, session, or permission logic — the code deciding who may do a thing | the mistake grants rather than denies, and it grants to everyone at once |
| It changes payment, billing, or pricing code — anything that moves money | the money has already moved by the time anyone reads the log |
| It reads, writes, exports, or deletes personal or user data, or changes a schema that holds it | disclosed data cannot be un-disclosed, and deleted data is not restored by reverting the commit |
| It handles a credential — reading, storing, rotating, or transmitting a secret, token, or key | the blast radius is the whole repo and it outlives the slice |
| It carries a destructive or irreversible migration — a dropped column or table, a backfill that cannot be replayed, a bulk delete | reverting the merge does not undo it |
| It changes deploy, rollout, or infrastructure configuration — anything that acts on production the moment it lands | the merge *is* the deploy, so this band is the last gate there is |
| **A scenario in `qa.md` came back `not-reachable`** — a behavior in the contract that nothing proved | the ack line in the PR body is the only place that question gets asked, and a merge closes the PR with it unanswered |

**A row you cannot settle fires.** If reading the diff does not tell you whether it touches one of these,
band it as though it does. Raising a band wrongly costs one closer read by a person who was going to
look at something anyway; leaving it low wrongly puts unread code on `main`, and nothing downstream
re-reports it. This is the opposite
default from the orchestrator's reviewer-trigger table, and deliberately so: an unfired trigger row still
leaves four floor axes reading the diff, while an unraised band leaves nothing.

**Input 2 — the quiet greens: how this slice passed.** Collect from `qa.md` `## Verdict` and the
evaluator result:
- which evaluator floors landed **at the line** (e.g. `regression_surface = 9` exactly);
- qa coverage **derived from the ledger** as exercised ÷ total scenarios (`qa.md` emits no coverage %, only the `## Behavioral ledger`), plus any scenario id classified **not-reachable** there;
- rounds consumed (of the 3 implement→verify→review cycles);
- whether any test or `acceptance.md` line was touched during retries (must be **none** — the
  frozen-artifact invariant);
- whether the declared `regression_surface` narrowed (must be **none**).

None of those → **LOW**. Floors at the line / 3-of-3 rounds / a non-empty "frozen artifacts touched" →
**MEDIUM**. A not-reachable id has already fired a blast-radius row above, so it lands at HIGH via
input 1 rather than here — an unproven behavior is the one thing this suite must never merge quietly.

**Then take the higher input, and name the rows that fired.** A slice that touches auth is HIGH however
clean its record is — that is the whole point of computing blast radius separately, since a high-blast
slice that passed on the first round is exactly the one a floors-and-rounds band would call LOW. The body
lists which rows fired and where, so a person triaging a queue of HIGH PRs can tell an auth change from a
migration without opening a diff. That queue is now short by construction — everything LOW and MEDIUM
already merged — which is exactly why nothing belongs in it that does not need to be there, and why
nothing that does need to be there may be banded out of it.

**A HIGH band never stops the stage and never halts a slice.** Inside a run nothing pauses for high-risk
work — `orchestrator`, *High-risk work is not one of these*, says so — and the band is where that risk
surfaces instead, in a PR that stays put. Do not invent a halt here; a HIGH PR opens like any
other. Surface narrowing and a frozen-artifact edit are the separate case
and should already have HALTED upstream — **if seen here, HALT and open no PR** (gate-erosion).

**A HIGH band is not a HIGH security finding, and the shared word is the trap.** `security-and-hardening`
grades *findings* CRITICAL/HIGH/MEDIUM/LOW, and a CRITICAL/HIGH there is a hard halt with no PR ever (Red
flags below). That is a different scale applied to a different object: a finding says something is wrong,
a band says how much rides on it being right. Auth work done correctly carries a **clean security verdict
and a HIGH band** — that is the normal case, not a contradiction. Read which of the two you are holding
before you act on the word.

### Step 3 — Push the slice branch
```bash
git push -u origin <slice-branch>   # e.g. cluster/C-007 or feat/<slug>; NEVER push to main
```

### Step 4 — Open the PR as a draft, always
Every slice gets a PR, including the ones about to merge. It opens **draft** without exception, because
draft is the fail-closed state: a repo with auto-merge rules cannot sweep up a draft, so nothing lands
before Step 5 has actually looked. `pull-request` never opens one ready.
```bash
gh pr create --draft \
  --title "<type>(<scope>): <slice-id> <description under 70 chars>" \
  --body "$(cat <<'EOF'
## Summary
- <why this slice exists — drawn from prd.md ## Solution / a referenced ADR, NOT commit messages>

## Upstream artifacts
- PRD: [prd.md](<path>)  ·  ADRs: <ADR-007, …>  ·  Structure: [architecture.md](<path>)  ·  Plan/slice: [plan.md](<path>) (<slice id>)
- Acceptance: [acceptance.md](<path>)  ·  Verify ledger: [qa.md](<path>)

## Diff narration
**<slice-id> — <title>:** <what this slice does end-to-end, layer to layer — not a file list>

## Test plan
**Exercised (from qa.md ## Behavioral ledger):**
- <PWR-A1>: <the behavior this test proves>

**Not reachable — REQUIRED human ack, do not leave blank:**
- [ ] <PWR-A3>: <why unreachable in this slice> — human must acknowledge before merge

## Code-reading checklist
**Reviewers: check each file before approving.**
- [ ] `<file 1>` — <one sentence: why highest-risk>
- [ ] `<file 2>` — <one sentence>

## Risk band: <LOW|MEDIUM|HIGH>
- blast radius: <none | auth: `src/auth/session.ts` · user data: `migrations/007_drop_email.sql`>
- floors at the line: <none | regression_surface=9, …>
- qa coverage (exercised/total from qa.md ## Behavioral ledger): <e>/<t>  ·  rounds consumed: <n/3>  ·  frozen artifacts touched (tests · acceptance.md): <none | …>  ·  surface narrowed: <none>
EOF
)"
```
Return the PR URL.

### Step 5 — Land it, according to the band

This is the step that makes the suite autonomous, and the one place an irreversible act happens. Work
it in this order and do not reorder it — each check is cheap and the mistake it prevents is not.

**5a. Wait for the branch's own checks.** `gh pr checks <n> --watch`. Not "assume they will pass", not
"they passed locally". A gate that has not reported is not a gate that passed (safety rail 1). Red, or
still running when the budget runs out → the slice does not land; report and stop.

**5b. Run the code-cold promotion verifier.** A fresh subagent with **no test-write access**, seeing
only `acceptance.md`, the diff, and the running build — never the implementer's reasoning, and never
this skill's. It answers one question: *does this diff do what the contract says, on the running app?*
This is the last independent read before something becomes hard to take back, and it is worth more
now than it was when a person stood behind it. A refusal routes the slice back; it never lowers a band.

**5c. Fork on the band.**

| Band | What happens |
|---|---|
| **LOW** or **MEDIUM** | `gh pr ready <n>`, then `gh pr merge <n> --squash --delete-branch`, then append the `docs/merge-log.md` row below. |
| **HIGH** | Leave it **draft and unmerged.** Mark nothing ready, approve nothing. Return the URL and the band; the run carries on without it. |

**5d. On a merge, append one row to `docs/merge-log.md`** — append only, never rewrite an existing one:

```markdown
## <YYYY-MM-DD> · <slice-id> · <band> · PR #<n>
- **Merged:** <squash sha> onto `main`
- **Diff:** <n files>, +<added>/-<removed>
- **Gates:** qa.md pass · review clean · floors <c>/<t>/<p>/<r> · checks green
- **Assumptions covered:** <A-0NN..A-0NN in docs/features/<slug>/assumptions.md>
- **Blast radius:** <none | the rows that fired>
```

The row exists so somebody arriving cold can get from a commit on `main` back to the reasoning behind
it — the band that let it through, the gates that actually ran, and the ledger range holding the
decisions. `git log` answers none of those, which is why this file is not redundant with it.

**What never happens in this step.** Re-deriving a band because the merge is inconvenient. Merging with
a gate unrun. Marking a HIGH PR ready because "somebody will look anyway". Deploying, releasing, or
publishing — safety rail 7's third call, which no band unlocks.

## PR body anatomy (the design-anchored contract)
Each section earns its place; none is decorative:
- **Summary** = the *why*, traced to `prd.md`/ADRs. A commit-message restatement is a failure.
- **Upstream artifacts** = the links that let a reviewer open the design behind the diff (the PR
  references ADRs by id; it never restates their rationale).
- **Diff narration** = end-to-end prose ("this slice wires the token endpoint and persists the 1-hour
  TTL"), never "changed auth.ts, added test".
- **Test plan** = the `qa.md` ledger, made human-legible — exercised behaviors + the not-reachable
  acks. The agent does **not** invent a scenario↔test map here; it transcribes the ledger.
- **Code-reading checklist** = the 3-5 highest-risk files with a one-line rationale each. This is the
  proof somebody read the code — the gate whose absence cost Dex's team a rip-and-replace (QRSPI p.7).
- **Risk band** = the inverted risk report, and the thing that decides whether anyone sees this at all. It draws
  their scarce attention two ways at once: to what the diff *touches* (the named blast-radius rows), and
  to the *quiet greens* where unattended defects actually ship — both surfaced alongside, not buried
  under, the halts. A band with no `blast radius:` line has not been computed, only asserted.

## Rationalizations
- "The commit messages already explain it." → No. Summary bullets come from `prd.md`/ADRs (the
  *why*), not a `git log` dump.
- "Reviewers can just open the files tab." → The curated 3-5 highest-risk checklist *is* the
  deliverable; an unfiltered diff is exactly what made Dex's team rip-and-replace (QRSPI p.7).
- "`quality-verification` marked one scenario not-reachable; I'll just omit it." → Every `not-reachable` id is a
  **REQUIRED ack line** in the body, *and* fires the blast-radius row that bands the slice HIGH — so the
  slice does not merge and the question survives to be asked. Omitting the line and merging is how an
  unproven behavior becomes an assumed one.
- "All gates passed, I'll open it ready and merge in one go." → Fail-closed: the PR opens **draft**, and
  Step 5 promotes it only after the branch's checks report and a fresh code-cold verifier reads it.
  Collapsing that is gate-erosion, and here it ends on `main`.
- "The band came out HIGH but the diff is small and I'm confident." → Confidence is the input the band
  exists to replace. A HIGH band means somebody looks; producing a number and then acting on a different
  one is the single failure mode this whole step is built around.
- "It's HIGH, but nobody will get to the PR for days, so I'll merge and note it." → Then the band bought
  nothing and the note is read by nobody. Slow is the intended cost of HIGH.
- "A retry tweaked a test to make it pass." → That is a frozen-artifact violation; **HALT**, open no PR.
- "Every gate passed first time, so this is LOW." → Only if no blast-radius row fired. The band is the
  higher of the two inputs, and a clean record is exactly what makes an auth or migration diff *look*
  safe. Read the diff for what it touches before you read the ledger for how it passed.
- "The slice is called `PWR-2 expire stale tokens`, and nothing in the title says auth." → The rows are
  facts about the **diff**, not about the slice title or the plan's description of it. Open the diff.
- "The diff touches auth, so I should halt." → No. A HIGH band opens a PR and the run keeps going;
  nothing pauses for high-risk work. Inventing a halt buries the slice instead of standing it somewhere
  visible, which is the one thing a HIGH band is for.

## Red flags (STOP)
- A security CRITICAL/HIGH or a secret in the diff → **no PR, hard halt**, top the report; a committed
  secret → **PushNotification** + freeze the next barrier (safety rail 2's literal STOP).
- An internal gate (`quality-verification` / Review / an evaluator floor) is not green → **no PR**.
- The `regression_surface` narrowed, or a frozen test / `acceptance.md` line changed during retries →
  **HALT** (gate-erosion); do not ship. Name the artifact in the report — "gate erosion" alone tells
  nobody which guarantee went.
- The diff edits `docs/design.md` → **HALT** (the same gate-erosion, safety rail 4); do not ship.
- About to merge with a check still running, a gate that never ran, or the code-cold verifier skipped →
  **STOP.** An unrun gate is a failed gate (safety rail 1), and this is the irreversible step.
- About to merge a **HIGH** band, mark a HIGH PR ready, or adjust a band so a merge clears → **STOP.**
- About to push straight to `main`, or trigger a deploy, release, or publish → **STOP** (safety rail 7.3;
  no band unlocks it).
- The code-reading checklist is empty, generic, or says "all files" → rewrite before opening.
- About to band a diff without having read it for blast radius, or to leave the `blast radius:` line off
  or blank → **STOP**, compute it. A missing line reads as "none fired", and a slice banded on a line nobody wrote merges. The reader triaging the
  queue has no other channel for it.
- About to halt, hold, or refuse a PR **because** the band came out HIGH → **STOP**. High blast radius
  raises the band; it never stops the stage.

## Verification (ending criteria)
Done when ALL hold:
- [ ] A PR was opened **draft** on the slice branch (never on `main`); URL returned.
- [ ] Step 5 ran in order: checks reported green, the code-cold verifier passed, then the band decided.
      LOW/MEDIUM → squash-merged with a `docs/merge-log.md` row appended. HIGH → still draft, unmerged.
- [ ] The band acted on is the band computed in Step 2. It was not adjusted after the fact.
- [ ] Summary bullets trace to `prd.md`/ADRs; no commit-log dump.
- [ ] Code-reading checklist names 3-5 (or fewer, if `lite`) highest-risk files, each with a one-line
      rationale.
- [ ] Test plan reflects `qa.md` `## Behavioral ledger`; **every** `not-reachable` id has a REQUIRED
      human-ack checkbox.
- [ ] Risk band computed from **both** inputs and attached (LOW/MEDIUM/HIGH): the `blast radius:` line
      names every row that fired and the file that fired it, or reads `none`; the quiet-green line carries
      floors-at-line · qa % · rounds · frozen-artifacts-touched · surface-narrowed. The band is the higher
      of the two, and no diff that fired a row is banded below HIGH.
- [ ] Secret scan clean; build + tests green; diff ≤ 400 LOC.

## Outputs & handoff contract
**Emits: PR** (risk-banded; merged on LOW/MEDIUM, left open and draft on HIGH) — stable body sections
`## Summary` · `## Upstream artifacts` · `## Diff narration` · `## Test plan` (with ack lines) ·
`## Code-reading checklist` · `## Risk band` (`LOW|MEDIUM|HIGH`, carrying its `blast radius:` line).
Anchored to `prd.md`/ADRs. Change a stable section's shape → update the consumer (whoever reads a
standing HIGH PR, plus any release skill) in the same commit.

**Appends to `docs/merge-log.md`** — **one row per merge**, at the end of the file. A row already in it stays
exactly as it stands; this skill only ever adds. Each row is the bridge from a squashed commit on `main`
back to the band that let it through, the gates that ran, and the assumption ledger range the work was
built on. **The band's rule lives in Step 2 above and only there** — the orchestrator's run-terminal
risk report reproduces the bands this skill computed and does not compute its own.

**STATE.md update:** the slice row → `State: ship` then `done`; `Artifacts:` += `PR #<n>` and, on a
merge, the squash sha. `Gate:` → `done` on a merge, `you` on a HIGH band left standing — the gate column
should say whether anything is still owed, and a merged slice owes nothing.

**Handoff (fail-closed promotion):** the PR opens draft and Step 5 promotes it, never this step. The
promotion verifier is a fresh **code-cold** subagent with no test-write access — a NEW checker each
round, seeing only `acceptance.md`, the diff, and the running build — and it runs after the
**integration gate** on the connected DAG component passes.
**Cohesion:** loose feature → each green slice lands on its own as it passes. Tight feature → if any
sibling slice halted, **hold this slice unmerged as a draft PR whatever its band says**. Half a feature
on `main` is worse than half a feature on a branch, because only one of the two can be ignored until
somebody has time.

**Merging is this skill's, deploying is nobody's** — a LOW/MEDIUM merge is safety rail 1; deploy,
release, and publish are safety rail 7's third call, and `ci-cd`/`shipping-and-launch` deploy actions
stay fenced behind it.

## Neighbor skills
- Curating the reviewer's focused context: the `code-review` Review fan-out, whose findings must be
  clear before `pull-request` runs.
- Branch-push / worktree-cleanup lifecycle is owned by the `orchestrator`; `pull-request` executes the
  push, the orchestrator reclaims the worktree.
