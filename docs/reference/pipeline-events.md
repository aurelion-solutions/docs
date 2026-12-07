# Pipeline Events

Event-type catalogue for routing keys emitted by the pipeline orchestrator.

Source of truth: the orchestrator service in `internal/core/orchestrator` and the worker-slot heartbeat path in `cmd/worker`.

## Bus and envelope

All events are published to the `au.events` topic exchange. Each event is wrapped in an `Envelope` with a 3-segment routing-key invariant (`<domain>.<entity>.<operation>`, e.g. `pipeline.run.created`). See [Events and Logs](../concepts/events.md) for the full envelope shape.

**Advisory-lock keys** — the orchestrator reserves two Postgres advisory locks that must not be reused by other components:

- **Beat lock** (per tick) — held by the schedule loop for the duration of each tick window; only one backplane replica fires schedule triggers per tick.
- **Matcher lock** (session-level) — held for the lifetime of the matcher consumer session; only one replica consumes from `au.events` at a time.

## Run-level events

Emitted by the orchestrator service. Every payload includes `run_id` (UUID string).

| Routing key | Additional payload fields | When |
|---|---|---|
| `pipeline.run.created` | `pipeline_name`, `pipeline_version` | A new `PipelineRun` row is inserted |
| `pipeline.run.started` | `worker_id` | The runner picks up the run and begins execution |
| `pipeline.run.completed` | — | All steps completed successfully |
| `pipeline.run.failed` | `error` (string) | A step failed and `on_error=fail`; or an unhandled error terminated the run |
| `pipeline.run.heartbeat_lost` | `previous_worker_id`, `stale_for_seconds` | The reclaim transaction stamps a stale run as heartbeat-lost |
| `pipeline.run.cancelled` | `previous_status` | A run is cancelled (sync via `pending`/`awaiting_event`, or async via `running → cancelling → cancelled`) |

## Step-level events

Emitted by the orchestrator service. Every payload includes `run_id`, `step_run_id`, and `step_name`.

| Routing key | Additional payload fields | When |
|---|---|---|
| `pipeline.step.started` | — | The runner begins executing a step attempt |
| `pipeline.step.completed` | `result` (object \| null) | The step handler returned successfully |
| `pipeline.step.failed` | `error` (string) | The step handler returned an error |
| `pipeline.step.aborted` | `attempt` (int), `reason` (string) | The reclaim transaction stamps an abandoned prior attempt as aborted |

`pipeline.step.aborted` is a forensic marker only — it does not change the `PipelineRun` status. The run transitions to `pending` via `pipeline.run.heartbeat_lost` so a new worker can pick it up.

## Waiter resolution

`wait_for_event` steps park the run as an event-waiter row until a matching event arrives or the timeout expires. Matching uses a containment predicate (`match` JSONB `<@` event payload). For predicate rules and the nested-list containment caveat see [Pipeline YAML — Matcher semantics](pipeline-yaml.md#matcher-semantics).

When a waiter is resolved the row is deleted, the step transitions to `completed` with `result = event.payload`, and the run transitions from `awaiting_event` back to `pending` so the runner can continue.

## Source of truth

- `internal/core/orchestrator` — run and step event emission.
- `cmd/worker` — worker-slot heartbeat and reclaim path.
