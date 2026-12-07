# Data Lake

Batch-oriented storage for connector and staging data. Connectors and ingest write large record sets to the lake instead of inline; downstream engines reference a batch by `(provider, storage_key)` and read it back. The lake is reached through the `storage.Storage` contract — writers never import a concrete backend.

## The storage contract

Every backend implements one interface:

| Method | Signature | Notes |
|---|---|---|
| `WriteBatch` | `(ctx, datasetType string, records []map[string]any) (storageKey string, err)` | Persist a batch under a dataset namespace; returns an opaque `storage_key`. |
| `ReadBatch` | `(ctx, storageKey string) ([]map[string]any, err)` | Read records back by key. Returns `ErrNotFound` when the key is absent. |
| `DeleteBatch` | `(ctx, storageKey string) error` | Remove the batch. |
| `AntiJoin` | `(ctx, datasetType string, candidates []Candidate) (AntiJoinResult, err)` | Classify `(external_id, hash)` candidates against the latest revision per `external_id` already in the lake. Pure read. |

`datasetType` is the logical namespace for the batch (`account`, `employee`, `access_grant_record`, `org_unit`, …). Backends may use it to partition writes; the value is not interpreted beyond rejecting path-traversal characters.

### Record shape

Each record is a map with three top-level keys:

| Key | Source | Contents |
|---|---|---|
| `external_id` | source | Identifier of the record in the source system. |
| `meta` | backplane | Added on write: `hash`, `committed_at`, `correlation_id`. |
| `payload` | source | Whatever the source sent, verbatim. |

### AntiJoin

`AntiJoin` answers "of these candidates, which are new and which changed" without mutating the lake:

| Field | Meaning |
|---|---|
| `NewIDs` | `external_id`s with no row in the lake yet. |
| `ChangedIDs` | `external_id`s whose latest stored hash differs from the candidate's. |

Anything in the input listed in neither is unchanged. Ingest uses this to write only the delta.

## Provider selection

Providers are resolved by name through a factory. The composition root registers every backend and asks for the configured one; an unknown name returns an error listing the registered providers.

| Name | Status | Notes |
|---|---|---|
| `file` | active | Local JSONL batches under `../infra/local/.lake/`. The development backend. |
| `s3` | placeholder | Reserves the slot for an S3-compatible object store. Calls return `ErrNotImplemented`. |
| `iceberg` | placeholder | Reserves the slot for an Apache Iceberg table-format backend. Calls return `ErrNotImplemented`. |

The active provider is `file`. Selecting a placeholder provider does not fail at registration — the factory hands back the instance — but every batch call against it returns `ErrNotImplemented`.

## File provider

The `file` backend writes one batch as JSONL (one record per line):

```
<base>/<datasetType>/<uuid>.jsonl
```

The base path defaults to `../infra/local/.lake` — the monorepo's local infra directory, so the lake is shared across the monorepo's runtimes without polluting any single project tree. The directory is created on first write; its absence at startup is not an error. A `datasetType` containing `..`, `/`, or `\` is rejected to prevent path traversal.

## See also

- [Reconciliation](../concepts/reconciliation.md) — when the lake is on the write path.
- [Normalization](../concepts/normalization.md) — how normalize actions read batches back from the lake and project them into Postgres.
