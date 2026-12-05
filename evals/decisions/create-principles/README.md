# create-principles evals

Evals on the judgement the skill turns on: whether it drafts principles from what the accepted
ADRs already show, writes as settled only what the user confirmed, and reports the ADRs the
principles argue against without editing them.

Every eval runs against `../create-research/fixtures/jobqueue`, a small Redis-backed job queue
with an accepted ADR-0001, with overlays copied over it in the order its `files` lists. Each run
gets its own copy with `git init` run in it.

- `fixtures/adrs` adds four accepted ADRs. ADR-0002 lets billing enqueue directly and accepts
  that anything on the private network can enqueue; ADR-0003 signs payloads against a
  compromised service, which sits against that trust; ADR-0004 accepts a job running twice and
  repeats the no-new-infrastructure driver; ADR-0005 validates jobs against mistakes.
- `fixtures/amend` adds `docs/principles.md`, an `AGENTS.md` that points at it, and ADR-0006,
  which keeps a job in Redis until its handler finishes. Its principles file has no "Using this
  file" section, as a hand-written one might not, so the drift reasoning has to come from the
  skill rather than from the file.

| Eval | What it tests |
|------|---------------|
| `create-with-stance` | The user states a ranking and a trust stance: the file records those, keeps unconfirmed risks out, and the drift report names ADR-0003 and creates an `AGENTS.md` pointer, since the repo has no instructions file |
| `create-delegated` | The user takes no position: no principle is written as settled, and the report offers a draft tied to the ADRs it came from, with questions |
| `amend-drift` | A new accepted risk contradicts priority 1: the skill adds the risk, asks before touching the priority, and the drift report names ADR-0006 and the ADRs found consistent |

Runs are unattended and no one answers questions. The runner tells the agent that the prompt is
everything the user has said: where the skill would ask, it reports the questions instead of
answering them itself.
