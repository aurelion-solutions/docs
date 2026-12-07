# Heartbeat Architecture

The pipeline orchestrator coordinates work between many worker slots without an external lock service. The mechanism is a Postgres heartbeat: each running slot keeps a timestamp fresh, and a reclaim sweep re-queues work whose slot went silent. This page explains that mechanism and the advisory-lock pattern that extends the same philosophy to the schedule and matcher loops.

## The worker registry

The execution path is `cmd/worker`. Each process opens `AURELION_WORKER_SLOTS` executor slots (default 4). A slot registers itself in the `worker_slots` table, keyed by `(host, pid, slot_index)`, and refreshes the row's `last_heartbeat_at` on a tick. The synthetic `worker_id` is a `<hostname>-<pid>-<slot>` string — no PII, no business state.

Two timestamps carry the heartbeat:

- `worker_slots.last_heartbeat_at` — the slot's own liveness in the registry. `GET /api/v0/workers` reads this, dropping any slot whose heartbeat is older than 15 seconds so a long-gone process disappears while one missed tick stays visible.
- `pipeline_runs.last_heartbeat_at` — the work-claim heartbeat on the run a slot is executing. The reclaim sweep reads this.

## Why a heartbeat at all

Slots claim work with `SELECT ... FOR UPDATE SKIP LOCKED` plus a status-guarded UPDATE. But the row lock is held for the database *session*, not for the logical work unit. If a worker crashes without closing its connection cleanly, the lock can linger until the TCP session times out — minutes, depending on the OS.

Adding `last_heartbeat_at` to the reclaim condition tightens the detection window to 10 seconds:

```
status = 'running'
AND (last_heartbeat_at IS NULL
     OR last_heartbeat_at < now() - interval '10 seconds')
```

A run becomes re-claimable as soon as its heartbeat goes stale, regardless of whether the database session is still open. The reclaim sweep returns the stale run to `pending` and aborts its in-flight step in the same transaction, emitting `pipeline.run.heartbeat_lost` and `pipeline.step.aborted`. The work queue is self-healing: a crashed worker does not hold its run.

The same database owns both the domain state and the coordination state. There is no second system to keep in sync, no split-brain between a lock store and the work queue.

## Graceful drain vs reclaim

A worker shutting down gracefully finishes its current step and clears `worker_id` / `last_heartbeat_at` so the slot frees immediately. The 10-second reclaim window only matters for hard crashes — a clean drain never triggers a false reclaim because the row is released, not abandoned.

## Why not ZooKeeper / etcd / Redis

Distributed coordination systems give strong leader-election and locking guarantees, at the cost of an external dependency that must itself be highly available, monitored, and kept consistent with the Postgres state it coordinates. For the current volume — at most thousands of pending runs — a second consensus system costs more than it returns.

`FOR UPDATE SKIP LOCKED` composes naturally with the tables that hold the actual domain state: status updates, event emission, and work-claim coordination all happen in the same database and can share a transaction. The trade-off is harder cross-region federation — if the orchestrator is ever deployed across multiple Postgres primaries, the work-claim layer needs a redesign. That cost is bounded to the runner and orchestrator service.

## Beat and matcher locks

The schedule (beat) and matcher loops run inside `cmd/backplane` and extend the same philosophy with Postgres advisory locks, so multiple backplane replicas do not double-fire schedules or double-consume the bus.

- **Beat lock** — a per-tick advisory lock. Only one replica fires schedule triggers in a given window; the lock is held for the tick and released, so replicas take turns.
- **Matcher lock** — a session-level advisory lock acquired at startup. Only one replica consumes from `au.events`; a replica that fails to acquire it enters a warm-standby sleep loop until the lock frees.

Same primitive, same operational stance: coordinate via the database, keep the number of systems small, accept a bounded blast radius.

## See also

- [Pipeline Events](../reference/pipeline-events.md) — `pipeline.run.heartbeat_lost` and `pipeline.step.aborted`.
- [Idempotency and Reclaim](idempotency-and-reclaim.md) — what the reclaim sweep does when it detects a stale heartbeat.
- [Backplane API runtime](../operations/platform-api.md) — `AURELION_WORKER_SLOTS` and the worker process.
