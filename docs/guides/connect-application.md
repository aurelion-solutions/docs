# How to connect an application

This guide walks through registering a connector, registering a new application in Aurelion and checking that the application's tasks reach the connector.

## What you need

- Aurelion API running at `http://localhost:8000` (or set `AURELION_API_URL`)
- A connector that can reach the system
- The `al` CLI installed

## Step 1: Register the connector with its tags

The tags you give a connector decide which applications' tasks — and credentials — it receives. A task for an application goes to a connector that carries every one of the application's tags.

```bash
curl -s -X POST http://localhost:8000/api/v0/connector-instances \
  -H 'Content-Type: application/json' \
  -d '{"name": "ad.msk-1", "tags": ["ad", "msk"]}'
```

The answer holds the `registration` string. It is shown once: put it into the connector's settings and start the connector. Then check that it is online:

```bash
al app connectors list
```

Example output:
```
ad.msk-1  online  [ad, msk]  last_seen: 2026-04-23T12:00:00Z
```

To change the tags later, without a new registration string: `PATCH /api/v0/connector-instances/ad.msk-1` with `{"tags": [...]}`.

## Step 2: Create the application

```bash
al app create \
  --name "Active Directory" \
  --code ad \
  --required-tags '["ad", "msk"]' \
  --config '{"host": "dc1.corp.example.com", "base_dn": "DC=corp,DC=example,DC=com", "username": "aurelion-reader"}'
```

`--code` is the stable machine identifier. It is used by the Policy Decision Point as `target.application` and in `mapping.yaml`. Choose it carefully — it is harder to change later than `--name`.

`--config` is the open part of what the connector is sent: which fields it needs is described in the connector's own documentation.

`--required-tags` must all be carried by a registered connector, otherwise the application's tasks have nowhere to go. An application without tags is sent to no connector.

On success:
```
id: 550e8400-e29b-41d4-a716-446655440000
name: Active Directory
code: ad
required_connector_tags: ["ad", "msk"]
is_active: true
```

Then give it its secrets — a password, a key, a token. They are kept in the secret manager and never shown again; the application only says `has_secrets: true`:

```bash
curl -s -X PATCH http://localhost:8000/api/v0/applications/550e8400-e29b-41d4-a716-446655440000 \
  -H 'Content-Type: application/json' \
  -d '{"secrets": {"password": "..."}}'
```

## Step 3: Verify the application is listed

```bash
al app list
```

The new application should appear with `active` status.

## Step 4: Send it a task

Send the application an operation its connector can run:

```bash
curl -s -X POST http://localhost:8000/api/v0/connector-tasks \
  -H 'Content-Type: application/json' \
  -d '{"application": "ad", "operation": "list_accounts"}'
```

`202` means the task is out; its `connector` says who got it, and `GET /api/v0/connector-tasks/{id}` shows the result when it comes. `409` means no connector fits, and says why: nobody carries the tags, nobody that carries them can run the operation, or those are offline. Fix the tags on the application (`PATCH /api/v0/applications/{id}`) or on the connector (`PATCH /api/v0/connector-instances/{name}`), or start the connector.

## What's next

With the application registered, you can:

- Ingest raw data via `POST /api/v0/ingest` — see [Reconcile inventory from raw data](run-reconciliation.md)
