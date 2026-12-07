# Normalization

Normalization is the path raw connector data takes to become canonical inventory. It happens inside the `inventory_normalize` actions, one record at a time, as a batch is reconciled.

## Why it exists

Each source describes access in its own language. In an ACL: `verb=admin`. In SAP: `tcode=FB01`. In a database: `GRANT SELECT ON table`. Aurelion has one action vocabulary (`read`, `write`, `execute`, `admin`, `use`, `own`). A capability mapping's `action_slug` filter speaks that vocabulary, so the raw verb must be translated to it before a grant can match a rule.

The same is true for identity: a source identifies a person by an employee number, an email, or a login. Normalization resolves those source-specific identifiers to one canonical `Person` and `Employment`.

## Where it runs

Normalization is not a separate runtime. It is the per-record work each normalize action does while reconciling a lake batch:

```
lake record
    │
    ▼
[1] validate required payload fields (e.g. application_id, username)
    │
    ▼
[2] translate source vocabulary → canonical (action slug, attributes)
    │
    ▼
[3] resolve the canonical entity (Person, Account, Resource, …)
    │
    ▼
[4] upsert the inventory row on its natural key
```

For the full batch-level flow and the matching that drives steps 3–4, see [Reconciliation](reconciliation.md).

## Idempotency

Each step is replay-safe:

- An already-processed source record is skipped (the `employee` action records `employment_record_matches`).
- An entity that already exists is resolved and reused, not duplicated.
- An inventory row that already exists is upserted on its natural key — `(application_id, username)` for accounts, the grant lineage key for capability grants.

So a normalize action can run over the same batch any number of times with the same result.

## The action contract

Each `inventory_normalize` action:

1. Reads the batch's lake file via `platform/storage`.
2. Translates and resolves each record as above.
3. Writes within the pipeline step's transaction — a record reconciles fully or not at all.
4. Emits per-entity events through its service layer (for example `inventory.account.*`), never directly from the action body.

## Events emitted

A normalize action emits no `normalization.*` events of its own. It is composition: each inventory write emits its own event when state changes, which avoids redundant events that carry no new information.

| Event | When |
|---|---|
| `inventory.person.created` | A new Person is resolved |
| `inventory.employment.created` / `.updated` / `.ended` | An Employment is reconciled |
| `inventory.employee_record.matched` / `.unmatched` | A source record is or is not resolved to an employment |
| `inventory.org_unit.created` / `.updated` | An org-unit node is reconciled |

For the canonical envelope and the two-bus model, see [Events and Logs](events.md).
