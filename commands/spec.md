---
description: Design the product before any code — survey the codebase, walk the design tree answering its own questions, then harden the bundle code-cold and auto-sign it in one act.
---

Spec runs in five phases, grouped by **who acts** — not by which artifacts share an input, because information dependency says what cannot be parallel, not what belongs together.

```
1  SURVEY   agent             the goal-blind survey
2  DESIGN   agent, one pass   grilling -> the PRD -> the UI exploration (UI only)
3  DRAFT    agent, parallel   acceptance || environment, then the structure pass
4  HARDEN   agent, code-cold  spec-review reads the whole draft bundle
5  SIGN     agent             close architecture.md §8, then flip every artifact to auto-signed at once
```

Nobody is watching any of it. Every fork the design tree turns up is answered from the skill's own recommendation and written to `docs/features/<slug>/assumptions.md` (`references/auto-answer.md`) — that ledger, read afterwards, is what replaces the sitting this stage used to hold.

**Phase 4 is the load-bearing one.** With no person reading the bundle, `spec-review` is the only independent pass the spec ever gets, and the `auto-signed` status in phase 5 is a claim that it ran clean. Signing without it signs on nothing.

Each phase runs through its owning skill:

- codebase-research — the goal-blind survey of the repository as it is today, scoped by intent.md. It writes research.md; every decision below is taken against it, not against recollection.
- spec-grilling — the spine of the stage. It turns the locked idea (intent.md) into the design: architectural decisions (docs/adr/) and CONTEXT.md, and it refuses to run without research.md. Its tree carries a structural branch — which parts earn their existence, what has to be swappable, what a consumer of the feature's surface may depend on. It fans out `codebase-design` / `api-design` variants on a load-bearing structural question; batches the rest as one-line defaults.
- to-prd — the light dual-audience PRD (prd.md), product-altitude, referencing the ADRs.
- frontend-design — only where the feature decides what something looks like. `frontend-design`'s own *When to use / when to skip* states that test in full, with the cases that decide a borderline one; read it there rather than judging from this line. Where it applies: explore variants, then commit a prototype + design contract. On the repo's first UI surface it also writes docs/design.md, the decided look every later surface inherits. `frontend-design` runs in Spec after `to-prd` and **before `acceptance-criteria` and `environment-manifest` run** — not merely before they are signed. Exploring an interface surfaces behaviour a `prd.md` omits (the empty state, the failed save), and that has to reach `acceptance.md` while it is being written rather than after it exists.
- acceptance-criteria and environment-manifest — the behavioral Given/When/Then contract (acceptance.md) and the typed-kind manifest (environment.md: kinds only, no values, no commands). They run in parallel: one shared input, neither reads the other, disjoint files.
- architecture-design — runs against a draft `acceptance.md`; the two sign together. Its §8 collects every question the code-cold sweeps raised, each with a recommended answer, and closes them after `spec-review` returns — the rows stay in the file as the record of which structural forks this feature had. `architecture-design` reconciles, grades, and renders: it traces every `acceptance.md` scenario through the structure, records the invariants, has what it wrote graded code-cold, and cites the decisions taken during `spec-grilling` rather than taking them itself. It writes architecture.md and the committed architecture.html page.
- spec-review — last: a fresh, code-cold agent hardens the whole draft bundle. It fixes rather than complains, flags contestable judgment inline and in the ledger, and signs nothing itself — each artifact's owning skill flips its own status once this pass comes back clean.

`codebase-design` and `api-design` are referenced disciplines, not sequential stages, and own no artifact of their own — what they produce lands in a file another skill owns. Each states where it runs and who dispatches it; there are more dispatch sites than this line could keep true.

## Mode

Spec is autonomous end to end. Nothing here waits, and nothing asks — `interview-me` at Ideate already spent the one batched round this suite allows, so a question arriving here is answered from its own recommendation and logged. Produce the spec artifacts only — do NOT start implementing.

## Notes

- Upstream: reads intent.md from /ideate — it is what scopes the survey. If no intent exists, pin the idea down with the user first (an inline one-paragraph outcome is enough to scope codebase-research), then survey, then grill.
- Downstream: the auto-signed bundle + ADRs + CONTEXT.md + assumptions.md feed /plan. Do not cross into planning here. research.md carries over too, as pass 1 — /plan runs codebase-research again over the aspect the recorded decisions point at.
- The artifact filenames (intent.md, research.md, prd.md, acceptance.md, environment.md, architecture.md, architecture.html, CONTEXT.md) are the spec→plan contract — keep them exact.
