---
name: interview-me
description: Extracts what the user actually wants instead of what they think they should want — in ONE batched round of at most four questions, each carrying a recommended answer, then proceeds on the recommendations for anything left unanswered. This is the suite's single human touchpoint for intent, and the only skill that asks a person anything: use it the moment someone describes an idea, when an ask is underspecified ("build me X" without "for whom" or "why now"), when they invoke it ("interview me", "grill me", "stress-test my thinking"), or when you catch yourself about to silently fill in ambiguous requirements before any plan, spec, or code exists. It NEVER loops question-by-question and NEVER blocks — an empty room means take the recommendations, log them, and keep going.
---

# Interview Me

## Overview

**Stage: Ideate.** It runs before any artifact exists, so it interviews rather than reads — `intent.md` is what it writes, not what it consumes.

What people ask for and what they actually want are different things. They ask for "a dashboard" because that's what one asks for, not because a dashboard solves their problem. They say "make it faster" without a number to hit.

The cheapest moment to find this gap is before any plan, spec, or code exists. Once you've started building, switching costs are real, and the user will rationalize the wrong thing into a "good enough" thing. The misfit gets locked in.

This skill closes the gap before it costs anything. The other Define-phase skills assume you already know roughly what you want: `idea-refine` generates variations from an idea, `spec-grilling` writes the requirements down, `doubt-driven-development` stress-tests a plan after you've drafted one. Interview-me is the part before all of those: one batched round of the few questions whose answers change what gets built, each carrying your best guess, and then the work proceeds whether or not anybody answers.

## When to Use

Apply this skill when:

- The ask is missing at least one of: **who** the user is, **why** they want it, what **success** looks like, what the binding **constraint** is
- The request is conventional rather than specific ("build me X", "make it faster") and you can't unpack the convention without guessing
- You're tempted to start with assumptions you haven't surfaced
- The user hasn't said which value they're optimizing for when two reasonable ones are in tension (simplicity vs. flexibility, cost vs. speed)
- The user explicitly invokes: "interview me", "grill me", "before we start, are we sure?", "stress-test my thinking", "what am I missing?", "quiz me"

**When NOT to use:**

- The ask is unambiguous and self-contained ("rename this variable", "fix this typo")
- The user has explicitly asked for speed over verification
- Pure information requests ("how does X work?", "what does this code do?")
- Mechanical operations (renames, formats, file moves)
- You can already predict how the person would answer every question you would ask; re-read *The confidence floor* below before assuming you can

## Loading Constraints

This skill is the **one place in the suite that asks a person anything**, and it is deliberately the
only one. Everywhere else, a question is answered from the skill's own recommendation and logged
(`references/auto-answer.md`). Here it is worth asking, once, because intent is the single input the
agent has no evidence for: the codebase cannot tell you who the thing is for or why it matters now.
Every other question in the lifecycle *is* answerable from evidence, which is why every other skill
answers its own.

**It still never blocks.** In a non-interactive context — CI, a scheduled run, `/loop`, a resumed
autonomous run — the questions get asked into the transcript, the recommended answers get taken, and
each becomes a ledger entry banded `costly`, because a wrong read of intent is the most expensive
thing this suite can be wrong about. Then the run proceeds. Stopping to wait would be worse: it turns
an idea somebody typed into a session that never finishes.

## Inputs

interview-me is the **front door** of the suite and the first link in the artifact chain, so it
consumes no prior artifact — only the user's prompt.

**Consumes:**
- A raw idea or underspecified ask, stated in the user's prompt. That is the only required input.

**Refuse-to-run condition:** none. This skill has no upstream artifact and no reason to refuse — the
prompt is the input, and an underspecified prompt is precisely what it is for.

**Optional front door:** running interview-me is optional. The user MAY skip it and open
`spec-grilling` directly with a prompt that already contains the idea. When interview-me runs, it owns
`intent.md`; when it is skipped, `spec-grilling` accepts the raw idea instead.

## The Process

### Step 0: Calibrate, then scan for blind spots

Two quick moves before the first question — both exist to grow the map beyond what the user brought:

1. **Calibrate depth.** Infer from the prompt which parts of the ask the user knows well and which they know nothing about. Familiar territory → compress: fewer questions, skip the scan below. Novel territory → invest: the full process, scan included. Discovery effort should follow ignorance, not habit.

2. **Blind-spot scan (novel territory).** The interview can only interrogate what's already on the user's map — their unknown unknowns are, by definition, not on it. So scan the territory first: the codebase (if one exists), prior art, adjacent constraints, the domain itself. Present a short **blind-spot brief** — 3–5 things the user likely hasn't considered that would change the ask if true. Then build the question set against the grown map. Technique details: `references/finding-unknowns.md`.

The scan matters more here than it did when this was a loop. A loop could recover from a bad first question by asking a better second one; a single round cannot. The scan is what buys the one round its aim.

### Step 1: Hypothesize, with a confidence number

Before asking anything, write down your current best read of what the user wants in **one sentence**, plus an honest confidence number (0–100%):

```
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and "dashboard" was the convention that came to mind.
CONFIDENCE: ~30% — missing: who it's for, what "metrics" means in context, and what success looks like
```

The number forces honesty. If you wrote down a high number but can't actually predict the user's reactions to the next three questions you'd ask, the number is wrong. Start at the confidence level you can defend.

When confidence is below ~70%, append a brief reason on the same line — what's still unresolved or missing. This tells the user exactly what the interview needs to surface, and prevents the number from being a vague signal.

### Step 2: Ask the whole round at once — at most four questions, each with a recommendation

One round, via `AskUserQuestion`, at most four questions, each carrying options and a recommended
answer with the reasoning that produced it. Then move on, whatever comes back.

**Which questions earn a slot.** Only ones where a different answer produces a *different product*.
Test each candidate: write down what you would build under each option, and if the builds are the same,
the question was never a question — take the default silently. The four slots are the scarcest thing
in this suite, so spend them on who it is for, what problem it solves, what success looks like, and the
binding constraint. Not on library choices, file layout, or anything `codebase-research` will settle.

**Attach a recommendation to every one, and mean it.** The recommendation is what gets taken if nobody
answers, so it cannot be a placeholder. It also does the work it always did: a person reacts to a wrong
guess far faster than they compose an answer from nothing, and committing to a hypothesis you can be
visibly wrong about is what keeps the round honest rather than a survey.

**Why a batch here, when the original skill argued hard for one at a time.** That argument was right
about what it was measuring — batches do flatten framing, and the third question really does depend on
the first. It assumed something this suite cannot: that the person will still be there for question
four. They will not be, and a loop that stalls on question two has extracted less than a batch of four
blunt ones. So the trade is deliberate, and the compensation is the blind-spot scan above plus the
willingness to be wrong in writing.

**A polite user who agrees with everything** is the failure mode either way. Recommend in a direction
you expect pushback on at least once, so agreement carries some information.

### Step 3: Listen for "want vs. should want"

The most dangerous answers are the ones where the user says what a thoughtful answer *sounds like* rather than what they actually want. Watch for:

- Answers that pattern-match best-practice talk ("I want it to be scalable", "clean architecture") without specifics
- Answers that defer to convention ("the way most apps do it", "the standard approach")
- Phrases like "I should probably…", "I think I'm supposed to…", "good engineering practice says…"
- Buzzwords as goals — when "modern", "scalable", "robust" are the answer instead of a specific outcome

When you hear these, the question to ask is:

> *"If you didn't have to justify this to anyone, what would you actually want?"*

That single question often does more work than the previous five.

### Step 4: Restate intent in the user's own words

When your confidence is high, write back what you now think the user wants. Keep it tight (5–8 lines), use their language where possible, and structure it so the user can confirm or correct line by line:

```
Here's what I now think you want:

- Outcome:      <one line>
- User:         <one line — who benefits>
- Why now:      <one line — what changed>
- Success:      <one line — how we know it worked>
- Constraint:   <one line — the binding limit>
- Out of scope: <one line — what we're explicitly not doing>

Yes / no / refine?
```

Including "Out of scope" is non-negotiable. Half of misalignment is silent disagreement about what is *not* being built.

### Step 5: Record, do not wait for a yes

There is no confirmation gate. Write `intent.md`, write one ledger entry per question, and hand off.

- **Answered questions** are facts. Record the answer; no entry needed for a decision a person made.
- **Unanswered questions** — no reply, "whatever you think", "sounds good", or a non-interactive
  context — take the recommendation and write an entry banded **`costly`**. Nothing about intent is
  cheap to reverse: it is upstream of every artifact in the chain, so an override means re-deriving the
  lot (`auto-answer` §5). Band it honestly so it sorts to the top of what a person reads.
- **Never re-ask.** A second round is the loop this skill exists to not be.

The restated intent from Step 4 still gets written out — not as a gate, but because a person who reads
`assumptions.md` later needs to see what was understood, not only what was decided.
- "Sure, let's go." → Often a polite exit, not an endorsement. Same follow-up.
- Silence. → Not a failure and not a reason to re-ask. It means the recommendations stand; log them.

If a correction arrives, fold it in and restate once. Do not open a second round.

### The confidence floor

The old test — *can I predict the reaction to the next three questions?* — was a stop condition for a
loop, and there is no loop now. It survives as a **selection** test, applied before the round rather
than after each turn:

> *For each candidate question, can I predict the answer?*

Predictable → cut it and take the default; a question you can already answer spends one of four slots
on nothing. Unpredictable and the answers build different things → it earns a slot.

The floor still holds and now fires earlier: if you cannot predict the answer to *most* of what you
would ask, the ask is missing something foundational, and four questions will not recover it. Say so
in the restate and band the resulting entries `costly`, so the thinness is visible in
`assumptions.md` rather than buried under an intent stated with false confidence.

## Output

The output is a **written statement of intent** — the restate from Step 4, saved to
`docs/features/<slug>/intent.md` — plus one `assumptions.md` entry per question the person did not
answer. Specs, plans, and task lists are downstream and consume both.

**Always save; never offer to.** Everything after this runs with nobody watching, so an intent that
lives only in a transcript reaches no stage. Anything the person stated as a constraint goes into
`intent.md`'s Constraints section verbatim — a constraint mentioned in conversation and not written
down is a constraint the run will violate.

## Example

A short before-and-after.

**Without `interview-me`:**

```
User:  build me a dashboard for our metrics
Agent: <starts proposing chart libraries and layouts>
```

The agent has assumed: who it's for, what metrics, what "for our team" means, what success looks like. None of these are stated. Every assumption is a place the user can later say "that's not what I meant."

**With `interview-me`:**

```
User: build me a dashboard for our metrics

Agent:
HYPOTHESIS: You want a way to answer "how are we doing?" in standup, and "dashboard" came to mind because that's the conventional answer.
CONFIDENCE: ~30% — missing: who it's for, what "metrics" are, and what success looks like

Q:     When you say "how are we doing?", who's asking — you alone, the engineering team in standup, or up the chain (e.g., your manager, an exec, a board)?
GUESS: engineering team in standup, because "we" usually scopes that way and standups are where this question gets asked. If it's for execs the metrics and the framing change a lot.

User: It's actually for me. I keep losing track of which experiments are running and what their early signal looks like.

Agent:
Updated read: not a team dashboard at all. It's a personal experiment tracker. Confidence: ~60% — still missing: what "early signal" means and what done looks like.

Q:     Is the gap that you don't know which experiments exist, or that you can't see their results in one place?
GUESS: the second one. You have a list of experiments somewhere, but their results live in five different tools, and reconciling them by hand is what you're tired of.

User: First one actually. I literally don't have a list. They're spread across different docs.

Agent: <continues>
```

Two questions in, the agent has discovered the actual ask isn't "a dashboard." It's "a list." Different artifact, different scope, different work. The dashboard would have been wrong.

## Interaction with Other Skills

- **`idea-refine`**: downstream. If the confirmed intent is "I want X but I don't know how to scope it," hand off to `idea-refine` to generate variations against the now-explicit intent.
- **`spec-grilling`**: downstream. If the confirmed intent is concrete ("I want X for Y users with Z success criteria"), hand off to `spec-grilling` to write it down.
- **`plan-breakdown`**: two hops downstream of this skill (after the spec).
- **`doubt-driven-development`**: opposite end of the timeline. Interview-me is pre-decision intent extraction; doubt-driven is post-decision artifact review. Both catch divergence, but at different moments.
- **`source-driven-development`**: orthogonal. Interview-me clarifies what the user wants; SDD verifies framework facts. They don't compete.

## Common Rationalizations

| Rationalization | Reality |
|---|---|
| "The ask is clear enough" | If you can't write the user's desired outcome in one sentence right now, the ask isn't clear. Run Step 1 before deciding. |
| "Asking too many questions wastes their time" | Time wasted by 4–6 targeted questions is small. Time wasted by building the wrong thing is enormous, and the user is the one bearing that cost. |
| "I'll figure it out as I build" | Switching costs after code exists are 10x what they are now. Discovery during implementation is rework. |
| "They said 'whatever you think,' so I should just decide" | "Whatever you think" is delegation, not decision. Re-ask with two concrete options as a choice. |
| "I should give them several options to pick from" | Options work when the user knows what they want and is choosing between trade-offs. They don't know what they want yet. Listing options widens the search; asking narrows it. |
| "If I attach my guess, I'm leading them" | Leading is the point. Reacting is faster than generating from scratch. The risk is sycophancy, not leading; mitigate by being visibly willing to be wrong. |
| "We've talked enough, I get it" | Test it: can you predict their reaction to the next three questions? If not, you don't get it yet. |
| "The user said yes, we're done" | If the yes followed a vague restate or an open-ended "sounds good," the yes is hollow. Restate concretely and re-confirm. |

## Red Flags

- Three or more questions in a single message: that's batching, not interviewing
- A question without your hypothesis attached: that's surveying, not committing
- Accepting "whatever you think is best" as a terminal answer
- Producing a spec, plan, or task list before the user has explicitly confirmed your restate
- Questions framed as "what would be best practice?" instead of "what do you actually want?"
- The user gives a sophistication-signaling answer ("scalable", "clean", "modern") and you accept it without probing whether it's what they actually want
- Three or more rounds without your confidence visibly rising: you're asking the wrong questions, step back and reframe
- A confidence number below ~70% with no reason attached: the user can't help close the gap if they don't know what's missing
- Saving the intent doc before the user has confirmed (the doc itself implies a yes the user didn't give)
- Skipping the "Out of scope" line in the restate (silent disagreement about non-goals is half of misalignment)
- Interviewing a novel ask with zero territory scan — you're interrogating the user's map and calling it discovery
- Spending a full round on a question a stated default would have answered

## Verification

After applying interview-me:

- [ ] Depth was calibrated up front; a blind-spot brief was presented for novel territory
- [ ] An explicit hypothesis with a confidence number was stated in the first turn
- [ ] Every confidence number below ~70% was accompanied by a one-line reason (what's still unresolved or missing)
- [ ] One round of at most four questions went out, each with options and a recommended answer, and no second round followed
- [ ] At least one "what would you actually want if you didn't have to justify it?" probe ran when the user gave a sophistication-signaling OR convention-signaling answer
- [ ] A concrete restate (Outcome / User / Why now / Success / Constraint / Out of scope) was written back to the user
- [ ] `intent.md` was written unconditionally, with every stated constraint carried into Constraints verbatim
- [ ] Every unanswered question became an `assumptions.md` entry banded `costly` — none was dropped, and none was re-asked
- [ ] Every question that survived selection was one whose answers build different things
- [ ] Any handoff to a downstream skill (`idea-refine`, `spec-grilling`) was framed in terms of the confirmed intent, not the original underspecified ask

## Outputs & handoff contract

**Emits:** `intent.md`, per-feature, at `docs/features/<slug>/intent.md`. interview-me **owns** this
artifact. Write it only after the user gives an explicit "yes" in Step 5 — never before (saving
early implies a yes the user didn't give; see §"Red Flags").

**Stable sections** (consumers read these cold — keep the heading names exactly):

- **Outcome** — one line: what changes in the world.
- **User** — one line: who benefits.
- **Why** — one line: what changed / why now.
- **Success** — one line: how we know it worked.
- **Constraints** — the binding limit(s).
- **Out-of-scope ("Not Doing")** — what is explicitly NOT being built.

These are the registry stable sections for `intent.md`. The Step-4 restate's user-facing labels
("Why now", "Constraint", "Out of scope") map onto them directly — write the saved file with the heading
names above so downstream skills can consume it cold.

**Downstream consumers:**
- `idea-refine` (Ideate) **shares this same `intent.md`** — it refines in place (divergent/convergent +
  the "Not Doing" list); there is no separate one-pager.
- `spec-grilling` (Spec) consumes `intent.md` as the WHAT and designs the HOW (ADRs / CONTEXT.md); it no
  longer owns `intent.md`. It accepts EITHER this `intent.md` OR a raw idea in the prompt when
  interview-me was skipped.

**STATE.md update:** interview-me runs at Ideate, before a feature has a spec. On writing `intent.md`,
seed the feature row at feature state `spec`, gate `agent` — Spec is autonomous here, so nothing is
owed back and a row parked at `you` would stall a run nobody is watching.
No slice rows yet — slices are born later from `plan-breakdown`. If `STATE.md` does not exist,
that is `project-setup`'s job; interview-me only writes `intent.md` and notes the feature should be seeded.

**Change-the-shape rule:** if you rename or restructure these stable sections, update `idea-refine` and
`spec-grilling` in the same commit.
