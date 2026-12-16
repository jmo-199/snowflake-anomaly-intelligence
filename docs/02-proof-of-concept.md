# 2. Proof of concept

The POC tested one idea: simple, explainable statistics can find volume spikes worth investigating, and a tightly constrained LLM could explain them.

**Scope:** detection was built on non-production data and presented in Tableau. The root cause stage was specified in detail and became the basis for the production design.

```mermaid
flowchart TB
    subgraph BUILT["Built"]
        direction LR
        D[("365 days of<br/>daily counts")] --> Z{"Z-score<br/>at least 2.0"}
        Z -->|pass| L{"Volume lift<br/>at least 20%"}
        L -->|pass| A["Flagged anomaly"]
        A --> T["Tableau dashboard"]
    end
    subgraph SPEC["Specified"]
        direction LR
        Q["KPI deltas"] --> DR["Draft LLM"] --> C["Citation check<br/>and critic LLM"] --> M[("RCA results")]
    end
    A -.-> Q
```

## How detection works

Interactions are counted per day for each **series**, a combination of topic, line of business, and interaction type. A day is flagged only when it clears both gates:

| Gate | Threshold | What it catches |
|---|---|---|
| Z-score | Absolute value of at least 2.0 | Days that are unusual for that series |
| Volume lift | At least 20% versus baseline | Drops changes that are statistically odd but too small to matter |

The second gate matters most for quiet series. When a topic normally varies by only a few contacts, a tiny change can produce a high z-score.

## How explanation was specified

1. Compute the change in resolution rate, sentiment, and sub-topic mix against the prior six days.
2. Pull a 15-record sample, prioritizing the spike day and unresolved contacts.
3. Ask an LLM for a structured explanation that cites records from that sample.
4. Check in code that every cited record exists in the sample.
5. Ask a second LLM to audit the explanation against the same evidence.
6. Mark it verified only if steps 4 and 5 both pass.

## What it taught me

| Lesson | Effect on the production design |
|---|---|
| A fixed z-score ignores trend and weekly patterns, so an ordinary Monday can look unusual | [Moved to Snowflake ML](adr/0002-snowflake-ml-detection.md), which models both |
| Statistical significance and business significance are different | KPI impact became its own layer |
| Letting an LLM calculate invites errors | [All numbers are computed in SQL](adr/0003-constrained-narrator.md) |
| Dashboards show a finding but don't move it forward | [Moved to a React app](adr/0005-react-application.md) with case assignment |
| An external scheduler adds another system that can fail | Orchestration moved to Snowflake Tasks |

---
Previous: [Problem and context](01-problem-and-context.md) · Next: [Production architecture](03-production-architecture.md)
