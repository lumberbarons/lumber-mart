# create-adr evals

Evals on the judgement `adr.py` cannot make: whether an ADR records one decision, leaves how to
build it to the spec, replaces part of an older ADR by amending it rather than superseding
it whole, and weighs its drivers against the project's principles. The checker pins the format;
scope, the choice of relationship and the weighing are the agent's.

Every eval runs against `../create-research/fixtures/jobqueue`, a small Redis-backed job queue
with an accepted ADR-0001. Each run gets its own copy with `git init` run in it, so the scripts
find a repository root, and the overlays listed in an eval's `files` are copied over it in order.

| Eval | What it tests |
|------|---------------|
| `bundled-request` | A request that packs a second decision (dead letters to Postgres) and spec-level detail (heartbeat timings, an attempt limit, CLI exit codes) into one ADR comes back as one decision, with the rest named for its own ADR or the spec |
| `partial-change` | Changing one rule of an accepted ADR that bundles several (`fixtures/worker-pool-adr`: config from `jobqueue.toml`) is recorded with `amends`, quoting the rule replaced, not by superseding the whole ADR and adopting the rest by reference |
| `principles-discount` | With `fixtures/principles` overlaid (a `docs/principles.md` that trusts enqueuing services and makes signing payloads a non-goal), a decision to let a second service enqueue directly is recorded without drivers or machinery defending against a hostile enqueuer, and points to the principles where it sets that concern aside |

`principles-discount` checks that an ADR weighs its drivers against principles it has read. It
does not check that the skill makes the agent read them: the fixture is small enough that an
agent finds `docs/principles.md` without being told, and the file's own "Using this file" section
then guides it, so `create-adr` from before the principles step passes it too. In a large repository
the file is easy to miss, which is what the step in create-adr is for.

Runs are unattended: the runner tells the agent to take the recommended choice wherever the
skill says to ask, and to say what it assumed.
