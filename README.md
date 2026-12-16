# Snowflake Anomaly Intelligence

**An architecture for detecting unusual patterns in contact-center data, explaining why they happened, and routing them to someone who can act. It is designed to run entirely inside Snowflake.**

Most monitoring stops at "this number went up." This system is designed to answer four questions:

| Question | Answered by |
|---|---|
| **What happened?** | Snowflake ML anomaly detection across every monitored series |
| **Why did it happen?** | A drill-down agent that reads KPI shifts and interaction summaries |
| **Will it continue?** | Snowflake ML forecasting on the affected KPIs |
| **What should we do?** | A recommended action, turned into an assigned case |

> **This is a design repository.** It documents the architecture, the decisions behind it, and how it evolved from a proof of concept. The implementation belongs to my employer, so there is no source code, real schema, or data here. Object names are generic.

## Status

| Stage | State |
|---|---|
| Proof of concept: statistical detection with a Tableau dashboard | **Built**, on non-production data |
| Root cause analysis with two-gate verification | **Specified** during the POC, carried into the production design |
| Production architecture: Snowflake ML, Cortex, agents, React app | **Designed**, not yet deployed |

## Architecture at a glance

```mermaid
flowchart TB
    SRC[("Interaction data<br/>calls and chats")]

    subgraph SF["Snowflake"]
        BASE["Metrics and baselines"]
        ML["Snowflake ML<br/>anomaly detection, forecast, classification"]
        IMPACT["KPI impact, computed in SQL"]
        RCA["Root cause analysis<br/>Cortex LLM"]
        GATE{"Two-gate<br/>verification"}
        MEM[("RCA memory")]
        DRILL["Drill-down agent"]
        ASSIST["AI assistant"]
    end

    APP["React application<br/>overview, insights, reports, cases"]
    USER(["Business users"])

    SRC --> BASE --> ML --> IMPACT --> RCA --> GATE --> MEM
    MEM -. "prior findings" .-> RCA
    MEM --> APP
    MEM --> DRILL
    ASSIST <--> DRILL
    APP <--> ASSIST
    USER <--> APP
```

## Design principles

1. **The LLM is a constrained narrator, never a source of truth.** SQL computes every number before a model sees it. The model interprets and does no arithmetic.
2. **Nothing unverified is presented as fact.** An explanation must pass a deterministic citation check and an independent critic.
3. **Spend tokens only on signal.** A 99% prediction interval filters anomalies before any LLM call.
4. **Bring the models to the data.** Detection, reasoning, and storage stay inside Snowflake.
5. **End in an action.** Findings become reports and assigned cases.

## From proof of concept to production design

| | Starting point | Proof of concept | Production design |
|---|---|---|---|
| **Detection** | Inherited notebook model | Z-score plus volume-lift gate | Snowflake ML, one model across many series |
| **Explanation** | Manual | Draft and critic LLM pattern, specified | Verified RCA plus drill-down agent |
| **Execution** | Run by hand | External scheduler | Snowflake Streams, Tasks, and Alerts |
| **Delivery** | Emailed Excel reports, Tableau | Tableau dashboard | React app with an AI assistant |
| **Memory** | None | RCA results table, specified | Persistent memory reused by later analyses |

## Documentation

Short on time? Read the [production architecture](docs/03-production-architecture.md), then [trust and evaluation](docs/06-trust-and-evaluation.md).

| Document | What it covers |
|---|---|
| [1. Problem and context](docs/01-problem-and-context.md) | Why the original process wasn't enough, goals, and non-goals |
| [2. Proof of concept](docs/02-proof-of-concept.md) | What the POC does and what it taught me |
| [3. Production architecture](docs/03-production-architecture.md) | Layer-by-layer walkthrough of the daily pipeline |
| [4. Data model](docs/04-data-model.md) | Logical entities, grain, and relationships |
| [5. Agent design](docs/05-agent-design.md) | Agent roles, tools, and boundaries |
| [6. Trust and evaluation](docs/06-trust-and-evaluation.md) | Hallucination defenses and quality measurement |
| [7. Security and operations](docs/07-security-and-operations.md) | Access, failure handling, cost, and monitoring |
| [8. Roadmap and open questions](docs/08-roadmap.md) | Delivery phases and what isn't settled |
| [Decision records](docs/adr/README.md) | Key choices, alternatives, and trade-offs |

## Technology

| Concern | Choice |
|---|---|
| Platform | Snowflake |
| Pipeline | Snowpark Python, SQL, Streams, Tasks, Alerts |
| Machine learning | Snowflake ML Functions: Anomaly Detection, Forecast, Classification |
| Language models | Cortex `AI_COMPLETE`, with the model set in configuration |
| Agents and retrieval | Cortex Agents, Cortex Analyst, Cortex Search |
| Application | React |

## Author

**Jason Moore**: data scientist working in applied AI. M.S. Applied Data Science and B.A. Artificial Intelligence, Indiana University Indianapolis.

[LinkedIn](https://www.linkedin.com/in/mooreai) · [GitHub](https://github.com/jmo-199)
