---
description: Run the build AFK — the autonomous wave-parallel DAG executor that drives every slice through Implement → Verify → Review → Ship, landing each one by risk band: squash-merged to main on LOW/MEDIUM, left as an open draft PR on HIGH.
---

Invoke the **orchestrator** skill — THE autonomous wave-parallel DAG runner. It reads the whole board, sorts the slice DAG into topological waves, runs each wave's ready slices in parallel (one worktree per slice, disjoint files only), and lands each slice by its risk band — squash-merged to `main` on LOW/MEDIUM with a `docs/merge-log.md` row, left standing as an open draft PR on HIGH.

## Mode

Fully autonomous — this is the build span (Implement → Verify → Review → Ship). Ideate, Spec, and Plan run autonomously upstream and auto-sign their artifacts; this runs the build with **no halt of any kind** and **merges only what actually passed every gate** (safety rail 1). Sequential execution is just the degenerate case (a wave of one) — still gets a worktree, the gates, and the TERMINAL barrier.

Per ready slice, the orchestrator runs **Implement → Verify** — `incremental-implementation` (applies `test-driven-development`) → `quality-verification`, both per slice (behavioral acceptance is a per-slice property). Once every ready slice clears Verify, it runs **one aggregate Review fan-out over the whole wave**: the same `code-review` + `code-simplification` + `security-and-hardening` + `performance-optimization` axes (each fresh code-cold), but **once over the union of the wave's diffs** rather than once per slice — the token-cost win. Each finding is attributed to its owning slice by file (the disjoint-file guard makes this unambiguous); a finding sends only its owning slice back to Implement→Verify and re-reviews only that slice. Then **evaluator floors + `pull-request` (DRAFT)** close out each slice.

## Notes

- **Needs** a feature on `STATE.md` carrying **slice rows with a `Blocked by` column**, a GREEN `preflight-readiness` verdict, and the auto-signed `acceptance.md` + `plan.md` slices with file-ownership. The feature reads `feature: plan` on a first run — that is where `plan-breakdown` leaves it — or `feature: building` on a resumed one. **Check for slice rows, not for a token:** a board with no slice rows means Plan is unfinished, and the run says so and stops rather than inventing a DAG.
- **A failing slice gets repaired before it gets reported.** It climbs the orchestrator's *escalation ladder* — the error in context, then root-cause, then a different route to the same contracted outcome, then a smaller slice — and halts only when those are spent. Each rung is a different tactic; repeating one does not spend a rung, and an identical failure twice promotes to the next rung rather than ending the slice. What reaches you is what four repairs could not settle, with what each tried.
- Frozen artifacts (`acceptance.md`, RED tests, each slice's `Regression surface`) are immutable under retry — weakening a gate to go green is a HALT, not a pass. The HALT ends that slice, not the run. That holds on every rung: the ladder changes how an outcome is reached, never what the outcome is.
- `docs/design.md`, the repository's decided look, is read-only rather than frozen and is covered by the same rail. Moving it so a built surface matches is the same HALT, retry or not; only `frontend-design` writes that file.
- Terminal state per slice is a merge (LOW/MEDIUM, gates green) or an open draft PR (HIGH). Auto-deploy is out of scope — deploying is safety rail 7's third call, and no band unlocks it.
