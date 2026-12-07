# Finding Explanation

A finding explanation is a plain-language narrative of an
already-proven finding. The engine that produces it **explains
findings; it never creates them**. The finding, its severity, its
evidence chain and the policy that raised it are decided upstream by
the assessment engines. The explanation only packages those facts into
prose a human can read.

> AI explains the finding from its evidence; it does not decide it.

## The deterministic boundary

The value — and the risk — of a generated narrative is the same thing:
it reads as authoritative. So the engine fixes a hard boundary around
what the model is allowed to say.

Before generation, the finding and everything that anchors it are
collected into a set of **labelled references**:

```
[F]  the finding        (kind, severity, status, target)
[P1] the policy         (the rule that raised it)
[S]  the source         (the system the data came from)
[E1] evidence chain     (one per chain anchored to the finding)
[E2] …
```

The prompt requires the model to cite a label in square brackets for
every claim it makes. After generation, the narrative is scanned and
**every citation whose label was not in the input is dropped**. The
model cannot anchor a claim to something it was never given, and it
cannot mint a finding, a score, a severity, or a remediation — those
are not labels it can cite into existence.

```
finding + evidence + policy ─▶ labelled refs ─▶ prompt (cite every claim)
                                                   │
                                            inference gateway
                                                   │
                                  narrative with [labels]
                                                   │
                              validate: keep cited ∈ input refs,
                                        drop the rest
                                                   │
                                 persisted, cited explanation
```

## A projection over truth, persisted

Like an [external evidence projection](evidence-projection.md), an
explanation is a view over facts that already exist — not a new source
of truth. The difference is cost. A projection is recomputed at read
time because it is cheap arithmetic over a run. An explanation is
expensive to generate (model inference), so it is **persisted and
cached** rather than recomputed.

The cache key is an `input_hash`: a digest over the prompt inputs — the
finding, its evidence references, its policy, the prompt template
version, and the chosen backend. Asking again for the same finding
returns the stored explanation instantly. A change in any input — new
evidence, a different policy version, a new template, another backend —
changes the hash and a fresh explanation is generated.

## A failed explanation is not a failed finding

Generation can fail: the model backend is down, a request times out.
That is a **generation failure**, recorded on the explanation as a
`failed` status with the error. It says nothing about the finding,
which remains exactly as the assessment engines decided it. The
deterministic record and the generated narrative are kept strictly
apart — the narrative can be absent, stale, or failed without ever
weakening the finding.

Statuses: `pending`, `running`, `completed`, `failed`.

## What it does not do

The explanation does not evaluate, score, or remediate. It runs no
policy. It reaches a model only through the
[inference gateway](llm-platform.md), holding no provider of its own.
It is the last, narrowest step: turn proven facts into readable prose,
and prove — by citation — that it stayed within them.

For the API and the explanation artifact, see
[Finding Explanation reference](../reference/finding-explanation.md).
