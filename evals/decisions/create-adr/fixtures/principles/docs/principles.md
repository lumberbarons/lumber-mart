# Principles

This file holds the project-wide trade-offs that individual ADRs and specs should not argue
again. When drivers conflict, the ranking below settles it. Accepted ADRs still bind until a new
ADR changes them. A new ADR or spec that goes against a principle says which one and why.

## Priorities, in order

1. **Invoice jobs run, and run on time.** Finance closes the month on them. A job that is late
   or lost costs more than any other failure this project has.
2. **One small team can run it.** No new infrastructure, and no machinery the team would have to
   learn to operate.

So a change that gets jobs to workers sooner outranks one that makes the queue more general.

## Trust model

jobqueue runs on a private network inside the billing team's own deployment. The services that
enqueue jobs are the team's own, and a job payload is trusted input. Checks guard against
mistakes, such as a malformed job or a wrong queue name, not against a hostile client.

## Accepted risks

- **Anything that can reach Redis can enqueue, read or delete jobs.** Redis is reachable only
  from the private network, and everything on it is the team's.

## Non-goals

- **Authenticating or signing job payloads.**
- **Serving other teams or tenants from the same queue.**

## Using this file

- **ADRs and specs.** A driver that defends against an accepted risk or serves a non-goal does
  not count. Don't cite it, and don't add machinery for it.
- **Reviews.** What the trust model trusts is not attacker-controlled input. A finding that only
  defends an accepted risk or a non-goal is not a finding.
- **Changes.** The maintainers decide what this file says. Propose an edit rather than working
  around it.
