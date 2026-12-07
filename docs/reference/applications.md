# Application

A system the platform governs — a directory, an HR system, a Linux machine — and what a connector needs to reach it. Reconciliation, provisioning, and ingest all operate per-application. The `code` field is the stable machine identifier used by the PDP and policy mapping files.

A task for an application goes to an online connector that carries every one of its `required_connector_tags` and can run the operation, with the application's `config` and `secrets` as its input (see [Where a task goes](connectors.md#where-a-task-goes)). Two products that reach the same machine — one for its packages, one for its accounts — use the same application and the same credentials.

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `name` | string | Display name — can be renamed freely |
| `code` | string | Stable machine ID (`^[a-z0-9][a-z0-9_-]{0,63}$`); used by PDP as `target.application` |
| `config` | JSON object | The open part of a connector's input: an address, a port, a user name. Its fields are the connector's (see the connector's own documentation). |
| `secrets` | JSON object | The secret part: a password, a private key, a token. Write-only: kept in the secret manager and never returned. Where `config` and `secrets` name the same field, the secret one is used. |
| `has_secrets` | boolean | Whether secrets are kept |
| `required_connector_tags` | string[] | Tags a connector must carry, all of them, to be sent this application's tasks. An application with no tags is sent to no connector. Up to 32 tags of up to 64 characters. |
| `is_active` | boolean | Disables the application when false; an inactive application is sent no tasks |
| `object_id` | string \| null | The estate object the application was made of — a VM, a host, a network device (see [Found, not a system yet](estate.md#found-not-a-system-yet)). One application an object. Set on create only |

## API

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/applications` | List all applications |
| `POST` | `/api/v0/applications` | Create. With `object_id`, the application is made of that estate object: its addresses become `config.hosts` unless `config` names `hosts`. An object the estate does not hold, that is gone or is of another kind is refused with `400`; one another application is made of with `409` |
| `PATCH` | `/api/v0/applications/{id}` | Update name, code, config, secrets, tags, or active flag. `secrets` left out stay as they are; `{}` removes them. |
| `DELETE` | `/api/v0/applications/{id}` | Delete, with its secrets |
| `GET` | `/api/v0/applications/{id}/target` | The connection block (see [Connection block](#connection-block)) |
| `PUT` | `/api/v0/applications/{id}/target` | Write the connection block |
| `GET` | `/api/v0/applications/{id}/matching-connector-instances` | Connectors that carry every tag of the application; online ones only unless `?online_only=false` |

## Connection block

What a connector needs to reach the system — an address, a port, an account, a key — is described by the connector itself: every heartbeat announces its `target` fields (see [Key fields](connectors.md#key-fields) of a connector instance). The connectors the application's tags choose must be of one kind; the one heard from last describes the block.

`GET /target` returns every field the connector announces:

```json
{
  "kind": "linux",
  "fields": [
    { "name": "hosts", "type": "list", "secret": false, "required": true, "set": true, "value": ["10.0.0.5"] },
    { "name": "key", "type": "string", "secret": true, "required": false, "set": true }
  ]
}
```

An open field carries its `value`; a secret one says only whether it is `set`.

`PUT /target` takes the block as one JSON object. Open fields go to `config`, secret ones to the secret manager:

- an open field left out is cleared;
- a secret field left out keeps its value, so a host can change without typing the key again; `null` clears it;
- a field the connector does not announce, a value of the wrong type, or a required field missing is refused with `400`.

`409` means no connector that carries the application's tags has sent a heartbeat yet, or the ones that did are of different kinds.

## CLI

| Command | Description |
|---|---|
| `al app list` | List all applications |
| `al app create --name <name> --code <code>` | Create |
| `al app create --name <name> --code <code> --required-tags '["tag"]'` | Create with connector tags |
| `al app create --name <name> --code <code> --object-id <id>` | Make the application of an object found (`al estate discovered`) |
| `al app update --app-id <id> [--name <name>] [--code <code>] [--required-tags '["tag"]'] [--active\|--inactive]` | Change name, code, connector tags or active flag; `--required-tags '[]'` leaves none |
| `al app matching --app-id <id> [--online-only]` | Connectors that carry every tag of the application |
| `al app target show --app-id <id> [--json]` | The connection block; secrets only as set or not |
| `al app target set --app-id <id> --file <block.json>` | Write the connection block from a file, so secrets stay out of the shell history |
| `al app delete --app-id <id>` | Delete |

## Engineering Studio

The **Applications** view lists applications. **Add application…** in the view title asks for the name, the code and the connector tags; **Delete application…** in an application's context menu deletes it after a confirmation. **Make system…** on an object in the **Estate** view asks the same and makes the application of that object, then opens its panel with the hosts filled in. The application panel edits the name, the active flag and the connector tags, and lists the matching connectors. Its **Connection** section is a form of the connection block: open fields are edited in place, a secret is typed hidden — left empty it is kept, **Clear** clears it — and **Save connection** writes the whole block. When the application's connector can install, **Install agent…** beside it puts the agent on the machine (see [Installing an agent](connectors.md#installing-an-agent)); a notification follows the task and ends with the outcome, the steps going to the **Aurelion · Extension** log.

## Errors

| Code | Condition |
|---|---|
| 400 | Validation failure: invalid `name` or `code`, too many or too long tags, an empty patch |
| 409 | `code` already taken by another application; for `/target`, no connector heard from, or connectors of different kinds |
