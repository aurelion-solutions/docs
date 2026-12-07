# Policy Decision Point

The PDP answers one question: *is this access permitted?*

It is stateless: it receives context as input, applies rules, and returns a decision. No state between requests, no database calls during evaluation.

## What goes in

A request to the PDP is built into one canonical `Facts` envelope. A handler reads only the sections it cares about:

**Principal** — who is requesting access: kind (employee, workload, customer), status, capability slugs, and attributes (department, MFA, tenant, …).

**Target** — what is being accessed: application, resource type and id, account status, sensitivity.

**Action / Context / Threat** — the requested action, transport context (country, IP, transport), and optional threat signals (risk score, indicators, behavioural anomaly).

## How the decision is made

**Step 1: Applicability filter.** The store derives a set of facets from the request envelope and selects the policies whose `tags` are a subset of those facets. A policy with no tags is applicable everywhere. This narrows the catalogue to the rules that could apply before any handler runs.

**Step 2: Mechanism evaluation.** Each applicable policy is dispatched to its mechanism handler (`cedar`, `generic`/`opa`, `sod`, `risk_scoring`, …). The handler evaluates its prepared rule against `Facts` and returns a `RuleResult` — either a reactive `Decision` (allow/deny or anomaly) or generative `ProjectedFacts`.

**Step 3: Aggregation.** The caller — not the engine — aggregates the per-policy results. The AuthZ PDP applies deny-wins over `Decision.Effect`; the assess action appends each matched output as a finding; risk scoring takes the maximum score.

## What comes out

```
decision:
  effect:      allow | deny | ""          # gates only
  risk_level:  low | medium | high | critical | ""
  signals:     [polymorphic markers — string codes or {"kind": ...} dicts]
  reasons:     [audit trail — which rule and conditions fired]
projected_facts: [desired access for generative rules]
```

`Effect` and `RiskLevel` are orthogonal: an authorisation gate populates `Effect`; an anomaly finding populates `RiskLevel` + `Signals` and leaves `Effect` empty.

## Where rules live

Rules are cartridge policies. Each is a `.meta.json` manifest plus a mechanism-specific sibling (a `.cedar` policy, a `.rego` predicate, an SoD `body`, …) under `cartridges/<bundle>/policies/`. A cartridge edit is picked up by the store watcher and re-prepared — no process restart. See [Policy Cartridges](policy-cartridges.md) for the manifest schema.

## Generative method

Alongside the per-request evaluator there is a second top-level entry point: `policy_assessment.generative`. It is stateless and answers a different question — not "is this single access decision allow or deny", but "given this subject's context, what facts should they hold right now?".

```
(subject_ref, subject_type, subject_context,
 current_facts, current_initiatives) -> list[ProjectedFact]
```

Each `ProjectedFact` carries a `Decision` with `actions`, `signals`, and `reasons` — same shape as the per-request evaluator output. Generative rules (birthright, leaver, grace) produce `ProjectedFacts` instead of an allow/deny `Decision`. The method is pure: no DB writes, no events, no logging side effects.

## Dispatch

The PDP is a single dispatcher in front of N mechanism handlers. There is no separate "strategy" axis: the policy's `mechanism` field names the handler.

The dispatcher in `internal/engines/policy_assessment` routes a request to the handler under `mechanisms/` named by the policy's `mechanism`. Each handler prepares its policy once (`Prepare`) and evaluates it many times (`Evaluate`) against the canonical `Facts` envelope. The output is a `Decision` (reactive verdict) or generative `ProjectedFacts`, defined in the engine's `schemas.go`.

Before any handler runs, the store applies a tag-based pre-filter: a policy is applicable only when its `tags` are a subset of the request's derived facets. A policy with no tags is applicable everywhere.

## Policy types

A **policy type** is the *evaluation mechanism* — the domain family of checks that share a contract, a shape of input, and a shape of output. It is not a single rule. Inside a policy type live one or more **policy cartridges** — the concrete pure evaluators that answer a yes/no question about a specific access condition.

A policy type owns no orchestration, no batching, no persistence — those concerns belong to whoever calls it (the PDP for on-demand checks, Access Analysis for batch scans).

Every mechanism is selected by the `mechanism` field on a cartridge policy. The mechanisms in `policy_assessment` today:

| Mechanism | Domain family | What it evaluates |
|---|---|---|
| `generic` | Plain Rego predicates | A single allow/deny or anomaly decision from a Rego policy. |
| `cedar` | Authorisation | One access decision per request via a Cedar policy. |
| `sod` | Segregation of Duties | Toxic combinations of capabilities held by one principal. |
| `risk_scoring` | Risk | A risk level for a principal from weighted signals. |
| `llm_classification` | Semantic | Evidence extraction layered on the deterministic path, using `platform/llm`. |
| `graph_analysis` | Relationship | Findings derived from the access graph. |

Each mechanism has a handler under `engines/policy_assessment/mechanisms/` and exposes a uniform `Prepare` / evaluate contract. The cartridge manifest's `mechanism` field picks the handler; the manifest `body` carries the mechanism-specific rule.

### SoD is a mechanism, not a separate store

Segregation of Duties is the `sod` mechanism. Its rule is a cartridge manifest whose `body.conditions` lists capability-slug groups with a `min_count` threshold:

```yaml
rule_id:   sod/no_self_approval
mechanism: sod
severity:  high
body:
  conditions:
    - capability_slugs: [payments.approver, payments.creator]
      min_count: 2
```

The handler intersects the condition's slug set with the principal's currently-held `CapabilitySlugs`; a condition fires when the intersection size reaches `min_count`, and a rule fires when every condition fires. A fired rule emits a single `Decision` with a `sod_conflict` signal, which the assess action persists as a `findings` row. The combinatorial enumeration over a principal's full capability set is why SoD is its own mechanism rather than a per-request Cedar policy.

## Severity for policy-cartridge-backed findings

Findings produced through the policy-cartridge path (orphan, terminated,
unused) take their severity from the cartridge YAML, not from the engine
code. `ScanEngine` resolves severity from `output.decision.risk_level →
SodSeverity`; the per-policy `DEFAULT_*_SEVERITY` Python constants are a
fallback only, used when the cartridge response carries no `Decision`.

A consequence of this design: a YAML edit changes severity for new
findings on the next scan, with no kernel code change involved.

For the procedure, see the [Policy Cartridge Operations](../operations/policy-cartridge-operations.md) runbook.

## Where it lives

`internal/engines/policy_assessment/` — the Engines layer: the dispatcher and the mechanism handlers under `mechanisms/`.

`internal/core/cartridges/` — the cartridge provider that loads policy manifests and serves them to the engine. No engine import allowed in the other direction.

`cartridges/<bundle>/policies/<bucket>/*.meta.json` — the runnable file-based policies (at the root of the monorepo).

`cartridges/templates/` — documentation-only manifests; never loaded.

To call: `POST /api/v0/policy/evaluate` or `al policy evaluate`; cartridge-backed mechanisms are invoked by the assess action on every scan run.
