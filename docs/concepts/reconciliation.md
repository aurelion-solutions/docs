# Reconciliation

Reconciliation answers one question: *given the latest raw data a connector pushed, what should Inventory look like?* It turns deduplicated lake records into resolved Postgres inventory — people, employments, accounts, capability grants.

Reconciliation is not a batch job you trigger. It is continuous and event-driven: every time a fresh batch lands in the lake, the matching normalize action runs and converges Inventory toward the new raw state.

## The trigger chain

```
connector / POST /ingest
        │
        ▼
inventory_ingest  ──(writes only changed records)──►  data lake
        │
        ▼  inventory.ingest.batch_received
backplane
        │
        ▼  one-step workflow per dataset_type
inventory_normalize action
        │
        ▼
Postgres inventory  (persons, employments, accounts, capability_grants)
```

`inventory_ingest` is the single lake writer. It hashes each record, anti-joins against the lake's current state, and writes only the new and changed rows — then emits `inventory.ingest.batch_received`. That event starts a one-step [workflow](workflow-engine.md) for its `dataset_type`, whose single step is the matching normalize action.

## One action per dataset type

A normalize action reads the batch's lake file and reconciles its records into the corresponding inventory slice. Each action owns one `dataset_type`:

| `dataset_type` | Normalize action | Reconciles into |
|---|---|---|
| `employee` | `inventory_normalize.employee` | `persons`, `person_attributes`, `employments`, `employment_record_matches` |
| `account` | `inventory_normalize.account` | `accounts` |
| `access_grant_record` | `inventory_normalize.access_grant_record` | `capability_grants` |
| `orgunit` | `inventory_normalize.orgunit` | `org_units` |

Each action is idempotent. A record already processed is skipped; a record that maps to an existing row upserts it on the inventory natural key rather than duplicating.

## Matching, not blind upsert

The interesting part of reconciliation is resolving raw records to the right Postgres entity. Two kinds of matching drive it.

**Person and employment matching** (the `employee` action). The action loads the active `employee_provider_mappings` for the source provider and uses them to resolve a `Person`:

- A *determinator* mapping locates a Person by a known attribute. On a miss against a primary provider, a new Person is created.
- An *upstream* mapping locates a Person by an already-recorded key/value.
- If neither lands a Person, the record is left unresolved and counted.

Once the Person is resolved, mapped attributes are upserted, an `Employment` is selected or created, and one `employment_record_matches` row records that this source record has been processed — the per-record idempotency key.

**Capability projection** (the `access_grant_record` action). The action loads every active `CapabilityMapping` rule and, for each grant record, resolves the `Account` by `(application_id, username)` and runs the projector: an `application_id` filter, an `action_slug` filter, a resource match, and scope-value resolution. Matching rules produce `capability_grants` rows, upserted by their lineage key `(source_grant_external_id, source_capability_mapping_id)`. These rows are the projected effective access that policies and reports read.

## Why effective access is a projection

Raw grants are unfit for business reasoning. A grant says "this account holds role `AP_VENDOR_EDIT` in ERP" — useful for audit, useless for asking "can this person approve payments?". `CapabilityMapping` rules translate raw grants into stable, business-named capabilities; the `access_grant_record` action replays those rules every time grant data lands and writes the result. See [Access Analysis](access-analysis.md) for how capabilities are reasoned over.

## Idempotency

The whole chain can replay safely:

- `inventory_ingest` writes nothing when no record changed, so a re-pushed identical batch is a no-op.
- The `employee` action skips records already in `employment_record_matches`.
- The `account` action upserts by `(application_id, username)`.
- The `access_grant_record` action upserts by grant lineage key.

A normalize action runs inside the step's transaction, so a record either reconciles fully or not at all.

## Where it lives

The normalize actions live under `inventory_normalize` in the Engines layer; they read the lake through `platform/storage` and write to the Inventory slices. They emit per-entity events (`inventory.person.created`, `inventory.employment.created`, `inventory.employee_record.matched`, …) through their service layer. To set reconciliation in motion, push data: `POST /api/v0/ingest`, or have a connector publish records onto the ingest exchange.

## See also

- [Normalization](normalization.md) — translating a single raw payload into the canonical action vocabulary.
- [Capability Grant](../reference/capability-grants.md) — the projected effective-access record.
- [Event Flow](event-flow.md) — how the `inventory.ingest.batch_received` event starts a workflow.
