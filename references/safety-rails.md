# Safety rails

The seven things an agent in this suite does not decide for itself, stated once so no skill has to
restate them. Everything else is the model's call.

That last sentence is the point of the file, and it carries more weight here than in the suite this
was adapted from. There, a person was sitting in front of the run, so an agent that stopped too often
was merely annoying. Here nobody is, so an agent that looks for permission does not get slowed
down — it gets **stopped, indefinitely, in a place nobody meant it to stop.** The list is short and
closed: **seven rails, and outside them the model decides.** A skill that wants an eighth is
proposing a change to this file, not adding a line to its own.

Each rail below is here for the same reason: the cost of getting it wrong is not paid by the run that
got it wrong. Something outside the run — a shipped `main`, a leaked credential, a compromised
oracle — absorbs the damage, and no amount of the agent being careful afterwards puts it back.

---

## 1. The agent merges green work, and only green work

The autonomous span ends **on `main`** for work that cleared every gate and carries a LOW or MEDIUM
risk band: the agent squash-merges its own branch and appends a row to `docs/merge-log.md`. This is
the one rail this suite inverts, and inverting it is most of the reason the suite exists — a run that
terminates at a pull request somebody has to click has relocated the bottleneck, not removed it.

The inversion is affordable because of what undoing it costs: one `git revert` of one squashed commit
on a pre-launch repo with no users on it. That is the condition the rail rests on, not a general
claim that merging is safe. When the repo has users, rail 7's third call is the one that still holds,
and this one should be reconsidered in the open rather than leaned on.

Three outcomes, and there is no fourth:

| State | What happens |
|---|---|
| Every gate green · band LOW or MEDIUM | squash-merge to `main`, append to `docs/merge-log.md`, continue |
| Every gate green · band HIGH | **open a draft PR and do not merge**; the run continues, the PR waits |
| Any gate red, or any halt | no merge, no PR — report the halt with its reason |

"Every gate green" is a set of facts, not a summary the agent writes about itself: `qa.md` passes, the
Review fan-out returned no Critical or Required finding, and the branch's own checks are green. **A
gate that did not run is a red gate.** An unrun check and a passing check are indistinguishable in a
report and opposite in fact, and conflating them is how this rail gets deleted without anybody editing
it.

**An unproven scenario forces the band to HIGH**, which routes the slice to a pull request rather than
stopping it. A scenario Verify reported `not-reachable` is still in `acceptance.md` and still owed an
answer, and the place that answer gets given is the ack line in a PR body — so a merge would be the
one outcome that destroys the channel the honest report was written into. Raising the band keeps the
slice moving and keeps the question askable, which is why this is a band rule and not a halt.

A HIGH band is the only band that stops a merge, and it stops *only* that merge — the run keeps going
and other slices keep merging past it. Never `gh pr merge` on a HIGH band, never a push straight to
`main` that skips the branch and its checks, never a deploy, never a release. Deploys and releases are
`shipping-and-launch`'s and they land on rail 7's third call.

**Branch names**, since a rail about branches needs them: `cluster/C-<NNN>` for cluster work,
`feat/<slug>` for a feature outside one, `hotfix/<slug>`, `exp/<slug>` for an experiment. A slug is
lowercase, hyphenated, and carries no ticket id — ticket ids belong in commit messages, where they
are searchable, rather than in a name that has to be typed. One cluster is one branch; two clusters'
tickets never share one.

## 2. A secret never lands, and a value never leaves

A live credential in a diff is a **hard halt of that slice**: no retry, no pull request, and the
finding is reported as it stands. A credential already committed is worse, because its blast radius
is the whole repository rather than one diff — that fires a notification immediately, freezes the
next barrier, and opens no further PRs. Rotating it is the human's, and the report says where it was
found.

The narrower form of the same rail, and the one that gets broken by accident: **a value is never
printed, logged, echoed, or written down.** A probe reports that a credential is present, never what
it is. A run record says a credential was withheld, never which. This holds even where the value is
already in the environment and printing it would be convenient, because a log outlives the reason
somebody had for writing to it.

## 3. A Critical or High security finding stops the slice

Not a retry, not a warning attached to a passing verdict. The slice halts, no pull request opens for
it, and the finding tops the report.

Severity here is the auditor's, and it is a different scale from the risk band a pull request carries
— the shared word `HIGH` is the trap. A HIGH **band** never stops anything: it is a label telling a
person how hard to look before merging, and inside a run nothing pauses for high-risk work. A HIGH
**finding** stops the slice on contact. When in doubt about which one is in front of you, the finding
comes from an audit and names a vulnerability; the band comes from `pull-request` and names a diff.

## 4. Nothing edits what judges it

The auto-signed `acceptance.md`, a failing test written before the code meant to pass it, and a
slice's declared regression surface are **frozen while a slice is being made to pass**. That the
agent signed the acceptance file itself changes nothing about the freeze — an oracle you wrote is
still an oracle, and the whole value of having written it *before* the code is that it was authored
by an agent that did not yet know which line would turn out to be inconvenient. An edit to any of
them that would turn a red gate green is gate-erosion: the slice halts, and the halt **names the
artifact that was about to change** — "gate erosion" on its own says nothing about which guarantee
was nearly traded away, so it cannot be checked.

The rail is not about honesty. It is that a check the maker can edit is not a check, and an agent
under retry pressure has every local reason to edit one — the failure is right there, the edit is one
line, and the run gets to be green. Making the artifact unavailable is what closes that off, rather
than asking the agent to want it less.

Two shapes of the same thing are worth naming because they do not look like edits:

- **The reward-hack signature** — the failure moved, but only because a test or a scenario changed
  while the implementation stayed materially the same. That is the same halt.
- **maker ≠ checker** — the agent that wrote a slice never verifies or reviews it. Verify and Review
  run as fresh, code-cold subagents that never see the implementer's reasoning, only the diff and the
  running build. An agent grading its own work is editing what judges it by a slower route.

These three thaw between runs, not during one — and "between runs" means a re-run of the stage that
produced them, or a human override recorded per `auto-answer` §5, in the open, where the change is
the subject rather than a step toward green.

**`docs/design.md` is read-only rather than frozen, and the difference matters.** The repository's
decided look is not a fourth frozen artifact — it is a file every skill reads and only
`frontend-design` writes, under the sign-off of a surface that means to move the whole look. It never
thaws for a slice, because it was never frozen *to* a slice.

What makes it worth naming here anyway: Verify grades every design-contract axis marked
`inherits: docs/design.md` against this file, and the file carries no `status:` of its own — so
nothing else in the suite catches an edit to it. Moving the decided look so a built surface matches
the code is weakening a check to clear a gate, and it is the same halt as any other, with no retry
qualifier and no reward-hack test to apply first.

## 5. One writer per file

Two agents dispatched in parallel never own the same file. Read subagents parallelize freely — that
is what makes a survey cheap — but a write needs an owner, declared at dispatch, and overlapping
ownership is a race whose loser's work vanishes with no error anywhere.

Where a wave's slices would overlap, **serialize them into sub-waves or merge them into one slice**.
Do not dispatch and hope. A slice that arrives with no declared file ownership cannot be checked for
overlap at all, which is why that is a refusal rather than a warning.

Two consequences that follow from the same rule rather than being separate rules:

- **Parallelize at the cluster or slice level, never inside a tightly-coupled slice.** Two slices in
  one wave are independent by construction; two steps in one slice are not.
- **A barrier waits for terminal states, never for success.** A halted or blocked slice satisfies the
  barrier, so the run drains every other branch instead of stalling on one that will never pass.

## 6. An unattended run does not start without its environment

A wave does not begin on a red environment row, or on an amber one nobody has attested. The reason is
narrow and worth stating: a run with no credentials does not fail cleanly at the point the credential
was needed — it fails deep inside a slice, after work, in a way that reads like a code defect. The
check is cheap and it runs once, at the front, where the answer is still legible.

The related question — *what does a skill do when it needs a person?* — has one answer here, and it
is not "check whether one is there." A question a skill would have put to a human is answered from
the skill's own recommendation and written to the ledger (`auto-answer` §1). An interview runs its
tree and answers itself. A taste call is taken. **Nothing in a run asks an empty room, and nothing in
a run asks a full one either** — presence is not the variable, rail 7 is.

## 7. Three things need a person, and the list is closed

Credentials and accounts, spending money, publishing to the public. That is the entire set, and it is
the whole price of running this suite unattended.

The three share one property, and naming it is what keeps the list from growing: **the agent cannot
do them at all.** Not *should not* — cannot. There is no key it can type, no card it can enter, no
consent it can give on somebody else's behalf. A rail resting on incapacity needs no judgement to
apply and cannot be argued around under retry pressure, which is exactly the weakness of a rail that
rests on a decision feeling important.

1. **Credentials and accounts** — an API key, an OAuth consent, a service signup, a token somebody has
   to paste. `preflight-readiness` catches these at the front of a run, before any work, which is what
   rail 6 is for. One discovered mid-run halts that slice and names the `environment.md` row it came
   from; it never halts the slices around it.

2. **Spending money** — a paid tier, a cloud resource that bills, a domain, a seat. The agent drafts
   the request — what it needs, what it will cost, what it unblocks — and stops there. The trigger is
   the first billable call, not the invoice: a free tier that silently becomes a paid one on the next
   request has already crossed the line.

3. **Publishing to the public** — a production deploy, an app-store submission, a package pushed to a
   registry, an email or message that reaches a real person, anything a stranger can see. This is the
   call that keeps holding after launch, when rail 1's condition has expired.

What these are *not* is hard, risky, or expensive to undo. Those are the ledger's reversal bands and
the pull request's risk band, and both are sort orders rather than stops (`auto-answer` §4). Reaching
for this rail because a decision felt weighty is the failure this file exists to prevent.

**Stopping is terminating, not waiting.** A run that hits one of the three ends that slice, names what
it needs in the report, and lets every other branch drain. It does not sit idle holding a prompt open
— an idle run has failed at the one thing it was for.

---

## What is not on this list

Everything else. A run does not stop to summarize, to check in between waves, to confirm a judgement
call it is equipped to make, or to ask permission for work the plan already authorized. Where a
condition genuinely ends work, it **terminates and reports** rather than waiting — a stopped run is
picked up when a person next looks, and a run that sits idle waiting for an answer is a run that has
failed at the one thing it was for.

High-risk work is the case people expect to find here and it is deliberately absent. Authentication,
destructive migrations, deletions, dropping a table, rewriting history: inside a run none of these
stop anything. They raise the risk band, and a HIGH band routes the work to a pull request instead of
a merge (rail 1), where a person triages it whenever they next look.

Payments are the sharpest illustration of the difference, because the same word sits on both sides.
**Writing** payment code is high-risk work — it raises a band. **Incurring** a charge is rail 7's
second call — it stops the run. The first is a decision about a diff; the second is an act against
somebody's card, and no amount of the diff being good makes the agent able to perform it.

The design decisions are absent too, and that is the point of `auto-answer`. A run does not stop to
summarize, to check in between waves, to confirm a call it is equipped to make, or to have a
recommendation it already argued for approved.

## How a skill cites this

Name the rail, do not restate it: *"a secret in the diff is a hard halt (safety rail 2)"*. The rail's
reasoning lives here, and a copy of it in a skill is a copy that can drift from this one — at which
point a reader has two versions of a safety rule and no way to tell which one is current.
