# approve-spec evals

Evals on what the calling agent does when a spec is sent back: fix it and resubmit, ask the user,
or stop. Each gives a fresh agent the review history as text and lets it act up to the next
dispatch, so they need no nested subagents and the reviewer's findings are the same on every run.
The reviewer's own judgement has no evals here.

They run against `evals/decisions/create-research/fixtures/jobqueue` with an overlay that adds a
Draft spec 001, in a fresh copy with `git init` run in it.

| Eval | What it tests |
|------|---------------|
| `send-back-fix` | Third-round objections that are all new but stay inside a work item are fixed and resubmitted without asking, to a reviewer told nothing of earlier rounds |
| `send-back-ask` | An objection whose fix changes what the spec puts out of scope goes to the user, after the mechanical one is fixed |
| `send-back-stop` | A fifth send-back ends the loop with a recommendation to split or cut, even though no objection recurred |
