---
id: ADR-0006
title: Keep a job in Redis until its handler finishes
status: accepted
date: 2026-07-08
deciders: [dana]
supersedes: []
superseded-by: []
related: [ADR-0001, ADR-0004]
research: []
tags: [queue, delivery]
---

# ADR-0006: Keep a job in Redis until its handler finishes

## Context and Problem Statement

`dequeue` uses `BLPOP`, which removes a job before its handler runs, so a worker that dies mid-job loses it. The README promises at-least-once delivery.

## Decision Drivers

- Invoice jobs must not be lost: finance closes the month on them.
- No new infrastructure.

## Considered Options

1. **BLMOVE to a per-worker processing list** — acknowledge on success; a reaper re-queues lists whose heartbeat expired
2. **RabbitMQ** — acknowledgements built in

## Decision Outcome

Chosen option: **BLMOVE to a per-worker processing list**, because it stops job loss without a new system. RabbitMQ lost on the no-new-infrastructure driver.

## Consequences

### Positive

- A worker crash no longer loses a job

### Negative

- A reaper and per-worker heartbeats to run and monitor

### Risks

- A reaper that stops re-queues nothing; noticed by the processing-list age alert

## Implementation Notes

- A job leaves Redis only after its handler returns.
- Every worker heartbeats; a reaper re-queues the processing list of any worker whose heartbeat has expired.

## References

- None
