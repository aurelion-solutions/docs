# Domain Slice Pattern

Every backend capability in the backplane follows the same file-level
shape: a small set of co-located files with strict responsibilities. This
is the unit of organization the backplane uses to keep business logic,
validation, persistence, and HTTP handling separately addressable.

## The shape

A slice is a directory under the appropriate layer:

```
internal/<layer>/<slice>/
├── model.go        # Bun ORM rows + enums
├── repository.go   # Persistence boundary; no business rules
├── schemas.go      # REST request / response envelopes (optional)
├── service.go      # Business logic; the only place that emits events
├── routes.go       # Thin echo handlers (optional)
├── errors.go       # Typed errors (optional)
└── doc.go          # Package overview
```

Pure reference or lineage slices stop at `model.go` + `repository.go`.

Layers:

| Layer | What lives there |
|---|---|
| `inventory/` | Domain entities (Person, Employment, Account, …). |
| `engines/` | Capability engines (`inventory_ingest`, `inventory_normalize`, `policy_assessment`, …). |
| `integrations/` | Catalog of governed systems (Applications) and connector registry / transport. |
| `platform/` | Switchable backends picked by config (`llm`, `secretmanagers`, `siem`, `storage`). |
| `core/` | Single-implementation infrastructure (config, events, postgres, rabbitmq, webserver, workflows). |

Dependencies flow downward: `inventory` and `engines` depend on `core`,
`platform`, and `integrations`; nothing depends on a product. Products
live outside the backplane. The composition roots (`cmd/*`) wire concrete
types together and are the only packages that import everything.

## File contracts

### `model.go`

Bun ORM rows: columns, struct tags, and `CHECK` enums.

- Models do **not** emit events.
- Models do **not** call services or routes.

### `repository.go`

The persistence boundary. Typed Bun queries, no business rules. The
service calls into the repository; the repository never decides policy.

### `schemas.go`

REST request and response envelopes plus validation. Schemas describe
shape only — they do not access the database. Polymorphism is
discriminated via a `kind` field plus exactly one non-NULL `*_id`,
enforced at the DB layer with a `CHECK` constraint.

### `service.go`

Business logic and the only event emitter. Three invariants:

- **Service is the only emitter.** Events are emitted from `service.go`,
  exactly after the corresponding state transition lands. Never from
  `model.go`, `repository.go`, or `routes.go`.
- **Service does not own the transaction.** The caller (an HTTP handler,
  an event consumer, the worker that carries out a step) owns the boundary.
- **No silent writes.** Every persisted state change has a corresponding
  emitted event so downstream engines can react. If the emit fails, the
  call fails — the only exception is observability-only events whose loss
  would orphan a run row, which are emitted best-effort with a documented
  comment.

### `routes.go`

Thin echo handlers — parse input, call one service method, map errors to
HTTP codes, return the response. No business logic, no fetch logic, no
event emission. Names follow two rules:

- **Singular type name** — `Person`, `Account`, `Application`.
- **Plural route path** — `/persons`, `/accounts`, `/applications`.

## Why this shape

1. **Event ownership is unambiguous.** Searching for who emits
   `inventory.normalize.access_grant_record.completed` always lands in
   that slice's `service.go`. There is no second site.
2. **Routes stay reviewable.** A change to the HTTP surface usually does
   not touch business logic, and vice versa.
3. **Tests align with concerns.** Service tests cover business rules; API
   tests cover HTTP contracts.
4. **Layers stay enforceable.** Import direction is a single rule
   (`engines → integrations/platform → core`), checked across the
   codebase.

## What a slice does *not* do

- A slice does not own its own MQ topology — `core/rabbitmq` and
  `core/events` declare exchanges; the composition root wires sinks.
- A slice does not embed a connector — connector implementations live
  outside the backplane; each is registered by name and reports in over
  RabbitMQ.
- A slice does not run a process — runtimes are composition roots under
  `cmd/*`.

## See also

- [Platform Layers](layers.md) — the layering rules that constrain what a
  slice can depend on.
- [Add a workflow action](../guides/add-workflow-action.md) — practical
  guide for adding capability to the engines layer.
