# External Evidence Projection

External compliance languages — SOC 2, ISO 27001, NIST 800-53, and their
kin — are **projections over identity truth**, not the foundation the
platform is built on. The truth is the inventory, the findings, and the
explicit blind spots. Each external language is one projection those same
facts are mapped into. They are not the same kind of artifact — an
attestation (SOC 2) is an auditor's report over a period, a control
catalog (NIST 800-53) / certifiable standard (ISO 27001) / prescriptive
baseline (CIS) is a control set findings map onto — so the platform keeps
the distinction (each projection declares its `type`) rather than
flattening them into one word.

> A projection is a **view** over a single assessment run. It is never a
> source of truth, and it carries no policies of its own.

## Why a projection, not a checklist

A control-first product hangs "met / not met" under each control of each
framework — the structure *is* the checklist, and every new framework is
effectively a new product. The platform inverts this. One finding —
"privileged account without MFA" — projects onto SOC 2 logical access,
NIST 800-53 AC, and DORA simultaneously. Adding a projection is writing a
mapping, never re-evaluating anything.

This is why the projection engine evaluates nothing. The policies already
ran during the assessment; the projection only maps their output into a
control language. A compliance cartridge is mapping plus templates over
the *single* source of a finding — duplicating the policy would break the
inversion.

## Coverage is honest about what cannot be proven

A control is `covered` only on **positive evidence**: its population was
evaluated, and produced neither a violation nor a gap. Absence of a
violation over a population nothing reached is not coverage — it is a
blind spot.

```text
                          violation?
                       no            yes
            gap?  +-------------+-------------+
             no   |  covered    |  failed     |
            yes   | not_evaluable|  partial   |
                  +-------------+-------------+

   population never reached  →  not_evaluable
```

- **violation** — a finding present in the run whose kind the control
  flags as violating.
- **evaluated** — at least one rule emitting one of the control's
  violating kinds produced any outcome in the run (the population was
  reached).
- **gap** — a rule the control depends on returned `not_evaluable`
  (reached, but blind). Blind spots are attributed precisely by mapping
  each outcome's rule to the finding kind it emits, read from the
  cartridge manifests — never guessed from a target type.

The `not_evaluable` state is the point, not an edge case. "Here is what
you cannot prove about your own access" is the honest answer a green-tick
wall hides.

## A projection is a cartridge

A projection definition lives in a cartridge as a single `projection.json`
at its root, carrying control definitions and the finding kinds that
violate each. The cartridge holds **no** policies. The engine discovers
definitions through the platform's cartridge provider — it never decides
how a cartridge is fetched. Enabling another external language is adding
another projection cartridge; the engine is untouched.

The bundled projections cover SOC 2 logical access (Trust Services
Criteria CC6.1–CC6.8), NIST SP 800-53 (AC/IA), ISO/IEC 27001 Annex A, and
CIS Controls v8 — each mapping onto the existing account, credential,
consent, and workload posture finding kinds.

## What it does not claim

The projection provides evidence usable in an examination. It does not
issue a report, render an auditor opinion, or certify compliance — every
projection carries that disclaimer alongside its coverage.

For the API and the projection cartridge shape, see
[External Evidence Projection reference](../reference/evidence-projection.md).
