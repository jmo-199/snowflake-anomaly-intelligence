# 4. Data model

This is a logical model with generic names. It does not reflect any real schema.

```mermaid
erDiagram
    INTERACTION }o--|| SERIES : "belongs to"
    SERIES ||--o{ DAILY_METRIC : "measured by"
    SERIES ||--o{ ANOMALY : "produces"
    ANOMALY ||--o{ KPI_IMPACT : "has"
    ANOMALY ||--o{ RCA_VERSION : "explained by"
    RCA_VERSION ||--o{ EVIDENCE : "cites"
    INTERACTION ||--o{ EVIDENCE : "cited in"
    PROMPT_CONFIG ||--o{ RCA_VERSION : "generated with"
    ANOMALY ||--o{ CASE_RECORD : "assigned as"

    SERIES {
        string series_key PK
        string topic
        string line_of_business
        string interaction_type
    }
    DAILY_METRIC {
        string series_key FK
        date metric_date
        string metric_name
        float metric_value
    }
    ANOMALY {
        string anomaly_id PK
        string series_key FK
        date event_date
        float observed
        float expected
        float lower_bound
        float upper_bound
    }
    KPI_IMPACT {
        string anomaly_id FK
        string kpi_name
        float baseline_value
        float event_value
    }
    RCA_VERSION {
        string anomaly_id FK
        int version
        string primary_driver
        string recommended_action
        string model_name
        string prompt_version
        string status
    }
    EVIDENCE {
        string anomaly_id FK
        int version FK
        string interaction_id FK
    }
```

## Grain

| Entity | One row per |
|---|---|
| `INTERACTION` | Call or chat |
| `DAILY_METRIC` | Series, day, and metric |
| `ANOMALY` | Series and event |
| `KPI_IMPACT` | Anomaly and KPI |
| `RCA_VERSION` | Anomaly and analysis version |
| `EVIDENCE` | Cited interaction in an analysis version |
| `PROMPT_CONFIG` | Prompt type and version |
| `CASE_RECORD` | Assigned case |

## Choices worth explaining

**Composite series key.** Topic, line of business, and interaction type combine into one key, because the detector identifies each series by a single column. The separator must never appear in the source values.

**Evidence as its own table.** Citations could sit inside the analysis text. Storing them as rows means anyone can trace a conclusion to the interactions behind it with a join.

**Versioned analyses.** An anomaly can last several days and the best explanation can change. New versions are added and earlier ones are kept.

**Idempotent writes.** Rerunning a day must not create duplicates. Snowflake standard tables [don't enforce unique constraints](https://docs.snowflake.com/en/sql-reference/constraints-overview), so the write logic has to guarantee this with a merge on the business key.

---
Previous: [Production architecture](03-production-architecture.md) · Next: [Agent design](05-agent-design.md)
