# Capability Grant

Persisted projection rows produced by the access projector: "this account holds capability C, in scope (key, value), derived from grant record G via mapping rule M." Capability grants are the queryable "who has what" form that powers reports, dashboards, and the SoD evaluator.

Read-only. The `inventory_normalize.access_grant_record` action is the only writer; there is no public write surface.

See [Access Analysis](../concepts/access-analysis.md) for how mappings produce these rows, and [Reconciliation](../concepts/reconciliation.md) for the projection flow.

## Key fields

| Field | Type | Notes |
|---|---|---|
| `id` | UUID | Primary key |
| `account_id` | UUID | The account that holds the capability. Principals are matched to accounts separately. |
| `capability_id` | UUID | The granted capability |
| `application_id` | UUID | Application the underlying grant lives in |
| `scope_key_id` | UUID | The capability's scope key |
| `scope_value` | string \| null | Resolved scope value (e.g. cost centre, amount limit). `null` means GLOBAL in that scope-key dimension. |
| `source_grant_external_id` | string | The source grant record this projection derives from |
| `source_capability_mapping_id` | UUID | The mapping rule that fired |
| `observed_at` | datetime | When the projection last observed this grant |
| `tombstoned_at` | datetime \| null | Non-null once the source grant is no longer observed; the row is kept for audit |

Two keys govern the row:

- **Natural key** — `(account_id, capability_id, scope_key_id, scope_value)`, for "who has what" queries.
- **Lineage key** — `(source_grant_external_id, source_capability_mapping_id)`, for projection idempotency: re-running the projector upserts on this key rather than duplicating.
