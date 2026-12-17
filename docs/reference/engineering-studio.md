# Engineering Studio — Commands and Views

Reference catalog of activity-bar surfaces and contributed commands shipped
by the Engineering Studio VS Code extension. For the configuration
reference, see [Engineering Studio — Configuration](engineering-studio-configuration.md).

The extension contributes one activity-bar container (**Aurelion**) hosting
several tree views, plus a status bar item and a set of commands.

When a call to the backplane fails, views, toasts and panels show one short
sentence: "Couldn't reach the backplane." when it is down, the backplane's
`detail` for a rejected request (`4xx`), and a generic failure for a `5xx`.
The full error is written to the **Aurelion · Extension** output channel.

## Applications view

Lists applications returned by `GET /api/v0/applications`. Clicking an
application opens its panel. Its **Connection** section is a form of the
connection block its connector describes (`GET /api/v0/applications/{id}/target`):
open fields are edited in place; a secret is never shown — its box is empty,
left empty it keeps its value, **Clear** clears it. **Save connection**
(enabled once something changed) writes the whole block
(`PUT /api/v0/applications/{id}/target`); a field that is refused is marked
under its box. Its **Connectors** section lists the
connectors that carry every one of its tags
(`GET /api/v0/applications/{id}/matching-connector-instances`), with their
`instance_id`, tag set, last heartbeat and online status.

Item context menu:

- **Focus Application…** — reveals and selects the application node (also reachable from the command palette as `Aurelion: Reveal applications view`).
- **Aurelion: Show logs for application…** — opens a log stream tab.
- **Aurelion: Toggle log streaming for application** — starts or stops polling for a given application without opening a new tab.
- **Aurelion: Refresh this application** — refreshes a single application row.
- **Delete application…** — after a confirmation, deletes the application with its settings and secrets (`DELETE /api/v0/applications/{id}`) and closes its panel. Connectors stay registered.

View title actions:

- **Aurelion: Add application…** — asks for the name, the code (offered from the name, checked against the backplane's rule as you type) and the connector tags, then creates the application (`POST /api/v0/applications`).
- **Aurelion: Refresh applications** — full reload of the tree.

## Connectors view

Two groups. **Registered** lists every registered connector returned by `GET /api/v0/connector-instances`.
Each row shows the connector's name, its kind and tags; the plug icon is
green while the connector is online. The tooltip adds the software version,
the operations it offers and its last heartbeat (`never` before the first).

Item actions:

- **Edit tags…** (inline tag icon and context menu) — opens an input with the current tags, comma-separated. The entered list replaces the connector's tags (`PATCH /api/v0/connector-instances/{instance_id}`); an empty input leaves it with none. A rejected list shows the backplane's reason.
- **Remove connector…** (context menu) — after a confirmation, deletes the registration (`DELETE /api/v0/connector-instances/{instance_id}`). The backplane refuses the connector's heartbeats from then on; it has to be registered again.

**Agent packages** lists the packages kept (`GET /api/v0/connector-packages`): the file name, then the format, architecture, version and size its name says; *not an agent package* when it says none. **Remove package…** (context menu) removes one after a confirmation.

View title actions:

- **Aurelion: Add agent package…** — picks a file and uploads it. A file whose name says no machine is kept with a warning: no install offers it.
- **Aurelion: Refresh connectors** — full reload of the tree.

## Estate view

Lists, under **Found, not a system yet**, the VMs, hosts and network devices the backplane knows of that no application is made of (`GET /api/v0/estate/discovered`). Each row shows the name, the kind and the first address; the tooltip adds every address, the site and when it was last seen.

Item actions:

- **Make system…** (inline plus icon and context menu) — asks for the name (the object's, to start with), the code and the connector tags, makes the application of the object (`POST /api/v0/applications` with `object_id`) and opens its panel. The object's addresses are already the hosts of its **Connection** form.

View title actions:

- **Aurelion: Refresh estate** — reloads the list.

## Inventory view

A read-only registry of inventory categories. Categories lazy-load on first
expand.

Shipped categories:

- **Customers** — lists customers from `GET /api/v0/customers`. Label: `external_id`. Description: `plan_tier`. Tooltip: `customer_id`, `tenant_id`, `mfa_enabled`, `is_locked`, `updated_at`.
- **Access State** — multi-tab view of the access surface. See [Access State multi-tab category](#access-state-multi-tab-category) below.
- **Account State** — multi-tab view of accounts. See [Account State multi-tab category](#account-state-multi-tab-category) below.

Creating, updating, and deleting inventory records is done through the REST
API or the CLI — no webview forms or quick-pick mutations are exposed from
the Inventory view.

### Accounts category

The Studio lists accounts under an `accounts` node. Rows render from server-side display fields (`application_code`, `subject_display`, `account_display`) — no client-side resolution needed.

View actions:

- **Aurelion: Refresh inventory** — clears every category's cache.
- **Refresh** (category context menu) — reloads a single category; also reachable via the inline retry action on a failed-to-load placeholder.

## Workflows view

Tree of the runs of workflows by status, the workflows themselves and the
workers. Entries, in order:

- **Running** — runs under way, those whose step waits for a free worker included.
- **Waiting** — runs whose step waits for an event or for a decision.
- **Failed**
- **Cancelled**
- **Completed**
- **All workflows** — opens the [list of workflows](#list-of-workflows). Its context menu has **Aurelion: Run a workflow…**.
- **Workers** — opens the [panel of workers](#workers-panel).

The title button **Aurelion: Refresh Workflows** redraws the tree. Open panels
are not affected by it.

### List of runs

Clicking a status opens the panel `Workflow runs · <Status>` with at most 100
runs (`GET /api/v0/workflow-runs?status=<status>&limit=100`). It refreshes
every `aurelion.engineeringStudio.eventsRefreshSeconds` (default 5).

| Column | Shown for | Notes |
|--------|-----------|-------|
| Workflow | every status | |
| Status | every status | |
| Trigger | every status | What started the run. |
| Created (UTC) | every status | |
| Duration | completed, failed, cancelled | `Xs` or `Xm Ys`. |
| Finished (UTC) | completed, failed, cancelled | |
| Why | failed, cancelled | The run's error. |

Every row has one button:

| Button | Runs | Call |
|--------|------|------|
| **Cancel** | running, waiting | `POST /api/v0/workflow-runs/{id}/cancel` |
| **Run again** | completed, failed, cancelled | `POST /api/v0/workflow-runs/{id}/again`; starts a new run with the same args |

Both ask for a confirmation first. The outcome, or the reason the backplane
refused, is shown as a message, and the panel is read again. The call names
who acts: the person signed in to the backplane, or the user of the machine
when nobody is.

Clicking a row opens the panel of that run.

### Run panel

Titled `Run · <workflow> · <first 8 characters of the id>` and backed by
`GET /api/v0/workflow-runs/{id}`. It refreshes as the list does, and stops
once the run has completed, failed or been cancelled.

- **Header** — status, trigger, workflow and its version, run id, who started it, when it was created and finished, and the error if there is one.
- **Run args** — what the run was given, as JSON. Absent when it was given nothing.
- **Graph** — the steps of the workflow as it was when the run started, and the ways between them. A step's colour is its status; steps the run did not come to are faint and dashed. Clicking a step shows its args, and its result or error.
- **Steps** — the steps the run came to, in the order of the file: name, what it does, status, attempt, the worker that took it, start, finish and error.

A step that waits has two buttons, **Approve** and **Refuse**. Both ask for a
confirmation and call `POST /api/v0/workflow-steps/{id}/decision`. After an
approval the run goes on; after a refusal it fails.

### List of workflows

The panel `All workflows` lists every workflow, those that cannot run
included (`GET /api/v0/workflows`). It does not refresh by itself; reopen it
to read the list again.

| Column | Notes |
|--------|-------|
| Name | |
| Version | Empty when the file does not read. |
| Cartridge | The cartridge the file belongs to. |
| Triggers | The routing key or the schedule of a single trigger; the types when there are several. |
| Steps | How many. |
| Last run | Status of the last run. |
| Problem | Why the workflow cannot run; empty when it can. |

Clicking a row opens the panel of that workflow.

### Workflow panel

Titled `Workflow · <name>` and backed by `GET /api/v0/workflows/{name}`. It
does not refresh by itself.

- **Header** — why the workflow cannot run, if it cannot; version, cartridge and file.
- **Graph** — its steps and the ways between them, each way with its condition. Clicking a step shows its args as the file says them.
- **Triggers** — type, routing key, schedule and match of each. A workflow without triggers shows **Started by hand only**.
- **Runs** — its runs, 20 a page. Clicking one opens the [run panel](#run-panel).

### Workers panel

Lists the workers that carry steps out (`GET /api/v0/workflow-workers`), one
section for each owner: the backplane and every product. Columns: name,
online or offline, labels, when it started and when it was last seen. It
refreshes as the list of runs does. See
[Workflow workers](../concepts/workflow-workers.md).

### Running a workflow

Right-click **All workflows** and choose **Aurelion: Run a workflow…**. The
form has:

- **Workflow** — the workflows that can run.
- **Args (JSON object)** — for example `{"env": "prod"}`; `{}` for none. Anything but a JSON object is refused before a call is made.

**Trigger run** calls `POST /api/v0/workflows/{name}/runs`. When the run
starts, the form closes. When the backplane refuses it, the reason is shown in
the form, and the args can be corrected and sent again.

See [Workflow API](workflow-api.md) for the calls.

## Workflow YAML editing

The extension completes and checks workflow files: any `*.yaml` file directly
in a directory named `workflows`. The fields themselves are described in
[Workflow YAML](workflow-yaml.md).

The JSON Schema comes from one of two places:

1. **The backplane** — `GET /.well-known/workflow-schema.json`, which knows the actions this backplane has and their args. It is fetched when the extension starts, when the backplane or its settings change, and after signing in or out.
2. **The bundled copy** — `schemas/aurelion-workflow.schema.json`, used when the backplane's schema cannot be fetched within 5 seconds.

The [Red Hat YAML extension](https://marketplace.visualstudio.com/items?itemName=redhat.vscode-yaml)
(`redhat.vscode-yaml`) does the completing and checking; VS Code installs it
together with Engineering Studio.

Which schema is in use is written to the **Aurelion · Extension** output
channel:

| Line | Meaning |
|------|---------|
| `workflow_schema.live_override_applied` | The backplane's schema is in use. |
| `workflow_schema.fallback … reason=<reason>` | The bundled copy is in use. The reason is `timeout`, `network`, `status_<code>`, `malformed_json` (the answer is not a JSON object) or `empty_apiBaseUrl` (no address is set). |
| `workflow_schema.bundled_schema_unreadable` | The bundled copy could not be read. |
| `workflow_schema.yaml_extension_missing`, `workflow_schema.yaml_exports_missing`, `workflow_schema.yaml_registerContributor_missing` | The YAML extension is absent or cannot take the backplane's schema. |

## Log streaming

Invoking **Aurelion: Show logs for application…** either from a tree item
or the command palette opens a virtual document backed by the
`/api/v0/log-buffer` endpoint. The document appends new events on each
tick of `logStreamPollMs`. The tab is read-only; close it to stop
rendering, or use **Toggle log streaming** to pause without closing.

If the tree refreshes while the quick-pick is open and the selected
application is no longer present, the command exits with an informational
message rather than opening a stale stream.

## Status bar

A status bar item on the left shows `N / M connectors online` across all
applications. Clicking it runs **Aurelion: Reveal applications view**.
When the last refresh failed, the item renders in a warning state; the
underlying error is in the **Aurelion · Extension** output channel.

## Commands

| Command id | Palette title |
|------------|---------------|
| `aurelion.refreshApplications` | Aurelion: Refresh applications |
| `aurelion.openLogs` | Aurelion: Show logs for application… |
| `aurelion.toggleLogStreaming` | Aurelion: Toggle log streaming for application |
| `aurelion.focusApplicationsView` | Aurelion: Reveal applications view |
| `aurelion.createApplication` | Aurelion: Add application… |
| `aurelion.refreshConnectors` | Aurelion: Refresh connectors |
| `aurelion.refreshEstate` | Aurelion: Refresh estate |
| `aurelion.addConnectorPackage` | Aurelion: Add agent package… |
| `aurelion.refreshInventory` | Aurelion: Refresh inventory |
| `aurelion.focusInventoryView` | Aurelion: Reveal inventory view |
| `aurelion.refreshWorkflows` | Aurelion: Refresh Workflows |

`aurelion.refreshApplication`, `aurelion.refreshInventoryCategory`,
`aurelion.deleteApplication`, `aurelion.makeSystem`, `aurelion.installAgent`, `aurelion.removeConnectorPackage`, `aurelion.editConnectorTags`, `aurelion.removeConnector`, `aurelion.focusApplication`,
and `aurelion.triggerWorkflowRun` are internal — bound to webview row
actions or tree context menus and hidden from the command palette via
`"when": "false"`. `aurelion.triggerWorkflowRun` is in the context menu of
**All workflows** in the Workflows view; it takes no arguments.
