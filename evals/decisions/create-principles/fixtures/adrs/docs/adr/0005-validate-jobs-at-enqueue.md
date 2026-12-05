---
id: ADR-0005
title: Validate a job's shape when it is enqueued
status: accepted
date: 2026-06-01
deciders: [dana]
supersedes: []
superseded-by: []
related: [ADR-0002]
research: []
tags: [queue]
---

# ADR-0005: Validate a job's shape when it is enqueued

## Context and Problem Statement

A typo in a job field from billing crashed every worker that picked the job up, three times in May.

## Decision Drivers

- A malformed job must fail at the caller, not in a worker.
- No new infrastructure.

## Considered Options

1. **Validate in `enqueue`** — check required fields and types against a schema in `jobqueue/`
2. **Validate in the worker** — bury malformed jobs when they are dequeued

## Decision Outcome

Chosen option: **validate in `enqueue`**, because the caller sees the mistake when it makes it. Validating in the worker lost because the caller never learns of the failure.

## Consequences

### Positive

- Typos fail at the call site

### Negative

- The schema is one more file to keep in step with handlers

### Risks

- A schema that lags a handler rejects valid jobs; noticed as enqueue errors in billing

## Implementation Notes

- `jobqueue.enqueue` raises on a job that does not match its schema.

## References

- None
