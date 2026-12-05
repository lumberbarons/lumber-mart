---
id: ADR-0002
title: Let the billing service enqueue jobs directly
status: accepted
date: 2026-03-02
deciders: [dana]
supersedes: []
superseded-by: []
related: [ADR-0001]
research: []
tags: [queue, billing]
---

# ADR-0002: Let the billing service enqueue jobs directly

## Context and Problem Statement

Invoice jobs reach the queue only through the API service, which calls `jobqueue.enqueue` on billing's behalf. Every change to an invoice job's shape waits for an API deploy.

## Decision Drivers

- Billing ships invoice changes weekly; the API service deploys monthly.
- The maintainer accepts that anything on the private network can enqueue jobs. Redis listens only on that network, and everything on it is the team's.

## Considered Options

1. **Billing calls `jobqueue.enqueue` directly** — with its own Redis connection
2. **Keep routing through the API** — add an endpoint per job type

## Decision Outcome

Chosen option: **billing calls `jobqueue.enqueue` directly**, because invoice changes stop waiting on API deploys. Routing through the API lost on the deploy-cadence driver.

## Consequences

### Positive

- Invoice job changes ship with billing

### Negative

- Two services now depend on the queue's job format

### Risks

- A malformed job from billing reaches workers without the API's checks; noticed as worker exceptions

## Implementation Notes

- Any service on the private network may call `jobqueue.enqueue`; no caller allow-list is kept.

## References

- None
