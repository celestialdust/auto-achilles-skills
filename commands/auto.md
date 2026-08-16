---
description: Describe an idea, come back to shipped code — the full Ideate → Spec → Plan → Implement → Verify → Review → Ship chain, run end to end without stopping. Asks one batched round of questions at the very start, then never again.
---

The front door of this suite. `/auto <your idea>` runs the whole lifecycle in one go: it asks what it
genuinely cannot infer, once, then designs, plans, builds, verifies, reviews, and lands the work — merging
what passes cleanly and leaving a pull request standing for anything that needs a person's eye.

Everything below already exists as a stage command. This one exists because running them one at a time
reintroduces the thing the suite removed: a person deciding, seven times, that the next stage may begin.

## The chain

```
1  IDEATE     interview-me -> idea-refine                          -> intent.md
              ^ the ONE batched round of questions. Everything after runs silent.
2  SPEC       /spec        (codebase-research -> spec-grilling -> to-prd ->
                            frontend-design -> acceptance || environment ->
                            architecture-design -> spec-review -> auto-sign)
3  PLAN       /plan        (codebase-research pass 2 -> plan-breakdown -> auto-sign)
4  PREFLIGHT  preflight-readiness                                  -> GREEN, or stop
5  BUILD      /orchestrate (waves of Implement -> Verify -> Review -> Ship)
```

Each step's gate is the artifact the one before it emitted, so a stage that did not finish stops the chain
rather than being papered over. Run the steps through their own commands — do not re-derive their process
here, because a second copy of `/spec`'s phase order is a copy that will drift from the first.

## What it asks you, and when

**Once, at step 1, and never again.** `interview-me` puts at most four questions to you in a single
`AskUserQuestion` round — only the ones where a different answer builds a different product. Each carries a
recommended answer. Answer them or don't: unanswered questions take their recommendation, get logged to
`docs/features/<slug>/assumptions.md` banded `costly`, and the chain continues.

That is the trade this suite makes. You spend one round of attention at the front instead of a dozen
sign-offs spread over hours, and you get the decisions back afterwards as a file rather than as prompts.

## What stops it

Three things, and they are the same three everywhere (safety rail 7, `references/safety-rails.md`):
**a credential or account it cannot create, a charge it cannot make, a publish it cannot perform.** Each
ends the affected slice, names exactly what is needed, and lets everything else keep going.

Beyond those, the ordinary halts still apply — a security CRITICAL/HIGH, a secret in a diff, an attempt to
edit a frozen artifact, a spent escalation ladder. All of them **terminate and report**. None of them wait.

A run that stops has not failed silently: `STATE.md` carries the gate flip, `docs/progress.md` carries what
actually ran, and the final report names what stopped and where.

## What you read afterwards

In this order, and none of it is long:

1. **The run report** — halts first, then any HIGH-band PR left standing, then what merged.
2. **`docs/features/<slug>/assumptions.md`** — every decision the chain made on your behalf, sorted with
   `costly` first, each with its argument and how to unwind it. This is the file that replaces watching.
3. **`docs/merge-log.md`** — what landed on `main`, under which band, with which gates green.

## Notes

- **Where the work lands.** A slice whose gates are all green and whose risk band is LOW or MEDIUM
  squash-merges to `main`. A HIGH band opens a draft PR and stops there. Nothing merges on a gate that did
  not run (safety rail 1).
- **Resuming.** `/auto` on a repo mid-flight reads `STATE.md` and picks up at the stage the board says it is
  at. It never re-runs a finished stage, and it never restarts a slice sitting at gate `you` before the
  reason it stopped is resolved.
- **No `STATE.md` yet?** Run `/setup` first — `project-setup` scaffolds the board, the records, and the
  glossary this chain writes into. `/auto` will route you there rather than inventing them.
- **Not for throwaway work.** A spike or a bake-off you intend to delete goes to `/gauntlet-loop`, which
  skips every gate on purpose. "Quick" is a tone, not a scope — see `using-agent-skills`, *Deciding the
  fast path*.
- **Deploying is still yours.** The chain ends at merged code. `shipping-and-launch` writes the release
  runbook; running it is safety rail 7's third call.
