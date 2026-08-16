---
description: Turn the spec into a concrete plan — survey again against the aspect the signed decisions point at, then plan-breakdown into vertical slices and a dependency DAG.
---

Invoke the **plan-breakdown** skill — the planner that turns the locked spec into vertical slices and a dependency DAG.

## Mode

Plan is **autonomous**, like every stage here. This command produces `plan.md` + the slice DAG; it does NOT write code. It auto-signs the plan after a code-cold grading pass and hands the board to `/orchestrate`.

## Process

1. **Survey again, scoped to what the decisions now point at.** `research.md` already exists — `codebase-research` ran at the head of /spec so the ADRs were decided against the codebase as-is, and `plan-breakdown` refuses without it. Run `codebase-research` a **second pass** here, before slicing. That pass is expected, not exceptional, and `codebase-research` gives the structural reason. **Name the aspect** the signed decisions select and keep that statement with the work; that scope is what stops the pass re-walking ground `research.md` already maps, which is refused. Read the `## Walked` section of each pass-1 axis file under `docs/features/<slug>/research/` to see what was already searched — a dead end costs as much to walk twice as once. A different aspect, not a second opinion.
2. **plan-breakdown** — slice the work vertically (one complete path per slice, not horizontal layers), order the slices into a dependency DAG, and give each slice acceptance-anchored done-criteria. `codebase-design` and `api-design` are referenced disciplines, not sequential stages: they own no artifact of their own — what they produce lands in a file another skill owns. Each states where it runs and who dispatches it; there are more dispatch sites than this line could keep true. The structural choices therefore arrive already made and recorded in `docs/adr/`; Plan elaborates them into signatures, field lists and slices rather than reopening them.
3. Grade the plan + DAG code-cold with a fresh subagent that did not write it, fix what comes back, then auto-sign. Write `plan.md` — the map: goal, an architecture overview pointing at `architecture.md`, the slice table, risks, open questions — plus one `plan/<slice-id>.md` beside it per slice, holding that slice's concrete steps.

## Notes

- Requires the locked spec artifacts (`prd.md`, `acceptance.md`) and `research.md` from /spec. If none exist, stop and tell the user to run /spec first — do not invent requirements, and do not paper over a missing survey by running one here.
- Reads the auto-signed structure too — this feature's `architecture.md`. Slices sit inside the modules and behind the seams those name; a plan that moves a boundary Spec settled says so in `## Open Questions` and logs the entry, or does not move it.
- `plan.md` + `plan/` is the handoff to **/implement** (one thin slice at a time) or **/orchestrate** (the autonomous wave-parallel DAG runner to open draft PRs). Plan itself stays read-only.
