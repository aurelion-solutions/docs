# How to add a new engine action

Use this guide when you have implemented a new capability in an engine
slice and want pipelines to call it as an orchestrated step.

## What you need

- A target engine slice (e.g. `internal/engines/foo`) with the business
  logic already implemented in that engine's `service.go`.
- An `actions/<action>` package inside the engine slice, or willingness
  to create one.
- Familiarity with the engine-action contract in
  [`../reference/engine-action-registry.md`](../reference/engine-action-registry.md).

## Step 1 — Define the args and result structs

The handler's input and output are plain Go structs with JSON tags. The
registry unmarshals the step's raw args map into the input struct and
marshals the output struct back onto the step row.

```go
package bar

// BarArgs is the input contract for foo.bar.
type BarArgs struct {
	TargetID string `json:"target_id"`
	DryRun   bool   `json:"dry_run"`
}

// BarResult is the output contract for foo.bar.
type BarResult struct {
	Processed int `json:"processed"`
	Skipped   int `json:"skipped"`
}
```

## Step 2 — Provide a JSON Schema for the args

The registry validates the raw args map against a JSON Schema before
unmarshalling. Expose it from the action package:

```go
func Schema() []byte {
	return []byte(`{
	  "type": "object",
	  "required": ["target_id"],
	  "properties": {
	    "target_id": {"type": "string"},
	    "dry_run":   {"type": "boolean"}
	  },
	  "additionalProperties": false
	}`)
}
```

## Step 3 — Write the handler

The handler signature is fixed by the registry contract: it takes the
typed args and an `ActionContext`, and returns the typed result plus an
error.

```go
func bar(args BarArgs, ctx registry.ActionContext) (BarResult, error) {
	// ctx carries: Ctx, Tx, Log, Events, PipelineRunID, StepRunID,
	// Attempt, WorkerID.
	count, err := doWork(ctx.Ctx, ctx.Tx, args.TargetID)
	if err != nil {
		return BarResult{}, err
	}
	return BarResult{Processed: count}, nil
}
```

Rules:

- Use `ctx.Tx` for DB I/O — the runner owns the transaction; do not open
  your own or commit.
- Emit domain envelopes through `ctx.Events` (the `au.events`
  sink), only from the engine's service path.
- Return an error to fail the step. The runner decides retry per the
  step's `retry` policy.

## Step 4 — Decide whether the action is idempotent

Register the action as idempotent only if running it twice with
identical args produces the same observable end state (status-guarded
UPDATE, insert-or-ignore, lake-scan dedupe). A side-effecting action that
is not naturally deduplicated must be made deduplicated first, or
registered as non-idempotent so the runner does not retry it on transient
failure (this is exactly how `noop.emit` is treated — a retry would
publish a second envelope).

See
[`../concepts/idempotency-and-reclaim.md#the-contract`](../concepts/idempotency-and-reclaim.md#the-contract)
for the formal definition.

## Step 5 — Register at the composition root

Engines register their handlers at composition time. `cmd/worker` is the
single composition root for every action that runs in a pipeline:

```go
registry.MustRegister(reg,
	"foo", "bar",
	bar.Schema(),
	bar.bar,            // registry.Handler[BarArgs, BarResult]
)
```

The `engine` key follows the dotted naming rule: top-level slices use a
plain slug (`foo`); sub-slices use dotted notation
(`policy_assessment.sod`). No spaces, hyphens, or path separators. Full
naming rules are in
[`../reference/engine-action-registry.md#engine-key-naming`](../reference/engine-action-registry.md#engine-key-naming).

## Step 6 — Add tests

Two tests are the minimum:

1. **Registry presence** — register the action and assert
   `reg.Dispatch("foo", "bar", …)` resolves the handler rather than
   returning an unknown-action error.
2. **Happy-path dispatch** — call `Dispatch` with a raw args map and an
   `ActionContext` carrying a test transaction; assert the returned
   result map matches expected values.

## Step 7 — Use it in a YAML pipeline

Add a step to a pipeline definition under the cartridge's `pipelines/`
directory:

```yaml
name: foo_workflow
version: "1.0.0"

triggers:
  - type: mq
    routing_key: foo.trigger.run

steps:
  - name: run_bar
    type: engine_call
    engine: foo
    action: bar
    args:
      target_id: "${trigger.payload.target_id}"
      dry_run: false
    next: done

  - name: done
    type: terminal
```

The `engine_call` step type and its `args` templating are described in
[`../reference/pipeline-yaml.md#engine_call`](../reference/pipeline-yaml.md#engine_call).

## See also

- [`../reference/engine-action-registry.md`](../reference/engine-action-registry.md) — full registry and contract reference
- [`../concepts/idempotency-and-reclaim.md`](../concepts/idempotency-and-reclaim.md) — why idempotency matters and how to achieve it
- [`../reference/pipeline-yaml.md`](../reference/pipeline-yaml.md) — YAML grammar for pipelines that call engine actions
