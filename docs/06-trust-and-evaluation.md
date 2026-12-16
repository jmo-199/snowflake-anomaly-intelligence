# 6. Trust and evaluation

A wrong explanation that sounds right is worse than no explanation, because someone may act on it. The design assumes the LLM will sometimes be wrong and focuses on catching it.

## Defense in depth

```mermaid
flowchart LR
    F["1. Facts computed<br/>in SQL"] --> D["2. Structured<br/>draft"]
    D --> G1{"3. Citation check<br/>deterministic"}
    G1 --> G2{"4. Critic<br/>independent LLM"}
    G2 -->|"both pass"| OK["Verified"]
    G2 -->|"either fails"| NO["Unconfirmed"]
    D -->|"can't be parsed"| ERR["Error, logged"]
```

| Layer | Failure it addresses |
|---|---|
| **Precomputed facts** | Invented or miscalculated numbers |
| **Structured output** | Missing fields and answers that can't be checked |
| **Citation check** | References to records that don't exist |
| **Critic** | Real citations that don't support the claim |

### Gate 1: citation check

The set of cited records is compared with the set the model was shown. Any record outside that set fails the draft, and so does citing nothing. This is plain set logic with no model involved, so it catches every invented reference.

It can't tell whether a real record supports the claim. That is the second gate's job.

### Gate 2: critic

A separate LLM call receives the draft, the facts, the sample, and the citation result. It returns a verdict, a confidence score, and any missing evidence.

### Known limits

- The critic is also an LLM and can share blind spots with the drafter, so the gates are complementary rather than fully independent.
- Both gates judge against the sample. If the real cause isn't in the sample, a well-supported explanation can still be incomplete.
- A confidence score from an LLM is useful for ranking. It is not a calibrated probability.

These limits are why people confirm findings before acting on them.

## Measuring quality

The gates decide whether one result can be shown as verified. Evaluation tracks whether the system is good over time.

**Explanations** are scored by an LLM judge on four dimensions:

| Dimension | Question |
|---|---|
| **Faithfulness** | Is every claim supported by the evidence? |
| **Relevance** | Does it explain this anomaly? |
| **Completeness** | Does it cover the main drivers? |
| **Consistency** | Do similar inputs produce similar conclusions? |

Judge scores need to be compared with human ratings on a sample before they are relied on.

**Detection** needs different measures:

| Measure | Question |
|---|---|
| **Precision** | Of everything flagged, how much did reviewers confirm as real? |
| **Known-event recall** | Does it catch incidents already known to have happened? |
| **Alert volume** | Can the team review what it produces? |

Performance results will be published here only once they are measured on production data.

## Release checks

Before a prompt, model, or threshold change goes live, it runs against a fixed set of historical dates with known outcomes. It ships only if it performs at least as well as the current version.

---
Previous: [Agent design](05-agent-design.md) · Next: [Security and operations](07-security-and-operations.md)
