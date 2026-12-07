# Engine Action Registry

Reference for the in-memory action registry, the handler contract, and
the `ActionContext` injected into every action.

The registry lives in `core/orchestrator/registry`. Engines register
handlers at composition time; the runner dispatches by `(engine, action)`
pair.

## Registration

Handlers are registered at the composition root (`cmd/worker` for
pipeline actions, `cmd/backplane` for the domain-free `noop.*` set):

```go
registry.MustRegister(reg,
	"policy_assessment", "assess",
	assess.Schema(),       // JSON Schema for the args map
	assess.New(deps),      // registry.Handler[Args, Result]
)
```

For each registered pair the registry owns:

- **JSON Schema validation** of the raw args map (via
  `santhosh-tekuri/jsonschema`).
- **Args unmarshalling** from `map[string]any` into the handler's typed
  input struct.
- **Handler invocation** with the supplied `ActionContext`.
- **Result marshalling** back to `map[string]any` for persistence on the
  step row.

Dispatch is the **sole** validation point for action args — handlers do
not re-validate.

## Handler contract

A handler takes the typed args and an `ActionContext` and returns the
typed result plus an error:

```go
func assess(args AssessArgs, ctx registry.ActionContext) (AssessResult, error)
```

- The runner owns the transaction. The handler uses `ctx.Tx`; it does not
  open its own connection or commit.
- A returned error fails the step. The runner decides retry per the
  step's `retry` policy.

## ActionContext

`ActionContext` is injected into every handler by the runner:

| Field | Description |
|---|---|
| `Ctx` | Request context; cancellation propagates here. |
| `Tx` | The runner's active transaction. |
| `Log` | Structured `slog` logger. |
| `Events` | The `au.events` sink. Side-effecting actions emit through it. |
| `PipelineRunID` | ID of the owning pipeline run. |
| `StepRunID` | ID of the current step-run attempt. |
| `Attempt` | Attempt counter for the current step. |
| `WorkerID` | Identifier of the executing worker slot. |

## Idempotency

An action registered as non-idempotent is never retried by the runner —
a retry could double a side effect. `noop.emit` is the canonical example:
a retried dispatch would publish a second envelope with a fresh
`event_id`, so it is registered non-idempotent. Idempotent actions
(status-guarded UPDATE, insert-or-ignore, lake-scan dedupe) are safe to
retry.

## Engine-key naming

Action keys are `(engine, action)`. The dotted form `<engine>.<action>`
(e.g. `policy_assessment.assess`) is assembled by callers (pipeline YAML,
discovery). Top-level engines use a plain slug; sub-slices use dotted
notation (`policy_assessment.sod`). No spaces, hyphens, or path
separators.

## Action families

The live catalogue is whatever the composition roots register. Confirmed
families:

| Family | Where registered | Role |
|---|---|---|
| `noop.*` | `cmd/backplane`, `cmd/worker` | Pipeline-shape primitives: `echo`, `sleep`, `fail`, `constant`, `emit`. |
| `inventory_ingest.*` | `cmd/worker` | Receive raw records, dedupe, write changed revisions to the lake. |
| `inventory_discover.*` | `cmd/worker` | Drive a connector pull and track the run. |
| `inventory_normalize.*` | `cmd/worker` | Project raw lake records into the business vocabulary. |
| `policy_assessment.assess` | `cmd/worker` | Evaluate matched policies and persist findings. |

## See also

- [Add an engine action](../guides/add-engine-action.md)
- [Pipeline YAML grammar](pipeline-yaml.md)
