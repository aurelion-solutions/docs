# Access Model

Aurelion represents access in three layers, each with one responsibility. Raw connector data flows in, gets reconciled into accounts, projected into capabilities, and compared against the access a principal *should* hold.

## The three layers

```
Connector data (lake)
    │
    ▼  inventory_normalize
Account            ← the identity in a remote system
    │
    ▼  CapabilityMapping projection
Capability Grant   ← effective access: who can do what right now
    ▲
    │  diff
Initiative         ← desired access: what a principal should hold
```

- **Effective access** is what exists right now — the `capability_grants` rows.
- **Desired access** is what should exist — the `initiatives` rows computed by `access_generate`.
- Governance is the gap between the two.

## Account — the identity in the remote system

An **Account** is a user account in a specific Application: username, email, status. Accounts are reconciled from connector data by the `inventory_normalize.account` action, keyed on `(application_id, username)`. An account is the anchor that grants attach to; principals (employee / workload / customer) are matched to accounts by a separate step.

## Capability — the controlled vocabulary

Raw grants are organisation- and connector-specific. A **Capability** is a stable, business-named slug (`create_vendor`, `approve_payment`) that abstracts the underlying role or privilege away. Capabilities are the vocabulary policies and SoD rules speak. A capability can be narrowed by a **scope** (`approve_payment` up to a limit, `edit_vendor` in a cost center), typed by a scope key.

## Capability Grant — effective access

A **Capability Grant** is the projected statement "this account holds capability C, in scope (key, value)". It is produced by the `inventory_normalize.access_grant_record` action, which replays the active `CapabilityMapping` rules against incoming grant records. Each grant is keyed for queries on `(account_id, capability_id, scope_key_id, scope_value)` and for projection idempotency on its lineage key `(source_grant_external_id, source_capability_mapping_id)`.

Capability grants are the queryable "who has what" form that reports, dashboards, and the SoD evaluator read.

## Initiative — desired access

An **Initiative** is a statement that a principal *should* hold an account or a capability, with a justification and a validity window. `access_generate` computes the set of initiatives a principal should have by projecting structural state (employment, org unit), requests, and delegations through cartridge inheritance rules, then diffs against the principal's currently-active initiatives and writes the smallest change set. Initiatives carry the rule that produced them, so the audit trail always answers "why does this access exist?".

## Where to read more

For per-entity field schemas and endpoints, see the reference pages:
[Account](../reference/accounts.md), [Capability Grant](../reference/capability-grants.md), [Initiative](../reference/initiatives.md).

For how capabilities are reasoned over, see [Access Analysis](access-analysis.md). For how raw data becomes accounts and grants, see [Reconciliation](reconciliation.md).
