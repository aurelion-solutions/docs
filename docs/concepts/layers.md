# Platform Layers

Aurelion is built as a three-layer pyramid. Layers define what each part owns and who can call whom. Dependencies flow downward only — upper layers know about lower ones, never the reverse.

```
┌─────────────────────────────────────────────────────┐
│  Engines (Layer 2)                                  │  capabilities
│  inventory_ingest · inventory_discover              │
│  inventory_import · inventory_normalize             │
│  access_generate · access_plan · access_apply       │
│  policy_assessment                                  │
├─────────────────────────────────────────────────────┤
│  Inventory (Layer 1)                                │  domain data and its API
│  persons · accounts · capability_grants ...         │
│  capabilities · policies · findings                 │
├─────────────────────────────────────────────────────┤
│  Platform (Layer 0)                                 │  infrastructure
│  connectors · logs · secrets · DB · storage · llm   │
└─────────────────────────────────────────────────────┘
```

## Platform

The infrastructure layer. It knows nothing about your employees or access rights — it knows about connections, logs, and the database.

This is where the connector instance registry, RabbitMQ clients, secret provider, data lake storage factory, the LLM platform (`platform/llm` — providers, clients, embeddings, RAG infrastructure), and logging live. If a component is needed by all other layers and has no domain meaning, it belongs in Platform.

## Inventory

The primary source of truth for domain data. Everything Aurelion stores long-term lives here: people, principals, accounts, employments, org units, capabilities, grants, initiatives, policies, findings.

Inventory groups several concerns:

- **Identity** — persons, principals, employments, employee records, org units, customers, workloads.
- **Access** — accounts, capabilities, capability mappings, capability grants, initiatives.
- **Governance** — policies, policy assessment runs, findings.

Inventory is not just CRUD. It accepts changes, emits domain events, and upholds invariants through its service layer. But it does not orchestrate multi-step processes — that is the job of [workflows](workflow-engine.md), which call the engines.

## Engines

Engines actively *do* something with data: ingest, reconcile, project, assess. Engines own no ORM models and add no migrations — they use Inventory and Platform services.

Current engines:

- **`inventory_ingest`** — the single lake writer: hashes raw records, anti-joins against the lake, writes only changed revisions, emits `inventory.ingest.batch_received`.
- **`inventory_discover`** — orchestrates a connector pull and tracks the run until it completes.
- **`inventory_import`** — bulk import of records that bypass a live connector.
- **`inventory_normalize`** — projects raw lake records into the canonical business vocabulary: persons and employments, accounts, capability grants, org units.
- **`access_generate`** — works out by the cartridges' rules the initiatives a principal *should* hold.
- **`access_plan`** — compares them with the accounts there are and writes the difference down as a plan.
- **`access_apply`** — carries a plan out through the connectors; one that takes access away only once a person approved it.
- **`policy_assessment`** — evaluates policy against facts and context, returning a `Decision` or generative `ProjectedFacts`. Mechanisms include `generic` (Rego), `sod`, `risk_scoring`, and `llm_classification` (semantic evidence over `platform/llm`).

## Where to put new code

| What you are adding | Where |
|---|---|
| New persistent entity with a CRUD API | Inventory |
| Infrastructure service (connector, logs, LLM provider) | Platform |
| New capability over the data | Engines |
| Multi-step process | A [workflow](workflow-engine.md) in a cartridge |
| Shared mechanics with no domain meaning (sessions, queues) | `core/` |

## Multi-transport action pattern

Engine actions that can be triggered from more than one place follow this invariant: **business logic lives in `service.go`, and thin transports invoke the same service method.**

```
              ┌─────────────────────────────┐
              │   service.go — one impl     │
              └──────────────┬──────────────┘
                             │
        ┌────────────────────┼────────────────────┐
        ▼                    ▼                    ▼
   REST handler        Workflow action       MQ consumer
   (routes.go)         (actions/<name>)      (transports/)
```

Each transport is responsible only for parsing its input (HTTP body / step args / event payload) and shaping its response. None of them owns business behaviour. Adding another transport (CLI, scheduled task) must not require a parallel reimplementation of the logic.

The ingest-to-normalize path is the canonical example. `inventory_ingest` accepts records over `POST /api/v0/ingest` and over the AMQP ingest exchange — two transports onto one service. The resulting `inventory.ingest.batch_received` event then starts a workflow that calls the matching `inventory_normalize` action.
