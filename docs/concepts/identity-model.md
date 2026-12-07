# Identity Model

Aurelion separates *who an identity is* from *what it is allowed to do*. The first is a set of identity **bodies** — Person, Employment, Workload, Customer. The second is the **Principal**, the single row where access posture is decided. Every body that can hold access projects into exactly one Principal.

## Why Employment, not Person, is the principal

A human is a **Person** — a durable record carrying an external identifier, a name, and extensible attributes. A Person exists independently of whether the individual currently works for the organization.

Work happens through an **Employment**: one working period of one Person at one org unit. The split matters because one Person can hold several Employments at once — a full-time developer mask and a part-time QA mask on the same legal entity — each with its own org affiliation, job title, and access posture. Access decisions are made about the Employment, not the Person.

```
                    ┌── Employment (developer, active)   → Principal A
Person (Jane Doe) ──┤
                    └── Employment (QA, part-time)        → Principal B
```

A Person also accumulates Employments over time as a career history. Ending an Employment closes the period; the Person record stays.

## Where source records fit

HR systems, Active Directory, and other sources each describe people in their own terms. Each such row is an [Employee Record](../reference/employee-records.md), owned by the Application that ingested it. Employee Records resolve to Employments — multiple source records about the same working period converge on one Employment.

```
Employee Record (AD)  ──┐
Employee Record (HR)  ──┼──→ Employment ──→ Person
Employee Record (SAP) ──┘
```

## Non-human identities: Workload

A **Workload** is a non-human identity — a service account, machine identity, or similar. It is a first-class identity kind, not a sub-type of a generic table. A Workload carries owner and lifecycle facts only: its `owner_employment_id` ties it to the Employment accountable for it, so a terminated owner flags the workload for review. Like every other body, a Workload holds access through its Principal.

## External users: Customer

A **Customer** is an end-user of your product — a CIAM principal, independent of employees and workloads. Customers carry tenancy, plan tier, and verification state, and project into a Principal of `kind = customer`.

## Principal: the convergence point

The **Principal** is the one place the inventory layer makes access decisions. Each Principal carries a `kind` discriminator and exactly one foreign key to its body:

```
Employment ──┐
Workload   ──┼──→ Principal ──→ access grants, decisions, audit
Customer   ──┘
```

A Principal describes its state on two independent axes:

- **`status`** — lifecycle posture, *derived* from the body. The body never writes it directly. For an Employment it mirrors the Employment's `code`; for a Workload it is `active` / `expired`; for a Customer it is `active` / `registered` and the explicit suspension states.
- **`is_locked`** — an operational access lock, the same switch for every kind. The kind-agnostic point where access is revoked.

These axes are orthogonal. A Principal can be lifecycle-`active` and `is_locked: true` (admin-suspended), or lifecycle-`expired` and `is_locked: false` (naturally aged out). Access checks AND across both.

Access grants ([Accounts](../reference/accounts.md), [Capability Grants](../reference/capability-grants.md)) attach to the Principal, not to the body. A Workload's access stays attached when the Workload changes owner; a Customer never inherits an Employment's access because they are different Principals.

## Internal vs external org units

Org units carry a single platform-level flag, `is_internal`, that splits the org tree into "ours" (`true`, the managed identity space) and "not ours" (`false`, external parties such as partner companies the platform tracks but does not govern). Default is `true`.

The flag is deliberately thin. It answers exactly one question: does this node belong to the identity space we manage? HR-style concepts — contractor company metadata, engagement dates, contract owner — are **not** here. They live in the product layer, where the operational lifecycle of an external engagement actually plays out. Keeping the platform free of that vocabulary is what lets reconciliation, policy evaluation, and the data lake treat an org unit as a pure tree node.

A per-tree invariant holds: every node in a connected tree shares the same `is_internal` value. A `BEFORE INSERT OR UPDATE` trigger rejects any row whose value disagrees with its parent or any child. A consequence is that flipping `is_internal` on a multi-node subtree is not supported via plain UPDATE — admins drop and recreate. Single-node flips work normally.

External org units (`is_internal=false`) are operator-managed: the UI calls per-row CRUD endpoints (`POST/GET/PATCH/DELETE /api/v0/org-units[/{id}]`) and that is the only way they enter the system. Internal org units stay reconcile-managed via the bulk ingest path. External rows are never reconciled from connectors and never written to the data lake. This asymmetry is by design: the lake is for sources of truth that connectors maintain, and external parties are by definition not one of those.

An Employment binds to a partition via `employments.org_unit_id` → `org_units.id`. The platform does not constrain which side of the partition an Employment can bind to: it accepts any existing `org_unit_id`. The "contractor employments bind to contractor org-units only" rule is a product-layer policy enforced by the consuming UI.

See the [Org Unit reference](../reference/org-units.md) for fields, trigger semantics, and the paginated list contract.

## Summary

- *Who is this?* → Person / Employment / Workload / Customer.
- *What is this principal allowed to do?* → [Principal](../reference/principals.md).
- *Where did the data about a person come from?* → [Employee Record](../reference/employee-records.md).
- *Is this org unit part of the managed identity space?* → `org_units.is_internal`.
