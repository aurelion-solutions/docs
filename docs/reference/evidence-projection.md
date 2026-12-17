# External Evidence Projection

A read-only surface that projects one assessment run's findings onto an
external compliance control language and reports per-control coverage.
Computed read-time from the run's findings and policy-evaluation
outcomes — nothing is stored. (For why projections are views over
identity truth rather than the foundation, see
[External Evidence Projection](../concepts/evidence-projection.md).)

## Coverage states

| State | Meaning |
|---|---|
| `covered` | The control's population was evaluated and produced no violation and no gap |
| `failed` | At least one violating finding, no gaps |
| `partial` | At least one violating finding **and** at least one gap |
| `not_evaluable` | No violation but a gap, or a population no rule reached |

A control's `violations` count is the findings the run saw, new and known
alike, whose `kind` the control flags as violating. A control's `gaps` count is the rules it
depends on that returned `not_evaluable` in the run. `evaluated` is true
when at least one rule emitting one of the control's violating kinds
produced any outcome in the run.

## API

All endpoints are read-only and sit under the assessment run. Every call
recomputes from the run.

| Method | Path | Description |
|---|---|---|
| GET | `/api/v0/policy-assessment-runs/{id}/projections` | Projections available for the run, each with a coverage roll-up |
| GET | `/api/v0/policy-assessment-runs/{id}/projections/{projection}` | Per-control coverage table |
| GET | `/api/v0/policy-assessment-runs/{id}/projections/{projection}/controls/{control_id}` | One control: state, supporting findings, blind spots |
| GET | `/api/v0/policy-assessment-runs/{id}/projections/{projection}/packet` | Evidence packet (JSON; `?format=csv` for working papers) |

### Coverage table fields

| Field | Type | Notes |
|---|---|---|
| `projection` | string | Projection id (e.g. `soc2-logical-access`) |
| `assessment_run_id` | UUID | The run the coverage is computed over |
| `period` | object | `as_of` / `start` / `end` — the run's time window, when set |
| `summary` | object | Count of controls in each state |
| `controls[]` | array | Per-control `control_id`, `title`, `state`, `violations`, `gaps`, `evaluated` |
| `disclaimer` | string | The projection asserts no audit opinion |

### Control detail fields

| Field | Type | Notes |
|---|---|---|
| `control` | object | `control_id`, `title`, `criteria`, `violating_kinds`, `population` |
| `state` | string | One of the coverage states |
| `violations[]` | array | Supporting findings — `id`, `kind`, `severity`, `status`, target |
| `gaps[]` | array | Blind spots — `rule_id`, `kind`, `target_type`, `missing_evidence` |

## Projection cartridge

A projection cartridge supplies the control definitions and the mapping.
It places a single `projection.json` at its root and carries **no**
`policies/` directory — it evaluates nothing, it only maps the output of
policies that already ran.

```jsonc
{
  "projection": "soc2-logical-access",
  "name": "SOC 2 — Logical Access (CC6)",
  "type": "attestation",
  "criteria_source": "AICPA Trust Services Criteria …",
  "disclaimer": "Provides evidence usable in a SOC 2 examination; does not certify compliance.",
  "controls": [
    {
      "control_id": "CC6.1",
      "title": "Logical access security …",
      "criteria": "…",
      "category": "logical-access",
      "violating_kinds": ["mfa_less_privileged_access", "privileged_access", "…"],
      "population": ["account", "secret_plain", "secret_certificate"]
    }
  ]
}
```

| Field | Notes |
|---|---|
| `projection` | Stable id used in the API path |
| `type` | The external-language shelf this projection belongs to — `attestation` (an auditor's report over a period, e.g. SOC 2), `control_catalog` (e.g. NIST 800-53), `certifiable_standard` (e.g. ISO 27001), or `prescriptive_baseline` (e.g. CIS Controls). These are not interchangeable; consumers keep the shelves distinct |
| `controls[].violating_kinds` | Finding kinds whose presence violates the control |
| `controls[].population` | Descriptive scope — the finding target types the control concerns. Returned in the control detail; not used in the coverage computation |

Enabling another projection is dropping another projection cartridge; the
engine reads every cartridge's `projection.json` through the platform
cartridge provider. The bundled projections map onto account, credential,
consent, and workload posture finding kinds:

| Projection | `type` | Scope |
|---|---|---|
| SOC 2 — Logical Access | `attestation` | Trust Services Criteria CC6.1–CC6.8 |
| NIST SP 800-53 | `control_catalog` | Access Control (AC) and Identification & Authentication (IA) families |
| ISO/IEC 27001 Annex A | `certifiable_standard` | A.5 organizational and A.8 technological access controls (text per 27002) |
| CIS Controls v8 | `prescriptive_baseline` | Account, Access, and Service-Provider Management safeguards |

## Related

- [Policy Catalog](policy-catalog.md) — the policies whose findings a
  projection maps
- [Consent Inventory](consent-inventory.md) and
  [Secret Inventory](secret-inventory.md) — populations contributing
  finding kinds to the SOC 2 logical-access mapping
