# Events and Logs

Aurelion separates two fundamentally different data streams and routes them through different RabbitMQ exchanges.

## Two buses

```
au.events  ──→  domain Envelopes — other engines and capabilities react to these
au.logs    ──→  operational telemetry — SIEM, diagnostics
```

This is not just different topics — it is different semantics.

**`au.events`** carries immutable domain facts: things that happened in the business, such as `inventory.ingest.batch_received`, `inventory.initiative.created`, `inventory.initiative.tombstoned`, `pipeline.run.completed`. Consumers read this bus and react — a normalize action fires when a batch lands, a scheduler reacts to an initiative change.

**`au.logs`** carries operational telemetry: diagnostics, tracing, the SIEM feed. It is not a source of truth for business state.

An Envelope is a statement of fact (`core/events`). A log line is process output (`core/logger`) or an audit record (`platform/siem`). The three are distinct subsystems.

## Choosing a bus

One question: *will another engine or capability react to this as a fact?*

- Yes → `au.events`, published through the `Sink` contract.
- No → `au.logs`.

If you are not sure — it is probably a log.

## Envelope

All events on `au.events` travel in a standard envelope built by `NewEnvelope`:

```json
{
  "event_id": "...",
  "event_type": "inventory.initiative.created",
  "occurred_at": "2026-04-15T10:30:00Z",
  "correlation_id": "...",
  "causation_id": "...",
  "payload": { "...": "..." },
  "initiator_kind": "user",
  "initiator_id": "...",
  "actor_kind": "capability",
  "actor_id": "engines/access_generate",
  "target_kind": "...",
  "target_id": "...",
  "schema_version": "1"
}
```

| Field | Notes |
|---|---|
| `event_id` | UUID. The natural dedup key for at-least-once delivery. Consumers that need idempotency record it in their own state. |
| `event_type` | Also the AMQP routing key, byte-for-byte. Grammar: `<domain>.<entity>.<operation>`, three lowercase snake_case segments. The constructor rejects any other shape. |
| `occurred_at` | RFC 3339, UTC. The lifecycle moment, not the publish moment. |
| `correlation_id` | Required and non-empty. Ties together everything caused by one trigger. |
| `causation_id` | Optional UUID of the event that caused this one. Must not equal `event_id`. |
| `payload` | Event-specific data. |
| `initiator_kind` / `actor_kind` / `target_kind` | Optional. One of `system`, `user`, `connector`, `capability`, `component`, `application`. Producers fill in what they know. |
| `schema_version` | Defaults to `"1"`. |

## Correlation ID

Every event and every log record carries a `correlation_id`. It is the thread that ties together everything that happens because of a single trigger — one HTTP request, one pipeline run, one consumer message.

The backplane populates `correlation_id` from per-request context. HTTP middleware reads the `X-Correlation-Id` request header (or generates a UUID when the caller did not send one) and threads it through the request context. Anything emitted while handling the request — domain events and log records alike — inherits that ID without each service threading it by hand. `POST /api/v0/ingest` additionally accepts a `correlation_id` in the request body.

External callers (Engineering Studio, the CLI) should propagate their own correlation IDs through `X-Correlation-Id` so a single user action stays joinable across services. Background workers and consumers seed their own correlation context when they start a unit of work; the same propagation applies.

## Who emits

Only `service.go` emits events. Never models, never repositories, never route handlers. This is an invariant, enforced per event family: if an event is emitted from two places, that is a bug — deduplicate or merge the call sites.

No silent writes: every persisted state change has a corresponding emitted event so downstream engines can react. If the publish fails, the call fails — the one exception is an observability-only event whose loss would orphan a run row, which is emitted best-effort with a documented comment.

## Publish-after-commit

State-change events are published after the database transaction that produced them commits, so a broker outage cannot leave subscribers ahead of the database. A broker outage surfaces as a `Publish` error to the caller. There is no outbox table: delivery is direct publish with at-least-once semantics, and consumers dedup on `event_id`.

## Pipeline orchestrator events

Pipeline state transitions emit events under the `pipeline.run.*` and `pipeline.step.*` families, all from the orchestrator service — the sole writer to orchestrator tables.

| Routing key | When emitted | Notable payload fields |
|---|---|---|
| `pipeline.run.started` | Run claimed by a worker | `pipeline_name`, `worker_id` |
| `pipeline.run.heartbeat_lost` | Stale run released by the reclaim sweep | `previous_worker_id`, `stale_for_seconds` |
| `pipeline.step.aborted` | Active step marked `aborted` during reclaim or drain | `step_run_id`, `step_name`, `attempt`, `reason` |

`pipeline.run.heartbeat_lost` fires when a worker's heartbeat goes silent long enough for another worker's reclaim sweep to pick up the run; `pipeline.step.aborted` fires in the same transaction when a running step is aborted. Neither event carries PII — `worker_id` is a `<hostname>-<pid>-<slot>` string. The full catalogue is in [Pipeline Events](../reference/pipeline-events.md).

## As a trigger source

A pipeline can bind to a routing key on `au.events` via a `trigger_mq` block. When a matching event arrives, the matcher fires the pipeline with args extracted from the event payload. This is how a landed ingest batch (`inventory.ingest.batch_received`) drives the matching normalize action. For predicate and `args_from_payload` semantics, see [Pipeline YAML — Matcher semantics](../reference/pipeline-yaml.md#matcher-semantics) and [Event Flow](event-flow.md).

## See also

- [Event Flow](event-flow.md) — the orchestrator's emitter and consumer roles.
- [Pipeline Events](../reference/pipeline-events.md) — the full pipeline event catalogue.
- [Events (CLI)](../cli/events.md) — tailing recent envelopes from the shell.
