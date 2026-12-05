---
id: ADR-0004
title: Run workers on the existing billing host
status: accepted
date: 2026-05-06
deciders: [dana]
supersedes: []
superseded-by: []
related: [ADR-0001]
research: []
tags: [workers, operations]
---

# ADR-0004: Run workers on the existing billing host

## Context and Problem Statement

Workers need a home. The team is three people and already runs the billing host.

## Decision Drivers

- No new infrastructure: three people operate everything.
- The maintainer accepts that a job may run twice after a worker crash. Invoice jobs are idempotent by invoice id.

## Considered Options

1. **The billing host** — run workers under the host's existing process supervisor
2. **A container platform** — schedule workers as containers

## Decision Outcome

Chosen option: **the billing host**, because it adds nothing to operate. A container platform lost on the no-new-infrastructure driver.

## Consequences

### Positive

- Nothing new to run

### Negative

- Worker capacity is bounded by one host

### Risks

- A host outage stops all jobs; noticed by the queue-depth alert

## Implementation Notes

- Workers run on the billing host under its process supervisor.
- Invoice job handlers stay idempotent by invoice id.

## References

- None
