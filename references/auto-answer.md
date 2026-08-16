# Auto-answer

How a question gets answered when there is nobody to ask, and where the answer is written down so
that being wrong stays cheap.

Every skill in this suite inherits its interview from `auto-achilles-skills`, where a person sat in front
of it. The question trees are unchanged and deliberately so — the work of deciding *what to ask* is
the work of designing the thing, and an agent that skips the question does not skip the decision, it
just makes it silently and leaves no trace. What changed is only the last step: the question is
generated, the options are laid out, the recommendation is argued for, and then **the agent takes the
recommendation and keeps going** instead of stopping to have it confirmed.

This is the single edit that turns the human-owned front half of the lifecycle into an autonomous
one. Everything else in this file exists to make that edit survivable.

---

## 1. The rule

Where a skill in `auto-achilles-skills` says *ask the person*, this suite:

1. **Generates the question anyway** — same options, same tradeoffs, same recommended answer. Skipping
   this step is not a shortcut, it is the failure mode: an unasked question gets answered by whatever
   the model happened to be pattern-matching that turn, and nobody can tell afterwards that a fork
   was ever there.
2. **Takes the recommended option.** Not a fresh judgement — the one the skill's own reasoning
   arrived at. If the recommendation and the pick differ, the recommendation was wrong and the
   argument for it needs rewriting, not overriding.
3. **Writes one ledger entry** to `docs/features/<slug>/assumptions.md` (§4) before moving on.
4. **Continues.** No pause, no summary, no check-in.

The exception is narrow and closed: a question that lands on one of the **three human calls** —
credentials and accounts, spending money, publishing to the public — stops the run and reports, per
safety rail 7. Those three are the whole list.

## 2. Why the recommendation and not a fresh call

A recommendation is an argument the skill already made under the constraint that a person would read
it. That constraint is doing real work: it forces the reasoning into the open, where it can be
checked against the research, the constraints in `intent.md`, and the terms in `CONTEXT.md`. A fresh
call made in the moment of answering has none of that — it is the same model, one paragraph later,
with the argument left out.

So the recommendation is not a default to fall back on. It is the *output of the deliberation*, and
taking it is what makes the deliberation load-bearing rather than decorative.

## 3. When there is no defensible recommendation

Sometimes the skill reaches a fork and cannot argue for either side. That is not a coin flip and it
is not an escalation — **it is a gap in the evidence**, and the fix is to go get the evidence.

In order:

1. **Read more of the codebase.** Most undecidable forks are undecidable because the survey did not
   open the file that settles them. `codebase-research` runs again, scoped to the fork.
2. **Build the smallest thing that decides it.** A throwaway spike, a query against the real schema, a
   ten-line prototype of both branches. Cheaper than being wrong, far cheaper than waiting.
3. **Take the reversible branch.** If evidence genuinely will not settle it, pick the option that is
   cheapest to undo and say so in the ledger entry's reason. Optionality has value when you are
   guessing.

An agent that escalates an undecidable design fork has mistaken *hard* for *not mine*. The three
human calls are things the agent physically cannot do. A design fork is not one of them.

## 4. The ledger

One file per feature, at `docs/features/<slug>/assumptions.md`, appended to and never rewritten. It
is the entire audit surface of the autonomous front half — everything a person would have decided,
in the order it got decided, with the argument attached.

```markdown
---
feature: <slug>
---

# Assumptions

## A-001 — <the question, as a question>

- **Stage:** ideate | spec | plan | implement
- **Asked by:** <skill name>
- **Options:** <option A> / <option B> / <option C>
- **Taken:** <the option taken>
- **Because:** <the argument, in one or two sentences, citing the evidence that decided it>
- **Reversal cost:** cheap | costly | one-way
- **Unwinds by:** <what a person does to take the other branch, concretely>
- **Status:** standing | overridden by <human, date> | invalidated by A-0NN
```

### Reversal cost is a sort order, not a gate

`cheap` / `costly` / `one-way` says **how hard a person should look**, exactly as the risk band on a
pull request does. None of the three stops anything mid-run, and reading `one-way` as a halt is the
same category error as reading a HIGH risk band as a halt (safety rail 3 names that trap).

The band is about the code, not about confidence:

- **cheap** — a string, a sort order, a default value, a component's internal layout. Changing it
  later touches one file and no callers.
- **costly** — a schema shape, a module seam, a dependency added, a public route's contract. Changing
  it later means a migration or a sweep of callers.
- **one-way** — genuinely cannot be unwound. On a pre-launch indie repo almost nothing qualifies; the
  things that actually do are the three human calls, and those never reach the ledger because they
  stop the run first. If you are about to write `one-way`, check that it is not really `costly` with
  a tedious migration attached, and check that it is not really safety rail 7.

Sort the ledger by band when it is surfaced, so the reader's attention lands on `costly` first.

### Where the ledger gets read

The point of writing it down is that somebody reads it, and the design is that they read it **once,
after, instead of forty times, during**:

- `pull-request` reproduces every `costly` entry made since the last merge in the PR body, under
  *Assumptions taken*. `cheap` entries are linked by path, not reproduced — a body nobody finishes
  reading is the same as no body.
- `docs/merge-log.md` records the ledger range covered by each merge, so a person picking up a repo
  cold can find the decisions behind any commit.
- `handoff` references `assumptions.md` by path and never copies it, per the same rule that governs
  every other artifact.

## 5. Overriding, later

A human who disagrees with A-017 does not edit A-017 — the ledger is append-only and a rewritten
entry destroys the only record that the original call was ever made.

Instead: append a new entry that names the old one, flip the old one's `Status:` to
`overridden by <human, date>`, and re-derive downstream. **Re-derivation is the expensive part and it
is not optional.** An assumption is load-bearing by construction — later stages built on top of it —
so overriding one without walking its dependents leaves the artifacts agreeing with a decision that
no longer holds. Grep the ledger for entries whose `Because:` cites the overridden one, and re-run
the stage that produced them.

## 6. What this does not license

Auto-answering is a rule about **questions the skill was already going to ask**. It is not a general
permission to decide faster or to skip a step whose output a later stage reads.

It does not touch:

- the frozen artifacts (safety rail 4) — auto-signing an `acceptance.md` is not the same as being
  free to edit it once a test is red
- maker ≠ checker — the checker is now the *only* independent read the work gets, so it matters more
  here than in the suite this was adapted from, not less
- test-first ordering, one-writer-per-file, or the secrets rail
- the three human calls in safety rail 7

## 7. How a skill cites this

Name it, do not restate it: *"take the recommended option and log it (auto-answer §1)"*. The reasoning
lives here; a copy inside a skill is a copy that drifts, and then a reader has two versions of the
rule that decides everything and no way to tell which is current.
