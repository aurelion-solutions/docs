# Connector Instance

A connector registered with the platform. An admin registers it by name, gives it its tags and receives a registration string; the connector process is started with that string and announces itself with signed heartbeats. A task for an application goes to an online connector that carries every one of the application's `required_connector_tags` and can run the operation (see [Where a task goes](#where-a-task-goes)).

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Row ID in the registry |
| `instance_id` | string | The name the connector is registered under, used as its RabbitMQ routing key (e.g. `vcenter.msk-1`). Lower-case letters, digits, dots and dashes. |
| `kind` | string | What the connector is, as its last heartbeat said (e.g. `linux`) |
| `software` | string | The connector's version, as its last heartbeat said |
| `tags` | string[] | What the connector may be sent, given by the admin. Up to 32 tags of up to 64 characters. |
| `operations` | string[] | Operations the instance can run, as its last heartbeat said |
| `every_instance` | boolean | Whether every running copy of the connector takes each task and answers for itself (see [A connector on every machine](#a-connector-on-every-machine)) |
| `target` | object[] | What a system this connector is sent to holds, as its last heartbeat said: each field's `name`, `type` (`string`, `integer`, `boolean` or `list` of strings), and whether it is `secret` or `required`. `[]` until the first heartbeat. |
| `is_online` | boolean | Whether a heartbeat was accepted within the last two minutes |
| `last_seen_at` | datetime or null | Time of the last accepted heartbeat; null until the first one |

## Registration

Registering a name returns a `registration` string:

```text
au_v1:<name>:<secret>:<platform's public signing key>
```

The string is shown once and goes into the connector's settings. The platform keeps only the public keys derived from the secret, so it cannot show the string again. Registering the same name again issues a new string; the previous one stops working.

A heartbeat is accepted only when it comes from a registered name and is signed with the keys of that registration. A connector that was registered but never started, or whose heartbeats are refused, stays offline and receives no work.

The tags are the admin's: they decide which applications' tasks, with their credentials, a connector receives. They are given at registration and changed with `PATCH`, which keeps the registration string working. A connector cannot give itself tags: tags in its heartbeats are ignored. Registering a name again without `tags` keeps the ones it has.

## API

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v0/connector-instances` | Register a connector: body `{"name": "linux.msk-1", "tags": ["linux", "msk"]}`. Returns the instance and its `registration` string. |
| `GET` | `/api/v0/connector-instances` | List all instances |
| `GET` | `/api/v0/connector-instances/{instance_id}` | Get by `instance_id` (not UUID) |
| `PATCH` | `/api/v0/connector-instances/{instance_id}` | Replace the tags: body `{"tags": ["linux", "spb"]}` |
| `DELETE` | `/api/v0/connector-instances/{instance_id}` | Remove the registration |

## Tasks

The platform reaches a connector by sending it a **task**: one operation with its input. The task is signed by the platform and its input is sealed for that connector alone. The connector answers that it took the task and then sends the result. Every result is stored as the connector sent it.

| Status | Meaning |
|---|---|
| `sent` | On the connector's queue. |
| `taken` | A connector instance has it. |
| `ok` | Done; the results hold the report. |
| `refused` | The connector did not run it: unknown operation, an expired task, input it cannot open. |
| `failed`, `auth`, `unreachable` | The operation ran and did not succeed; `error` says why. |
| `timeout` | The connector stopped waiting for the operation. The operation may still have done its work. |
| `expired` | Nobody took the task before `expires_at`. |
| `incomplete` | Every copy of the connector was to answer, and not all did, or not all ended ok; `error` names them. |

A task is good for five minutes at most. If a connector loses the message broker before its result is out, the task is handed over and runs again; the first ending stands, and what a later run answered is stored among the results. The task's input is not stored. A task is not sent again by itself: one whose connector stopped on the way expires or stays `taken`.

### Where a task goes

A task names where it goes in one of three ways:

| Field | The task goes to | Its input |
|---|---|---|
| `application` | The connector the application's tags choose. An id or a code. | The application's `config` with its secrets laid over it. Fields in `target` only add to it: where both name a field, the application's is used. |
| `tags` | The connector these tags choose. | `target` — for a task that is about no application, such as a sweep of an address range. |
| `connector` | The connector registered under that name — the way to reach an agent. | `target` |

The connector chosen by tags is the first, by name, that carries every tag, can run the operation and is online. Several copies of one connector started with the same registration string share its work: any of them takes the task. With no tags, or no connector that fits, nothing is sent and the answer is `409` with the reason: no tags, nobody carries them, nobody that carries them can run the operation, or those that can are offline.

A task for an application carries the application's `code` as `target_name`. An application that is not active is sent nothing.

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v0/connector-tasks` | Send a task: body `{"application": "web01", "operation": "collect"}`, or `{"tags": [...]}` / `{"connector": "..."}` with `"target": {...}`. Optional: `result_storage`, `expires_in_seconds` (1–300), `correlation_id`, `target_name`. Returns `202` and the task; `404` for an application or a connector that is not there; `409` when no connector fits. |
| `GET` | `/api/v0/connector-tasks` | List tasks, newest first. `?connector=<name>`, `?target_name=<application code>`, `?limit=` (up to 500). With `?ended_since=<time>` (RFC 3339): only the tasks that ended at that moment or later, in the order they ended. |
| `GET` | `/api/v0/connector-tasks/{task_id}` | One task with all its results, and its `runs` when every copy of the connector was to answer. |

A program that keeps a copy of what connectors report reads the ended tasks with `ended_since`, remembers the `finished_at` of the last one it saw and asks from there next time.

### A connector on every machine

Some connectors run one copy on every machine of a cluster, all under one registration, and each copy sees only its own machine — for example an agent that reads what is inside the containers running on its node. Such a connector reports `every_instance: true`.

A task sent to it goes to every running copy, and each answers for its own machine:

- The platform waits for the copies that were alive when the task was sent. The task's `runs` list one entry per copy: `instance` (the copy's name, usually its machine), `status` (`sent`, `taken`, then how its result ended), `error`.
- Each result carries the `instance` it came from.
- The task is `ok` when every copy answered ok.
- A copy that has not taken the task by `expires_at` is no longer waited for. The task is then `incomplete`, and its `error` names the copies that did not answer and those that did not end ok. A copy that did take the task is waited for until it answers.
- If every copy answered and all ended the same other way — each refused an operation it does not know — the task ends that way.

## Agents

An agent is a connector that runs on the machine it tells of and speaks
first: whenever a file it watches changes, it sends a signed `files`
message, with no task asking for it. It is registered as any connector
is, and its heartbeats are taken the same way.

A `files` message goes to the ingest exchange `au.ingest` under the
routing key `connector_files`. It is taken only when it is signed with
the key its sender is registered with; the sender is read from the
message, never from a header. A message taken is kept whole in the lake
and then in the order it was kept, its body untouched.

| Method | Path | Description |
|---|---|---|
| `GET` | `/api/v0/connector-files` | The messages kept, oldest first: `seq`, `id`, `connector`, `correlation_id`, `sent_at`, `received_at`, `body`. `?after=<seq>` gives only those kept after that one; `?limit=` up to 1000. |

A program that keeps a copy of what agents report remembers the `seq`
of the last message it read and asks with `after` from there. The same
message delivered twice is kept once. Messages are numbered as they are
kept, which is almost always the order they were sent in; a reader that
must be sure checks the digest each message carries.

The workflow `connectors.keep_files` moves a received batch from the
lake into the list; it needs the ingester and a worker running.

### Installing an agent

`POST /api/v0/connector-tasks/install` with `{"application": "<id or code>"}` puts the agent on the machine the application is:

1. the agent is registered as `agent.<code>` — anew, so an agent installed there before is no longer trusted;
2. the application's connector is sent an `install` task with the application's connection block, the new registration string and every agent package kept (see [Packages](#packages));
3. the connector reaches the machine, takes the package for its platform and installs it.

It answers `202` and the task, as `POST /connector-tasks` does. The task's result carries the steps taken, `{"steps": [{"what", "ok", "output"}]}`, whether the install went through or not. `404`: no such application. `409`: no agent package is kept, or no connector of the application can install.

## Packages

Some connectors install software on the machines they reach — an agent,
a scanner. The files are kept by the platform, each known by the SHA-256
of its content. A connector that needs one asks for it by that hash and
gets it back over the message broker in signed parts; it checks the hash
before using the file. A task that needs a file names it in its input by
hash and size.

A file is at most 64 MiB. The same content uploaded twice is kept once,
under the name it came with first.

The file's name says the machine a package is for, and an install offers only the packages whose names do: `<product>_<version>[-<revision>]_<arch>.deb`, `<product>-<version>-<release>.<arch>.rpm`, or `<product>-<version>[-r<n>]-[linux-|windows-]<arch>` with `.tar.gz`, `.zip`, `.msi` or `.apk`. The architecture is `amd64` (`x86_64`, `x64`) or `arm64` (`aarch64`). The scanner (`syft…`) is kept the same way and is never offered as an agent.

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v0/connector-packages` | Upload a file: a multipart form with one part, `file`. Returns `201` and `{"sha256", "name", "size", "added_at", "format", "arch", "version"}`; the last three are what the name says, `null` when it says no machine. |
| `GET` | `/api/v0/connector-packages` | List the files kept, newest first, without their content. |
| `DELETE` | `/api/v0/connector-packages/{sha256}` | Remove a file. Returns `204`. |

## Walks on a schedule

What a connector is sent to — a vCenter, a cluster, a Linux machine — is
an [application](applications.md): its address and settings in `config`,
its password or key in `secrets`, the connector chosen by its tags.

The [workflow action](workflow-actions.md) `connectors.send` sends one task for each
application and finishes as soon as the tasks are out. Put it in a
workflow with a `schedule` trigger and the applications are walked on
that schedule:

```yaml
workflow:
  name: estate.collect
  version: 1
  schema_version: 1
  triggers:
    - type: schedule
      every: 24h
  steps:
    - name: walk
      engine: connectors
      action: send
      args:
        operation: collect
        tags: [linux, msk]
```

| Argument | Description |
|---|---|
| `operation` | What the connectors are asked to do. Required. |
| `applications` | Codes of the applications to send to. |
| `tags` | In place of `applications`: every active application whose `required_connector_tags` include all of these. |

The step's result lists the tasks sent (`sent`: application, connector,
`task_id`) and the applications no task went out for (`failed`:
application, error). The step fails only when no task went out. Each task carries the
run's id as its `correlation_id`; the answers are read with the
task endpoints above.

## CLI

| Command | Description |
|---|---|
| `al app connectors list` | List all instances |
| `al app connectors list --json` | List as raw JSON |
| `al app connectors get <instance_id>` | Get by instance ID |
| `al app connectors tags <instance_id> --tags '["tag"]'` | Replace the tags; `'[]'` leaves none |
| `al app connectors remove <instance_id>` | Delete the registration; its heartbeats are refused from then on |
| `al app connectors packages list [--json]` | The packages kept: name, the machine it is for, size, hash |
| `al app connectors packages add --file <path>` | Upload a package |
| `al app connectors packages remove --sha256 <hash>` | Remove a package |
| `al app install-agent --app-id <id or code> [--no-wait] [--json]` | Install the agent on the system's machine; waits for the connector and prints each step |

The Engineering Studio **Connectors** view does the same: under **Registered** it lists the instances, **Edit tags…** replaces an instance's tags and **Remove connector…** deletes its registration; under **Agent packages** it lists the packages, **Add agent package…** in the view title uploads one and **Remove package…** removes it. **Install agent…** — on an application in the Applications view, or in the **Connection** section of its panel when its connector can install — sends the install and shows the steps when the connector answers.
