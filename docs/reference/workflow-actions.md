# Workflow Actions

What a step of a [workflow](../concepts/workflow-engine.md) can call. A
step names an action as `engine` and `action`; together they are
`<engine>.<action>`.

`GET /api/v0/workflow-actions` lists every action with the JSON Schemas of
its args and answer. It is the place to look for exact fields: products add
their own actions to it.

## The backplane's

Carried out by `cmd/worker`.

| Action | What it does | [Repeatable](../concepts/workflow-workers.md#repeatable-actions) |
|---|---|---|
| `http.request` | Calls an outside service | no |
| `mail.send` | Writes a letter | no |
| `incidents.keep` | Opens, updates and closes incidents by a key | yes |
| `incidents.move` | Takes an incident to a stage | yes |
| `incidents.update` | Changes an incident's description, team or assignee | yes |
| `labels.set`, `labels.remove` | Puts labels on objects of the [estate](estate.md#labels), and takes them off | yes |
| `connectors.send` | Sends tasks to connectors. See [Walks on a schedule](connectors.md#walks-on-a-schedule) | no |
| `connectors.keep_files` | Keeps what agents say of their files | yes |
| `inventory_normalize.account` | Turns a batch of raw records into inventory | yes |
| `inventory_normalize.access_grant_record` | The same, for grants | yes |
| `inventory_normalize.employee` | The same, for employees | yes |
| `inventory_normalize.orgunit` | The same, for org units | yes |
| `inventory_normalize.person` | The same, for persons | no |
| `inventory_normalize.estate` | Lands connectors' reports in the estate | yes |
| `policy_assessment.assess` | Evaluates the policies and keeps the findings | no |
| `access_generate.run` | Works out the initiatives a principal should hold | no |
| `access_plan.plan` | Writes down what is to be done about a principal's accounts. See [Access Plan](access-plans.md) | yes |
| `access_apply.run`, `access_apply.due` | Carries out a plan, or every plan with something due | yes |
| `noop.*` | Small actions with no domain | see below |

## http.request

| Arg | What it is |
|---|---|
| `url` | An `http` or `https` address. Required |
| `method` | `GET` (the default), `POST`, `PUT`, `PATCH`, `DELETE` |
| `headers` | Names and values |
| `body` | A text goes as it is, anything else as JSON. Not with `GET` |

Answers `{status, body}`. `body` is read as JSON when the service says it is
JSON, and is text otherwise.

The step fails when the service answers 400 or more, answers more than
256 KB, or does not answer in 5 minutes. Its args may name
[secrets](workflow-yaml.md#secrets).

## mail.send

| Arg | What it is |
|---|---|
| `to` | A list of addresses. Required |
| `subject`, `text` | Required. The letter is plain text |

Answers `{sent}`, how many addresses it went to. The mail service is the
setting `mail`.

## incidents.*

A workflow keeps an incident under a key of its own, such as `drift:prod`.

**`incidents.keep`** takes what is wrong now and brings the incidents in
line with it. An incident is opened when it has `objects` and none is open
under its key, updated when one is, and closed when `objects` is empty.

| Arg | What it is |
|---|---|
| `product` | Whose incidents they are. Required |
| `key_prefix` | Put before every key, with a colon |
| `incidents` | Up to 50: `key`, `title`, `description`, `team`, `assignee`, `objects` (`id`, `name`, `off`: what is wrong with it) |
| `close` | How one is closed: `to`, the stage, and `answers`, what the way there asks |

Answers `{opened, changed, closed, not_closed, incidents}`.

**`incidents.move`** takes the newest incident of a key to a stage:
`product`, `key`, `to`, `answers`. Answers `{number, stage, moved}`.

**`incidents.update`** changes the newest incident of a key: `product`,
`key`, and any of `description`, `team`, `assignee`. An empty `team` or
`assignee` takes it off. Answers `{number}`.

## labels.*

`labels.set` takes `objects`, a list of ids, and `labels`, keys and values.
`labels.remove` takes `objects` and `keys`. Both answer
`{objects, changed}`: how many were named, and how many stand otherwise
since.

## noop.*

| Action | Args | Answer |
|---|---|---|
| `noop.echo` | `message` | `{message}` |
| `noop.constant` | `value`, any object | `{value}` |
| `noop.sleep` | `sleep_millis`, up to 60000 | `{slept_millis}` |
| `noop.fail` | `message` | None: the step fails with the message |
| `noop.emit` | `event_type`, `payload`, `correlation_id` | `{event_id, event_type, correlation_id}` |

All but `noop.emit` are repeatable. `noop.emit` publishes an event on
`au.events`; its `correlation_id` is the run's id when left out.

## Products'

A product's action begins with the product's name, such as
`atlas.baselines.compare`. The product says what it carries out and does it
with its own worker. See
[Work of a product's worker](workflow-api.md#work-of-a-products-worker).

## In the code

The backplane's actions are Go functions kept by
`internal/core/workflows/registry`. `cmd/worker` registers them, and writes
the list to the database when it starts. An action that no worker has
announced is not there, and a workflow that calls it has a `problem`.

```go
type Handler[A, R any] func(args A, ctx registry.ActionContext) (R, error)
```

| Field of `ActionContext` | What it is |
|---|---|
| `Ctx` | Cancelled when the step is over or its time is up |
| `Tx` | The transaction the answer is kept in. `nil` for an action registered `Outside` |
| `Log` | Structured `slog` logger |
| `Events` | Publishes events to `au.events` |
| `RunID`, `StepID` | |
| `Attempt` | From 1 |
| `WorkerID` | The worker's name |

See [Add a workflow action](../guides/add-workflow-action.md).
