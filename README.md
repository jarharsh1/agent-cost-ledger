# Agent Cost Ledger

FinOps for agentic systems. It answers the question no dashboard answers: what did that agent run actually cost, and why?

## The problem

Every observability tool shows traces. Almost none enforces a budget or attributes cost to a business unit — and cost governance is the first thing production teams get asked about by finance. Agent spend grows quietly: one prompt change, one runaway loop, and the bill triples before anyone notices.

### Diagram 1 — The problem today

```mermaid
flowchart TD
    classDef problem fill:#fdecea,stroke:#c62828,stroke-width:2px,color:#7f0000
    classDef pain fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#4e342e
    P1["Agents run all day<br/>Many models, many tools"]:::problem
    P2["No cost attribution<br/>Traces show steps,<br/>not spend"]:::pain
    P3["Bill arrives at month end<br/>One big total,<br/>no breakdown"]:::pain
    P4["Finance asks who spent what<br/>Nobody knows"]:::pain
    P5["One runaway loop<br/>One prompt change<br/>Bill triples"]:::pain
    P6["Spend uncontrolled<br/>No budget, no stop,<br/>no answers"]:::problem
    P1 --> P2 --> P3 --> P4 --> P5 --> P6
```

## What it solves

- **"What did that run cost, and why?"** — tokens and cost per step, per tool, per model, per user.
- **"Who is spending it?"** — attribution by team, user and task, so finance gets answers instead of a single total.
- **"Can a runaway agent bankrupt us?"** — budgets with a hard stop: warn first, then kill the run.
- **"Did that model change make things pricier?"** — cost-regression detection across deploys.

## How it is solved

### Diagram 2 — How the cost ledger works

```mermaid
flowchart TD
    classDef problem fill:#fdecea,stroke:#c62828,stroke-width:2px,color:#7f0000
    classDef stage fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    classDef decide fill:#f3e5f5,stroke:#6a1b9a,stroke-width:2px,color:#4a148c
    classDef outcome fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    A["THE PROBLEM<br/>Agent spend nobody can<br/>attribute or stop.<br/>One bad loop triples<br/>the bill."]:::problem
    B["Agent traces in<br/>OpenTelemetry +<br/>SDK shim"]:::stage
    C["Attribute cost<br/>Per step, per tool,<br/>per model, per user"]:::stage
    D{"Budget check<br/>Run within its<br/>budget?"}:::decide
    E["Log + continue"]:::stage
    F["Warn, then<br/>hard-stop the run<br/>Kill-switch"]:::problem
    G["Regression detection<br/>Cost per task across<br/>deploys"]:::stage
    H["Cost breakdown dashboard<br/>Per run, per team,<br/>per task"]:::stage
    I["BUSINESS OUTCOME<br/>Agent spend that is<br/>visible, attributed<br/>and controlled."]:::outcome
    A --> B --> C --> D
    D -->|"Yes"| E
    D -->|"No"| F
    E --> G
    F --> G
    G --> H --> I
```

### Diagram 3 — Solution architecture

```mermaid
flowchart TD
    classDef stage fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    classDef obs fill:#fff8e1,stroke:#f9a825,stroke-width:2px,color:#4e342e
    classDef grd fill:#fce4ec,stroke:#c62828,stroke-width:2px,color:#880e4f
    classDef orc fill:#e0f2f1,stroke:#00695c,stroke-width:2px,color:#004d40
    C1["Trace ingestion"]:::stage --> C2["Attribute cost"]:::stage --> C3["Budget check"]:::stage --> C4["Regression detection"]:::stage --> C5["Dashboard"]:::stage
    O1["Observability<br/>OTel-compatible ingestion, cost store,<br/>regression alerts"]:::obs
    G1["Guardrails<br/>Warn-then-stop budgets, per-team<br/>spend caps, prompts never stored raw"]:::grd
    R1["Orchestration<br/>Kill-switch semantics, late-trace<br/>reconciliation, versioned prices"]:::orc
    C2 -.-> O1
    C3 -.-> G1
    C3 -.-> R1
```

## Challenges and how we fix them

| Challenge | Fix — using what |
|---|---|
| One run fans out across many models and tools | Attribution at the span level in the trace, rolled up per step, tool, model and user |
| A runaway loop burns budget before anyone notices | Budget rules with a warn threshold and a hard-stop kill-switch enforced at the gateway |
| A prompt change quietly makes everything pricier | Cost-per-task regression detection across deploys, with alerts on significant jumps |
| Provider prices change and history becomes wrong | Versioned price tables; every cost record names the price-table version used |
| Prompt content in traces leaks sensitive data | Prompt text is hashed or dropped before storage; only token counts and metadata are kept |
| Traces arrive late and totals change after the fact | Late-trace reconciliation: totals are marked provisional until the run closes, then finalised |
| Budgets set too tight kill legitimate work | Budgets start in warn-only mode per team, with a review period before hard stops are enabled |

## Tech stack

- **Python** — ingestion + rules engine + API
- **OpenTelemetry** — trace ingestion (plus SDK shim)
- **Postgres** — cost store
- **Budget rules engine** — warn/hard-stop semantics
- **Dashboard** — per-run and per-team cost views
- **Docker Compose**

## Features

- **Core:** trace ingestion, cost attribution per step/tool/model/user, budget enforcement, regression detection, cost breakdown dashboard.
- **Observability:** OTel-compatible ingestion, cost store, regression alerts, a real cost case study in the README (e.g. "this prompt change cost 3.2x more per resolved task").
- **Guardrails:** warn-then-stop budgets, per-team spend caps, prompt content never stored raw.
- **Orchestration:** kill-switch semantics, late-trace reconciliation, versioned price tables.
- **Developer experience:** Docker Compose one-command run, replay of recorded agent runs to verify attribution accuracy.

## What next

1. **Trace ingestion + cost attribution.**
2. **Budget rules engine with kill-switch.**
3. **Regression detection on cost-per-task.**
4. **Dashboard + case study.**
5. **Docker Compose one-command run.**

### Diagram 4 — Roadmap: what we will do next

```mermaid
flowchart LR
    classDef stage fill:#e3f2fd,stroke:#1565c0,stroke-width:2px,color:#0d47a1
    classDef next fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20
    M1["1. Ingestion<br/>+ attribution"]:::stage --> M2["2. Budget engine<br/>+ kill-switch"]:::next --> M3["3. Regression<br/>detection"]:::stage --> M4["4. Dashboard<br/>+ case study"]:::stage --> M5["5. Docker Compose<br/>one-command run"]:::stage
```

## Status

Scaffold — README only. Build starts from milestone 1.
