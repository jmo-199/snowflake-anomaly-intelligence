# 8. Roadmap and open questions

## Delivery phases

Each phase is useful without the next one, and starts with the least sensitive data.

| Phase | Scope | Ready to move on when |
|---|---|---|
| **0. Proof of concept** ✓ | Statistical detection, Tableau, non-production data | Approach demonstrated |
| **1. Production detection** | Snowflake ML on daily aggregated counts, scheduled | Reviewers confirm enough alerts are worth their time |
| **2. Explanation** | Root cause analysis, two-gate verification, RCA memory | Verified explanations agree with analyst findings |
| **3. Application** | React app, reports, case assignment | Users take findings through to cases |
| **4. Agents** | Drill-down agent, AI assistant, verification agent | Answers pass evaluation and access tests |
| **5. Expansion** | More metrics, forecasting, classification | Each new metric meets the phase 1 standard |

Aggregated counts come first because they contain no member-level detail. Summaries carry more risk, so they wait until detection has proven its value.

## Open questions

**One explanation step or several?** Anomalies, forecasts, and classifications could share one LLM call or have one each. A single call sees the connections between them. Separate calls are easier to test and retry.

**How should reviewer feedback change the system?** Verdicts such as *real*, *noise*, or *already known* could tune thresholds, label training data, or inform later analyses. Each has a different risk of teaching the system to ignore something important.

**How should content-only anomalies be handled?** What people call about can shift while volume stays flat. That needs its own detection method, separate from volume.

**How should related anomalies be grouped?** One incident can affect several series at once. Showing it as one event would reduce noise, but wrong grouping could hide a second problem.

---
Previous: [Security and operations](07-security-and-operations.md) · [Back to overview](../README.md)
