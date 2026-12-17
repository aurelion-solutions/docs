# How to add a workflow action

Use this guide when an engine or a slice of the backplane can do something
a [workflow](../concepts/workflow-engine.md) step should call.

An action of a product is not added here. A product declares its own over
HTTP: see
[Work of a product's worker](../reference/workflow-api.md#work-of-a-products-worker).

## Step 1 — Write the args and the answer

Make a package `actions/<name>` beside what the action belongs to. The args
and the answer are Go structs with JSON tags:

```go
package bar

// Args is what the step gives.
type Args struct {
	TargetID string `json:"target_id"`
	DryRun   bool   `json:"dry_run,omitempty"`
}

// Result is what the step answers.
type Result struct {
	Processed int `json:"processed"`
}
```

The JSON Schemas are made from the structs; you write none. A field without
`omitempty` is required. A field the struct does not have is refused.

## Step 2 — Write the handler

```go
func New(deps Deps) registry.Handler[Args, Result] {
	return func(args Args, ctx registry.ActionContext) (Result, error) {
		n, err := deps.Service.Process(ctx.Ctx, ctx.Tx, args.TargetID, args.DryRun)
		return Result{Processed: n}, err
	}
}
```

- Write to the database through `ctx.Tx`. What you write and the step's
  answer are then kept together or not at all. Do not commit it.
- Return an error to fail the step. It is not tried again. The text is shown
  to people, so say what went wrong in plain words.
- Stop when `ctx.Ctx` is cancelled: the step is over, or its time is up.

## Step 3 — Register it

```go
func Register(r *registry.Registry, deps Deps) {
	registry.MustRegister(r, "foo", "bar", true, New(deps))
}
```

The fourth argument says whether the action is
[repeatable](../concepts/workflow-workers.md#repeatable-actions). Say
`true` only when doing it twice leaves what doing it once would. If you are
not sure, say `false`.

Two options may follow the handler:

| Option | When |
|---|---|
| `registry.Outside` | The action calls an outside service, or keeps its own transactions. It is run without one: `ctx.Tx` is `nil` |
| `registry.WithSecrets` | Its args may name `${secrets.X}` |

Then call `bar.Register(reg, bar.Deps{…})` in `cmd/worker/main.go`.

## Step 4 — Test it

Test through `Dispatch`, as the worker calls it:

```go
reg := registry.New()
bar.Register(reg, deps)
out, err := reg.Dispatch("foo", "bar", map[string]any{"target_id": "x"}, registry.ActionContext{Ctx: t.Context(), Tx: tx})
```

Test what it answers, how it fails, and, for a repeatable action, that the
second time changes nothing.

## Step 5 — Call it from a workflow

Start the worker, so the backplane learns of the action. Then add a file to
a cartridge's `workflows/` folder:

```yaml
workflow:
  name: foo.process
  version: 1
  schema_version: 1
  args:
    type: object
    required: [target_id]
    properties:
      target_id: { type: string }
  steps:
    - name: process
      engine: foo
      action: bar
      args: { target_id: "${args.target_id}" }
```

`al workflows show foo.process` shows the workflow without a `problem` when
the action is there.

## See also

- [Workflow actions](../reference/workflow-actions.md)
- [Workflow file](../reference/workflow-yaml.md)
