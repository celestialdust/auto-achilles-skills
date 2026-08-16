---
description: Front door for a fresh idea — interview to surface intent, then diverge/converge into a framed concept. Produces intent.md.
---

Ideate stage (the first stage of Ideate → Spec → Plan → Implement → Verify → Review → Ship). This is the one stage that asks a person anything, and it asks once.

Invoke the `interview-me` skill, then the `idea-refine` skill.

1. `interview-me` — optional front door. If the ask is underspecified (no "for whom" / "why now"), run the one-question-at-a-time interview to surface the underlying intent before any framing. Skip straight to step 2 only when the intent is already clear.
2. `idea-refine` — diverge then converge on the framed idea, and pin down an explicit "Not Doing" list so scope is bounded from the start.

## Notes

- This is an exploratory stage: think and frame, do not plan tasks or write code. `interview-me` asks one batched round of at most four questions and then proceeds on its own recommendations — it never loops and never blocks.
- Terminal artifact: `intent.md`. Hand off to `/spec` once the idea and its "Not Doing" boundary are agreed.
