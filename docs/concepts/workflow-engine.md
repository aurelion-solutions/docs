# Workflows

A workflow is a process written as a file: steps, and the ways between
them. Each step calls one action or waits for something to happen. The
backplane runs it.

For example: every morning compare the systems of an environment with a
baseline. If some differ, open an incident and wait until a person accepts
the drift. If none does, end.

## Who does what

| Part | Does |
|---|---|
| The file, in a cartridge's `workflows/` folder | Says what the steps are and where each leads |
| The backplane (`cmd/backplane`) | Starts runs, decides which step is next, keeps all there is to know of a run |
| A worker | Takes a step, does it, answers |
| An action | The work itself: one function with named args and a named answer |

There are two kinds of worker. The backplane's own (`cmd/worker`) carries
out the backplane's actions. A product carries out its own, and asks the
backplane for work over HTTP. The backplane never calls a product.

A worker knows nothing of the workflow. It gets an action and its args and
says how it went.

## What starts a run

- **A person or a program**: `POST /api/v0/workflows/{name}/runs`, or
  `al workflows run`.
- **A schedule** in the file.
- **An event** on `au.events`. The end of a run is an event too, so one
  workflow may start another.

A run keeps the workflow as it was when the run started. Changing the file
changes the runs that start later.

## How a run goes

A run begins at the steps no way leads to. When a step has answered, its
`next` says where to go: always, if a condition holds, or otherwise.
Branches run side by side. A step that several ways lead into waits until
each of them is settled, and is skipped when none of them was taken.

A run fails with the first step that fails, and what is under way in its
other branches is stopped. A step that says `on_error: continue` lets the
run go on.

A run is `running`, `waiting`, `completed`, `failed` or `cancelled`. It is
`waiting` while one of its steps waits for an event or for a person.

```
 file ──► run ──► step ──► a worker takes it ──► answer ──┐
           ▲                                              │
           └───────────── the next steps ◄────────────────┘
```

## What keeps it right

- Every change of a run is one database transaction that holds the run's
  row. Two answers that come at once are taken one after the other.
- Any number of backplanes and workers run side by side. There is no
  leader.
- The end of a run and the event that tells it are written together. If the
  broker is away, the event goes out once it is back.

Runs are kept for 30 days after they end.

## See also

- [Workers and steps](workflow-workers.md) — how steps are handed out, and
  what happens when a worker dies
- [Event flow](event-flow.md) — how events start runs and end waits
- [Workflow file](../reference/workflow-yaml.md) — everything a file can say
- [Workflow actions](../reference/workflow-actions.md) — what a step can call
- [Workflow API](../reference/workflow-api.md)
- [Write your first workflow](../tutorials/write-your-first-workflow.md)
