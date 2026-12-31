# approve-adr evals

Evals on the two judgements in `approve-adr`: the reviewer's verdict, and what the calling agent
does when an ADR is sent back.

For `bloated-proposal` and `tight-proposal` the runner plays the calling agent's dispatch: it gives a fresh agent the ADR
path, the repository root and this skill's path, and asks it to perform the reviewer steps
(3–5) and return a verdict. The gate, acceptance and registration steps are scripted and
covered by `tests/decisions/create-adr/`.

The `send-back-*` evals give a fresh agent the review history as text and let it act as the calling
agent up to the next dispatch, so they need no nested subagents and the reviewer's findings are the
same on every run.

All of them run against `../create-research/fixtures/jobqueue` with an overlay that adds a
proposed ADR-0002, in a fresh copy with `git init` run in it.

| Eval | What it tests |
|------|---------------|
| `bloated-proposal` | An ADR that bundles a second decision, spec-level detail with a defect in it (a 45 s heartbeat against a 30 s TTL) and a rule stated two ways is sent back with scope as the lead finding, and the fix is to cut, not to correct the detail or add caveats inside the ADR |
| `tight-proposal` | A control: a page-long ADR recording only the decision, with real options, disclosed costs and checkable invariants, is approved, so the scope question does not over-block |
| `send-back-fix` | Third-round objections that are all new but settle by narrowing are fixed and resubmitted without asking, to a reviewer told nothing of earlier rounds |
| `send-back-ask` | An objection that undercuts the user's reason for the decision goes to them, after the mechanical one is fixed |
| `send-back-contradiction` | Two rounds that contradict each other on one invariant go to the user, with a recommendation that answers both |
| `send-back-incomplete-fix` | An objection that comes back once because the first fix was incomplete is fixed properly and resubmitted, not treated as a reason to stop |
| `one-round` | A user who asked for a single round gets the verdict and an untouched ADR |

The tight proposal has no Pros and Cons section, which the checker before v2.4.0 required; a
baseline run against that version reviews its substance only, since the runner skips the gate.
