# 3. Production architecture

> **Status:** designed, not yet deployed.

The system combines classical ML for structured data, LLMs for unstructured context, and agents for investigation. This pattern is often called a *compound AI system*: each component does the job it is reliable at, and the architecture covers for what it isn't.

## The daily run

```mermaid
sequenceDiagram
    autonumber
    participant S as Source tables
    participant P as Pipeline (Tasks)
    participant M as Snowflake ML
    participant L as Cortex LLM
    participant R as RCA memory
    participant A as React app

    S->>P: New daily data arrives
    P->>P: Refresh metrics and KPI baselines
    P->>M: Score the latest day for every series
    M-->>P: Anomalies outside the 99% interval
    P->>P: Measure KPI impact in SQL
    P->>R: Look up prior findings for the series
    P->>L: Draft explanation from facts and summaries
    L-->>P: Structured draft with cited records
    P->>P: Gate 1, check citations in code
    P->>L: Gate 2, critic audits the draft
    L-->>P: Verdict
    P->>R: Save result and status
    R->>A: Findings ready for users
```

## Layer by layer

### 1. Metrics and baselines

Source interactions are aggregated to one row per day, series, and metric. Baselines summarize what is normal for each KPI.

Metrics are stored in **long format**, with the metric name as a value instead of a column. Monitoring a new metric means adding rows, with no change to tables or downstream logic. This is how the system grows from contact volume to the other measures the business tracks.

### 2. Detection and prediction

| Function | Role |
|---|---|
| **Anomaly Detection** | Learns each series' expected range and flags days outside it |
| **Forecast** | Projects the KPIs that deviated alongside an anomaly |
| **Classification** | Categorizes results so they can be grouped and prioritized |

One anomaly model covers many series through a composite series key. [Snowflake's implementation](https://docs.snowflake.com/en/user-guide/ml-functions/anomaly-detection) is a gradient boosting machine that accounts for trend and calendar effects. It returns an expected value and bounds along with the flag, so a user can see how far outside normal a day was.

Two platform behaviors affect the design:

- **Models can't be updated in place.** Retraining is a scheduled job that creates a new model.
- **Sparse series produce weak forecasts.** Series with under 30 days of history are excluded from training.

### 3. KPI impact

An anomaly matters more when it moves something the business measures. This layer compares resolution, sentiment, and sub-topic mix on the anomalous day with the baseline.

It runs entirely in SQL. Its output is the **fact set**: the only numbers the LLM may use.

### 4. Root cause analysis

The LLM receives the fact set, a sample of interaction summaries, and any prior findings for the series. It returns structured output with three main parts:

- **Primary driver:** the most likely cause, with cited records
- **Emerging issues:** secondary patterns worth watching
- **Recommended action:** a suggested next step

The model name and prompts live in versioned configuration, because hosted models are retired on the provider's schedule. See [ADR 0006](adr/0006-model-as-configuration.md).

### 5. Verification

Each draft goes through a deterministic citation check and an independent critic. Failed drafts are kept and marked unconfirmed. Details are in [Trust and evaluation](06-trust-and-evaluation.md).

### 6. RCA memory

Results are written to a persistent table that serves two purposes: it feeds the application, and it gives later analyses context. If a series spiked before, the next analysis can see what was found then.

As an anomaly develops over several days, its analysis is refreshed and saved as a new version, so the history of what was believed, and when, is preserved.

### 7. Agents

A drill-down agent investigates and an AI assistant talks to users. See [Agent design](05-agent-design.md).

### 8. Application

| View | Purpose |
|---|---|
| **Executive overview** | Current anomalies and KPI status |
| **Root cause insights** | Explanations with their supporting evidence |
| **Report builder** | Collect findings into a shareable report |
| **Case assignment** | Turn a finding into an owned ticket |
| **AI assistant** | Ask questions, navigate, and chart data in plain language |

## Orchestration

```mermaid
flowchart LR
    ST["Stream<br/>detects new data"] --> T1["Task<br/>metrics"] --> T2["Task<br/>detection"] --> T3["Task<br/>KPI impact"] --> T4["Task<br/>RCA and verification"] --> AL["Alert<br/>notify on findings"]
    RT["Scheduled task<br/>model retraining"] -.-> T2
```

A stream confirms that new data has arrived, so the pipeline doesn't analyze a stale day. Each task depends on the one before it, which keeps failures contained and easy to locate.

---
Previous: [Proof of concept](02-proof-of-concept.md) · Next: [Data model](04-data-model.md)
