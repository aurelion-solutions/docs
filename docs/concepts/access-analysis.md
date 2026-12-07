# Access Analysis

Access Analysis is the retrospective side of governance: it answers "what is wrong across the population right now?" It turns the raw "who has what" graph into a business vocabulary — **capabilities** — and runs policies over that graph to produce **findings**.

It interprets access; it does not own the raw grants. The effective-access record lives in `capability_grants`; the policies live in cartridges; the findings live in `inventory/findings`.

## Why capabilities exist

Raw access is unfit for business reasoning. A grant says "this account holds role `AP_VENDOR_EDIT` in ERP" — useful for audit, useless for asking "can this person create vendors?" Native roles are organisation- and connector-specific; the same business meaning hides behind dozens of differently named roles.

A **Capability** is a stable, business-named slug (`create_vendor`, `approve_payment`, `release_invoice`) that abstracts both away. It is the vocabulary policies and SoD rules speak.

```
    Raw grants                    Business reasoning
    ───────────                   ───────────────────
    role AP_VENDOR_EDIT  ─┐
    write on vendor_master ┼──→  capability: create_vendor
    admin on vendors_role ─┘
```

One capability, many possible underlying grants. The mapping is explicit and configurable.

## Capability projection

A **CapabilityMapping** is a rule: "when an effective grant looks like X, it implies capability Y." The `access_grant_record` normalize action replays the active mappings against incoming grant records and writes the resulting `capability_grants` rows. Those rows are the persisted projection that policies and reports read.

Projection is part of normalization, not a separate runtime — see [Normalization](normalization.md). The `Capability`, `CapabilityMapping`, and `CapabilityScopeKey` tables are owned by Inventory; Access Analysis operates on top of them.

### Scopes

A capability often makes sense only in a **scope**: "approve_payment up to $50,000", "edit_vendor in cost center EU-NORTH". Scopes are typed by a `CapabilityScopeKey` declared per capability, resolved from the underlying resource and subject attributes at projection time. Scope-aware consumers (notably the SoD mechanism) read both the slug and the scope key/value.

## Policies produce findings

The atomic question — "does this single subject / account / grant trip a rule?" — belongs to the [policy assessment engine](policy-engine.md). Access Analysis owns the *batch* question: scanning the population and persisting what fires.

```
  assess action (worker)
        │  builds Facts per candidate
        ▼
  policy_assessment.Evaluate   ──→  RuleResult per matched policy
        │
        ▼
  inventory/findings   (one row per matched output)
```

The `assess` action runs in the worker, fans out over the candidate population, dispatches each candidate's `Facts` through the policy engine, and persists every matched output as a `findings` row under a `policy_assessment_run`. Findings are idempotent on `evidence_hash` — re-running a scan reuses existing rows rather than duplicating them, and a matched rule's severity comes from its result, not from engine code.

Segregation of Duties is one mechanism among many in that engine: certain capability combinations held by the same subject are forbidden (`create_vendor` + `approve_payment` is the canonical example). It is evaluated by the `sod` mechanism handler over the subject's projected `capability_grants`. See [Policy Cartridges](policy-cartridges.md) for how each mechanism declares its rule body.

## Where it sits

Access Analysis is a Layer 2 (Engines) concern. It depends on Inventory and the policy engine only; products consume it, not the other way around. It does not own the capability tables (Inventory does), the policy format (cartridges do), or the findings table (Inventory does) — it is the reasoning that ties them together.

## See also

- [Policy Decision Point](policy-engine.md) — the dispatcher and mechanisms that evaluate a single policy.
- [Policy Cartridges](policy-cartridges.md) — where SoD and access-risk rules are authored.
- [Capability Grant](../reference/capability-grants.md) — the projected effective-access record.
