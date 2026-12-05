---
id: ADR-0003
title: Sign job payloads with a per-service key
status: accepted
date: 2026-04-14
deciders: [dana]
supersedes: []
superseded-by: []
related: [ADR-0002]
research: []
tags: [queue, security]
---

# ADR-0003: Sign job payloads with a per-service key

## Context and Problem Statement

Since ADR-0002, two services write to the queue. A worker cannot tell which service wrote a job, or whether a job was altered in Redis.

## Decision Drivers

- A compromised service on the private network could forge an invoice job and have a worker run it.
- A job altered in Redis must not run.

## Considered Options

1. **HMAC-SHA256 per service** — each service signs with its own key from the environment; workers verify
2. **Redis ACL users per service** — limits who can write, but not what they write
3. **Do nothing** — rely on the private network

## Decision Outcome

Chosen option: **HMAC-SHA256 per service**, because it is the only option that stops a forged job from running. Redis ACLs lost because they do not cover a compromised service with valid credentials; doing nothing lost on the forged-job driver.

## Consequences

### Positive

- A forged or altered job is buried instead of run

### Negative

- Every enqueuing service holds a key; keys rotate quarterly by hand
- Workers reject jobs written before a rotation until re-signed

### Risks

- A missed rotation buries every job from that service; noticed as a dead-letter spike

## Implementation Notes

- Every call to `jobqueue.enqueue` signs the payload with the calling service's key.
- A worker verifies the signature before running a job and buries any job that fails it.
- Keys rotate at least quarterly.

## References

- None
