# Estate

What connectors found of the infrastructure: objects and the relations between them. A connector's `collect` report is landed here; products read the estate as a feed of what changed and keep a copy of their own.

## Objects

| Field | Type | Notes |
|---|---|---|
| `id` | string | Given by the connector that reports the object, so a report of it again finds it |
| `kind` | string | What it is — see the kinds below |
| `layer` | string \| null | The layer the kind runs on; `null` for a network |
| `name` | string | As the source names it |
| `site` | string \| null | Where it is — see [Sites](#sites) |
| `attrs` | object | What its sources said of it, by the kind's own field names. Two sources that report one object add up; a key both give takes the newer value |
| `labels` | object | What people and products put on it — see [Labels](#labels) |
| `expected` | object \| null | `{by, since}`: the product that expects it and since when, for an object no report has brought yet — see [Expected](#expected). `null` for everything connectors found |
| `gone` | boolean | Sources saw it and none does any more. A gone object is kept with everything it had |
| `seen_at` | time | The last report that carried it |

An object runs on one of five layers, from the ground up:

| Layer | Kinds that run | Groups that file them |
|---|---|---|
| `hardware` | `host`, `storage`, `netdevice` | `cluster` |
| `virtualization` | `vm` | `vcenter`, `vcd`, `ovdc`, `vapp` |
| `os` | `machine` | |
| `container` | `container` | `kubernetes`, `namespace`, `deployment`, `replicaset`, `statefulset`, `daemonset`, `cronjob`, `job`, `pod` |
| `component` | `component`, `java` | |

A group runs nothing: objects are filed under it. The networks — `vlan`, `vswitch`, `switch`, `ovdcnetwork`, `vappnetwork` — are on no layer.

## Relations

| Kind | Meaning |
|---|---|
| `stands_on` | An object on the one it runs on — a VM on its host, a container on its machine |
| `member_of` | Filed under a group — a VM in its vApp, a pod in its ReplicaSet |
| `attached_to` | On a network — a VM on a VLAN |
| `connects_to` | A network on the one that carries it |

A relation's end may be another name of an object (an alias, such as `smbios:<uuid>` for a VM), for a report that cannot know the object's id. A relation to an object no report has brought yet waits, and is made when the object comes.

## Packages

A machine's or a container's `packages`, when its report lists them, are kept apart from its attributes; the `packages` attribute then says how many there are. A container reported with its image's id and no packages has those its image was found to hold before.

## How a report lands

The workflow `inventory.normalize.estate` runs every 30 seconds: it reads the connector tasks that ended since the reading before and lands each `collect` and each `sweep` once.

A sweep reports the devices it found on a range. Each lands as a `netdevice` under the id it answered with — for SNMPv3, `snmpv3:<engine id>` — so a device found again, from any address, is the same object. Its `attrs` hold the `addresses` it answered on, its `maker` and `protocol`. A sweep's report is never `complete`: finding nothing forgets nothing.

A network device a `collect` brings for the first time is the device the same connector's sweep found and nothing has walked yet, when one of its interfaces holds an address that device answered at. The found device's id becomes another name of the walked one: its sightings, its labels and the site a person gave it pass to it, and the found device is `gone`. A device found again by a later sweep lands on the walked one. A device holding the addresses of several found ones is matched to none. Behind one connector, two segments that reuse the same addresses — VRFs, NAT — are still taken for one device.

- A known id takes the new facts on top of what it had; a new one is added, at no site.
- A report marked `complete` is all its source has. A relation the source brought before the task went out and not now is forgotten; an object is no longer seen by it. An object no source sees is `gone`.
- Machines cloned from one image whose machine-id was not made anew report under one id. A machine says what it stands on (`smbios:…` or `mac:…`); a report whose machine stands on another VM than the one its id holds is taken in under ids of its own, so each clone is a machine apart.
- A report that cannot be read — an unknown kind of object or relation — is refused whole, and its task is not read again.

## Sites

A site is the place hardware stands at. No report says it: a person gives a site to the lowest thing seen of a column — a host, a VM whose host nobody reports, a machine with nothing known under it — or to a network.

- What runs is at the site of what it stands on; when that is at none, at the site it was given itself.
- A group is at the one site everything filed under it is at; at none when its members are at several.

So what an object stands on has the last word: a VM given one site and seen later on a host at another is at the host's.

## Labels

A label is a key and a value people and products put on an object: `team` → `billing`. No connector brings one — what a source calls a label is one of the object's `attrs` — and no report takes one off. Every product reads the same labels, so one set from Atlas is seen by all.

A key is up to 63 letters, digits, `_`, `.` and `-`, beginning with a letter or a digit. A value is text of up to 256 characters.

## Expected

A product may know of something before any connector finds it: a VM of a plan that is still to be made. It says so, and the object waits in the estate, marked `expected`. People and products can label it and give it a site as they do any other.

- Its id begins with `expected:`, and the product makes it. It may list other `names` the object could be reported under.
- Once a report brings an object of the same kind that goes by its name or one of `names` — by its own name or the `hostname` its guest gives, case and spaces aside — the expected one is taken out. Its labels pass to the one reported, under those it has, and so does the site, when that one was given none.
- It is not found: `discovered` does not list it, and no application can be made of it.

A product that only wants what is really there passes by objects whose `expected` is not `null`.

## API

| Method | Path | Notes |
|---|---|---|
| `GET` | `/api/v0/estate/discovered` | Found, not a system yet — see below |
| `GET` | `/api/v0/estate/changes` | The feed — see below |
| `GET` | `/api/v0/estate/sightings` | Who sees what, and when each last brought it — see below |
| `GET` | `/api/v0/estate/landings?task=<id>&task=<id>` | What became of these tasks' reports, 1 to 200 tasks — see below |
| `PUT` | `/api/v0/estate/sites` | Body `{ids, site, by}`. Gives the site to those of the objects one can be given to; `site: null` takes it back. Answers `{given}` — how many took it |
| `PUT` | `/api/v0/estate/expected` | Body `{objects}`, each `{id, kind, name, names, attrs, since}`: all the calling product expects, in place of what it expected before; an empty list for nothing. One that is there already is passed by; one that waited already keeps its `since`, its labels and its site; one not listed any more is taken out. What other products expect is not touched. `204`; `400` for an object that does not say what it is, `409` for an id another product expects an object under |
| `PATCH` | `/api/v0/estate/labels` | Body `{ids, set, remove}`. Sets the labels of `set` (`{key: value}`) on the objects and takes off those whose keys `remove` lists; a key in both is set. Answers `{changed}` — the ids of the objects that stand otherwise since; one that already stood so, or that the estate does not hold, is left out. `400` when there is nothing to change, or a key or a value is not one a label may have |
| `POST` | `/api/v0/estate/sites/rename` | Body `{from, to}`. A site under a new name wherever the old one stands. `204` |

### Found, not a system yet

`GET /api/v0/estate/discovered` answers `{discovered}`: the VMs, hosts and network devices the estate holds that no application is made of. An object that is `gone` is left out, and so is one a machine was read on, or a network device a collect walks — those are reached already. An application made of a device found keeps it taken once the device is walked under another id. Ordered by kind, then name.

| Field | Notes |
|---|---|
| `id`, `kind`, `name`, `site` | The object |
| `addresses` | Where it answers, the likeliest first: the addresses a sweep found it on, those of its network cards, its host name in the guest; a host's own name |
| `first_seen_at`, `last_seen_at` | When sources first and last brought it |

An application made of one (`POST /api/v0/applications` with `object_id`, see [Application](applications.md)) takes it off the list.

| CLI | |
|---|---|
| `al estate discovered [--json]` | The list: id, kind, name and addresses |

In Engineering Studio the **Estate** view lists them under **Found, not a system yet**.

### The feed

`GET /api/v0/estate/changes` gives the objects in the order they last changed, each once, as it is now.

| Parameter | Notes |
|---|---|
| `since` | Seconds since 1970-01-01 UTC. Begins a read a minute before that moment; with neither `since` nor `after`, the read begins at the first object |
| `after` | The `next` of the page before: goes on with a read |
| `limit` | 1 to 200; 50 when not given |

The answer is `{changes, next}`. Each of `changes` is `{id, changed_at, object}`: when the object last changed, in seconds, and the object with its `relations` (those from it: `{to, kind, attrs, source}`, `source` being who brought it last), `given` (the site a person gave it, `{site, by, at}`, or `null`), `seen_by` (when each source saw it, the earliest first: `{source, since, until, seen_at}`, `until` being `null` while it still does) and its `packages` (`{name, version, arch, source?}`). `object` is `null` for an object that was taken out, which happens only to one that was `expected`: a reader drops it. `next` is `null` on the last page.

An object counts as changed when what the feed tells of it does: the object itself, a relation from it, a package it has, its site, its labels, whether it is gone. A scan that finds everything as it was changes nothing.

A reader keeps the greatest `changed_at` it was told and begins its next read from it. What is told twice is the same object: keep it by its `id`.

### Sightings

A scan that finds an object as it was is no change to it, so the feed does not tell it. `GET /api/v0/estate/sightings` does: every object a source still sees, with when that source last brought it, in the order of those moments.

| Parameter | Notes |
|---|---|
| `since` | Seconds since 1970-01-01 UTC. Begins a read a minute before that moment; with neither `since` nor `after`, the read begins at the first sighting |
| `after` | The `next` of the page before: goes on with a read |
| `limit` | 1 to 5000; 1000 when not given |

The answer is `{sightings, next}`. Each of `sightings` is `{id, source, seen_at}`. `next` is `null` on the last page. A reader keeps the latest `seen_at` it was told, in whole seconds, and begins its next read from it.

### Landings

`GET /api/v0/estate/landings` answers `{landings}`: one for each of the tasks named whose reports were taken in, or could not be. A task not read yet is left out.

| Field | Notes |
|---|---|
| `task_id` | The connector task |
| `landed_at` | When its reports were taken in |
| `objects`, `relations` | How many the reports carried |
| `waiting` | Relations left waiting for an object no report has brought yet |
| `added` | Objects the reports brought that the estate did not have |
| `changed` | Objects they brought that stand otherwise since — an attribute, a relation, a package, who sees it; an object counts once |
| `missing` | Objects a complete report's source brought before and brings no more |
| `error` | Why the reports could not be read; empty when they were |
