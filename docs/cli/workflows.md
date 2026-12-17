# CLI — Workflows

`al workflows` lists [workflows](../concepts/workflow-engine.md), starts
runs and shows what became of them.

| Command | What it does |
|---|---|
| `al workflows list` | The workflows there are |
| `al workflows show NAME` | One, with its triggers and steps |
| `al workflows run NAME` | Starts a run |
| `al workflows runs list` | The runs, newest first |
| `al workflows runs get RUN_ID` | One, with its steps |
| `al workflows runs cancel RUN_ID` | Stops a run |
| `al workflows runs again RUN_ID` | Starts a new run of what this one was given |

Every command takes:

| Option | What it is |
|---|---|
| `--format text\|json` | `text` is a short summary (the default). `json` is the whole answer of the API |
| `--base-url` | The backplane's address |

Sign in first with `al auth login <address>`.

## `al workflows list`

One line a workflow. A workflow that cannot run has a second line with why.

```
hello.greet                     v1  steps=3  triggers=0  last_run=completed
baseline.check                  v1  steps=1  triggers=0  last_run=never
  problem: …
```

A workflow whose file does not read has `-` for its version.

## `al workflows show NAME`

Shows where the file is, the products it belongs to, its triggers, and its
steps with where each leads:

```
name:       baseline.check
version:    v1
cartridge:  products.atlas
file:       shared/products/atlas/workflows/baseline.check.yaml
products:   atlas
steps:
  …
```

## `al workflows run NAME`

| Option | What it is |
|---|---|
| `--args` | What the run is given, as a JSON object. `{}` when left out |

```bash
al workflows run hello.greet --args '{"subject": "world"}'
```

Prints the run that started. It is started in the name of who is signed in
to the backplane, or of the user of this machine.

`--args` that is not a JSON object is refused before anything is sent.

## `al workflows runs list`

| Option | What it is |
|---|---|
| `--workflow` | Only runs of this workflow. May be given more than once |
| `--status` | Only runs with this status: `running`, `waiting`, `completed`, `failed`, `cancelled`. May be given more than once |
| `--limit` | How many, 1 to 500. `50` when left out |
| `--before` | Only runs older than this one |

```bash
al workflows runs list --status failed --limit 20
```

The last lines say how many there are in all, and the `--before` of the
next page when there is one.

## `al workflows runs get RUN_ID`

Shows the run and each step that began: its status, its attempt, the worker
that took it, when it started and finished, and why it failed. What a step
answered is in `--format json`.

## `al workflows runs cancel RUN_ID`

Stops the run and prints it. See
[Cancel a workflow run](../guides/cancel-workflow-run.md).

## `al workflows runs again RUN_ID`

Prints the new run. See
[Start a workflow run again](../guides/rerun-workflow.md).

## Errors

Errors go to stderr.

| Exit code | When |
|---|---|
| `1` | The backplane refused, failed or did not answer. A refusal is shown in its own words |
| `2` | The command is wrong: an id that is no UUID, `--args` that is not a JSON object |

## See also

- [Workflow API](../reference/workflow-api.md)
