# 5. Agent design

> **Status:** designed, not yet deployed.

The daily pipeline answers the questions known in advance. Agents handle the follow-ups, where the next step depends on what the last one found.

```mermaid
flowchart TB
    U(["User"]) --> AS["AI assistant<br/>conversation and routing"]
    AS -->|"why did this happen?"| DD["Drill-down agent<br/>investigation"]
    AS -->|"show me the numbers"| CA["Cortex Analyst<br/>structured metrics"]
    DD --> CA
    DD --> CS["Cortex Search<br/>interaction summaries"]
    DD --> MEM[("RCA memory")]
    DD --> V{"Verification agent<br/>critic"}
    V -->|"supported"| AS
    V -->|"not supported"| DD
    AS --> U
```

## Roles

| Agent | Responsible for | Not allowed to |
|---|---|---|
| **AI assistant** | Understanding the question, routing it, answering, and navigating the app | Make root cause claims of its own |
| **Drill-down agent** | Analyzing model outputs, KPI deviations, and summaries to explain what happened and why | Respond to users directly |
| **Verification agent** | Checking each claim against the evidence | Add new claims or rewrite the answer |

## Tools

| Tool | Used for |
|---|---|
| **Cortex Analyst** | Turning questions into SQL over a governed semantic layer |
| **Cortex Search** | Finding relevant interaction summaries |
| **RCA memory** | Checking what was already found |

[Cortex Agents](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents) supports Analyst and Search as tools, and custom tools built from stored procedures. A custom tool is how the assistant calls the drill-down agent.

## Example investigation

*Illustrative scenario, not real data.*

1. A user asks, "Why did billing calls jump on Tuesday?"
2. The assistant recognizes a root cause question and passes it to the drill-down agent.
3. The agent checks RCA memory, then gets the size of the change from Analyst.
4. It breaks the change down by line of business and finds it concentrated in one.
5. It searches that group's summaries and finds a shared theme.
6. The verification agent confirms the cited records support the conclusion.
7. The assistant answers with the cause, the evidence, and the option to open a case.

## Why separate agents

**Independent checking.** An agent reviewing its own work tends to agree with itself. The critic gets the evidence and the claim without the reasoning that led there.

**Easier evaluation.** Routing, investigation, and verification fail in different ways, so each gets its own tests.

**Narrow access.** Each agent gets only the tools its role needs.

The cost is added latency and more model calls. For that reason, the daily pipeline stays a fixed sequence, and agents run only when a user asks something open-ended.

## Guardrails

- Retries between the drill-down and verification agents are capped. At the cap, the answer is returned marked unconfirmed.
- Agents can read data and draft cases. A person confirms before a case is created.
- Text inside interaction summaries is treated as data, never as instructions.

---
Previous: [Data model](04-data-model.md) · Next: [Trust and evaluation](06-trust-and-evaluation.md)
