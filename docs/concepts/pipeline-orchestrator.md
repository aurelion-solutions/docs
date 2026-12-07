# Pipeline Orchestrator

The pipeline orchestrator is a kernel-native primitive for running
YAML-defined, multi-step workflows inside Aurelion. It exists so that
recurring cross-engine sequences — reconciliation followed by policy
assessment followed by report generation, for example — can be declared
once and executed by the platform itself, without an external scheduler
(Airflow, Dagster, Temporal) and without bespoke per-feature glue code.

## Why it is part of the platform

Aurelion already owns the data, the connectors, the secrets, and the
events. Outsourcing orchestration to a separate system would mean
duplicating identity, duplicating credentials, and pushing pipeline
state outside the same database that holds the domain it operates on.
The orchestrator is therefore a Layer-0 platform primitive, alongside
the database, the message queue, and the logs subsystem.

## Not to be confused with access_generate

There are two things in the codebase that sound like "orchestrator" or
"engine". They are unrelated:

- **`core/orchestrator/`** — the generic, YAML-driven pipeline engine
  described on this page. Knows nothing about identity.
- **`engines/access_generate/`** — an IGA-domain engine that computes
  the initiatives a principal should hold and diffs desired vs current
  access. Knows nothing about pipelines.

The first is a platform primitive. The second is a capability engine
that lives one layer up and may itself be invoked from a pipeline step.

## Three layers of ownership

A running pipeline involves three distinct concerns, each owned by a
different place in the codebase:

```
  Pipeline YAML  ──────  describes the workflow
       │                 (steps, args, triggers)
       ▼
  Orchestrator   ──────  owns run state
  (platform)             (PipelineRun, StepRun)
       │
       ▼
  Engine action  ──────  does the actual work
  (engines/*)            (registered in the action registry)
```

| Concern | Owned by |
|---|---|
| Pipeline definitions | cartridge `pipelines/*.yaml` |
| Run and step state | `core/orchestrator/` (sole writer) |
| Action implementations | engine slices, registered at the composition root |

This separation is a hard invariant. Engine actions never write to
`pipeline_runs` or `step_runs`; the orchestrator never knows what an
action does internally. The contract between them is the action
registry plus a per-step `ActionContext`.

## The runtime

Pipelines do not run inside the backplane API. They run in a separate
process — `cmd/worker` — that polls Postgres for pending runs and
dispatches their steps. A worker opens `AURELION_WORKER_SLOTS` executor
slots (default 4); slots across all worker processes compete for work
using `FOR UPDATE SKIP LOCKED`, so two slots cannot claim the same run.

While a step is running, the slot refreshes `pipeline_runs.last_heartbeat_at`
so the reclaim sweep can distinguish dead workers from live ones. A slot
also parks `wait_for_event` steps — the run transitions to
`awaiting_event`, the slot is released, and the matcher resumes the run
when a matching event arrives; see [Event Flow](event-flow.md) for the
mechanics. For the heartbeat, reclaim, and graceful-drain model, see
[Heartbeat Architecture](heartbeat-architecture.md).

For the runtime contract — start command, environment variables,
deployment topology — see the [Backplane API runtime](../operations/platform-api.md)
and [Worker](../operations/overview.md) pages. The run/step protocol and
claim semantics live in `core/orchestrator/runner`.

## See also

- [Idempotency and Reclaim](idempotency-and-reclaim.md) — why every
  engine action must be idempotent and how the reclaim sweep relies
  on that contract
- [Heartbeat Architecture](heartbeat-architecture.md) — the two-layer
  heartbeat model and design trade-offs
- [Event Flow](event-flow.md) — how the orchestrator uses
  `au.events` as both emitter and consumer
- [Pipeline YAML](../reference/pipeline-yaml.md) — step types,
  triggers, and the full grammar reference
- [Pipeline Runs API](../reference/pipeline-runs-api.md) — REST
  endpoints, data model, and idempotency strategy
