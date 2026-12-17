# Workflow File

A [workflow](../concepts/workflow-engine.md) is one YAML file in the
`workflows/` folder of a [cartridge](policy-cartridges.md#file-layout).

The backplane reads the files at start and again whenever one changes. A
file that does not read is listed with why (`problem`), and the others
work. A field the file should not have is an error, so a misspelt one is
found at once.

`GET /.well-known/workflow-schema.json` is the JSON Schema of a file, for an
editor. It also holds the args and the answer of every action, under
`$defs.action_args` and `$defs.action_results`.

## Example

```yaml
workflow:
  name: baseline.check
  version: 1
  schema_version: 1
  args:
    type: object
    required: [environment]
    properties:
      environment: { type: string }
  triggers:
    - { type: schedule, cron: "0 5 * * *", args: { environment: PROD } }
  steps:
    - name: compare
      engine: atlas.baselines
      action: compare
      args: { environment: "${args.environment}" }
      timeout: 10m
      next:
        - tell: { if: "${steps.compare.result.found}" }
        - all_clear: else
    - name: tell
      type: wait_for_event
      event: atlas.drift.accepted
      match: { environment: "${args.environment}" }
      timeout: 1h
    - { name: all_clear, engine: noop, action: echo, args: { message: fine } }
```

## Top level

Everything is under `workflow`.

| Field | Required | What it is |
|---|---|---|
| `name` | yes | Lowercase words joined by dots; letters, digits and `_`. At most 120 characters. Two files cannot share a name |
| `version` | yes | A number from 1. Raise it with every change |
| `schema_version` | yes | `1` |
| `args` | no | A JSON Schema of what a run is given. Left out, a run is given nothing |
| `triggers` | no | What starts a run by itself |
| `steps` | yes | At least one |

A `default` in `args` only describes. It is not filled in.

## Triggers

Any workflow can be started by hand. Triggers start it by themselves.

### On a schedule

| Field | What it is |
|---|---|
| `type` | `schedule` |
| `cron` | Five fields, in UTC |
| `every` | A span of time, in place of `cron` |
| `args` | What the run is given. They must fit the workflow's `args` |

- A workflow has one schedule at most.
- `every: 15m` falls on the quarter hours, whenever the file was added.
- A schedule seen for the first time starts nothing. The first run is at
  the next moment.
- Moments missed while the backplane was down start one run, not many.
- When the workflow's `args` have `_scheduled_at`, the run is given the
  moment it was due, as `2026-01-01T05:00:00Z`. A run started by hand must
  give it itself.

### By an event

| Field | What it is |
|---|---|
| `type` | `mq` |
| `routing_key` | The event's name, in full. Patterns such as `#` are not read |
| `match` | What the payload must hold. Left out, any payload will do |
| `args` | What the run is given whatever the payload says |
| `args_from_payload` | Args read from the payload: the arg's name and a dotted path |

An arg whose path is not in the payload is left out. When the args then do
not fit, no run starts and the backplane logs why.

A workflow cannot start by the end of its own runs.

### Match

`match` agrees with a payload that holds everything it names:

- every key is there with the same value, at any depth;
- of a list, every entry is somewhere in the payload's list;
- what else the payload has does not matter.

`match: { roles: [admin] }` agrees with
`{"roles": ["admin", "viewer"], "id": 7}`.

## Steps

A step calls an action or waits for an event. The order in the file matters:
`next` leads only to steps below.

A step's name is lowercase letters, digits and `_`.

### A call

| Field | Required | What it is |
|---|---|---|
| `name` | yes | |
| `engine`, `action` | yes | The [action](workflow-actions.md), as `<engine>.<action>` |
| `args` | no | What the action is given |
| `timeout` | no | How long its answer is waited for, an hour when left out. The wait for a worker counts |
| `on_error` | no | `fail` (the default): its failure ends the run. `continue`: the run goes on |
| `worker` | no | Only a worker with this label takes it, e.g. `site=fra-1`. May hold a template |
| `next` | no | Where the run goes from here |

### A wait

| Field | Required | What it is |
|---|---|---|
| `name` | yes | |
| `type` | yes | `wait_for_event` |
| `event` | yes | The event's name, in full |
| `match` | no | What its payload must hold, as in a trigger. Templates are filled in when the wait begins |
| `timeout` | yes | When to give up. The step then fails, and the run with it |
| `on_timeout` | no | `fail`, the only value |
| `next` | no | |

The answer of a wait is the event's payload. A person may
[decide](workflow-api.md#steps-that-wait) instead; the answer is then
`{"decision": "approved", "by": "<who>"}`, and a refusal fails the step.

### Next

```yaml
next:
  - audit                                   # always
  - tell: { if: "${steps.check.result.found}" }
  - all_clear: else                         # when no if was taken
```

- A step named alone is always taken.
- `if` is taken when it comes to something: not `false`, `null`, `0`, an
  empty text or an empty list. There are no operators; let an action answer
  with the thing to ask.
- `else` is taken when none of the `if`s beside it was. There is one at
  most, and only beside an `if`.
- A step with no `next` is the end of its branch.

A step several ways lead into waits until each of them is settled. It
begins when at least one was taken, and is `skipped` when none was.

From a step that failed with `on_error: continue`, only the ways always
taken go on.

## Templates

| Template | What it is |
|---|---|
| `${args.X}` | What the run was given |
| `${steps.S.result.X}` | What the step `S` answered |
| `${secrets.X}` | A secret of the settings |

A path goes on with dots: `${steps.check.result.summary.total}`.

- A text that is one template whole becomes the value itself: a number, a
  list, an object. A template inside other text is written into it.
- `${args.X}` reads only an arg the workflow's `args` name.
- `${steps.S…}` reads only a step that every way to this one goes through.
  Otherwise it might not have run.
- A template with no value fails the step.

### Secrets

`${secrets.X}` is a value of `workflows.secrets` in the backplane's
settings:

```json
{ "workflows": { "secrets": { "chat_token": "…" } } }
```

Only the args of an action that takes secrets may name one:
`http.request`. The worker fills it in just before the call. Runs and
answers hold the name, not the value.

```yaml
- name: post
  engine: http
  action: request
  args:
    url: https://chat.example.com/api/messages
    method: POST
    headers: { Authorization: "Bearer ${secrets.chat_token}" }
    body: { text: "${steps.check.result.summary}" }
```

## Spans of time

A whole number and a unit: `30s`, `15m`, `6h`, `1d`.

## See also

- [Workflow actions](workflow-actions.md)
- [Write your first workflow](../tutorials/write-your-first-workflow.md)
- [Wait for an external event](../guides/wait-for-external-event.md)
