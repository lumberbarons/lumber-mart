# Requeue orphaned jobs

**Slug**: `001-requeue-orphaned-jobs`
**Created**: 2026-11-24
**Status**: Draft

## Description

A worker that dies while running a handler loses the invoice it was sending, because the job
has already left Redis. Billing has re-sent invoices by hand after each of the last deploys.
This feature keeps a job in Redis while it runs and puts it back on the queue when its worker
is gone. It is worth doing now because deploys are weekly and each one can lose invoices.

## Prior Decisions

- [ADR-0001 Use Redis for the job queue](docs/adr/0001-use-redis-for-job-queue.md) — jobs stay in the existing Redis instance, and "Invoice jobs must not be lost" is the driver this feature meets

## Research

- None

## Out of Scope

- An admin command for listing or replaying dead-lettered jobs
- Changing how many times a failing job is retried

## Assumptions

- Handlers tolerate running twice for the same invoice, since a requeued job may already have done its work
- All workers can reach the same Redis instance, so any worker can requeue another's jobs

## User Stories

### US1 — Keep invoices through a worker crash

As a billing operator, I want an invoice whose worker died to be sent anyway so that I do not
have to find and re-send it

A job stays in Redis until its handler has finished. When its worker is gone, the job goes back
on the queue and another worker runs it.

## Work Items

### WI1 — Hold a job until its handler finishes (P1)

**Goal** Keep a running job in Redis so a crash cannot lose it.

**Supports** US1

**Where** `jobqueue/queue.py`, `jobqueue/worker.py`

**Approach**
- Move a job to a per-worker processing list when it is taken.
- Remove it from that list once the handler returns or the job is retried or buried.

**Done when**
- A job whose worker is killed mid-handler is still on that worker's processing list.
- A job that finishes, is retried or is buried is no longer on any processing list.

### WI2 — Return a dead worker's jobs to the queue (P1)

**Goal** Run the jobs a dead worker left behind.

**Supports** US1

**Blocked by** WI1

**Where** `jobqueue/worker.py`

**Approach**
- Each worker refreshes a heartbeat key that expires after 30 seconds.
- Every worker periodically moves jobs from processing lists with no heartbeat back to the queue.

**Done when**
- A job left by a killed worker is run by another worker within 60 seconds.
- A job held by a live worker is not moved, however long its handler runs.

## Done When

- Killing a worker mid-handler leads to the invoice being sent by another worker, with nobody stepping in.
