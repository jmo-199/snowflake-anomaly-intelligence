# 7. Security and operations

## Data protection

| Control | Approach |
|---|---|
| **Data boundary** | Detection, LLM calls, retrieval, and storage all run in Snowflake |
| **Access** | Role-based, so managers see only their own areas |
| **Application identity** | The app connects through a dedicated service account, with credentials held server-side |
| **Least privilege** | Pipeline, agents, and app use separate roles |
| **Auditability** | Every analysis keeps its evidence, prompt version, and verdict |

### The service account problem

When an app connects through one service account, Snowflake sees the same identity for every user. Policies based on the connected user can't tell two managers apart.

The user's area therefore has to be resolved on the server and applied to every query, **including the ones agents make**. Otherwise an assistant could summarize data its user isn't allowed to open. Cross-area access tests are a release requirement.

## Governance

The proposed architecture went through technology governance and Responsible AI review. Three design choices support that kind of review:

- A person makes the final decision on every finding.
- Verified and unconfirmed results are visibly different.
- Any conclusion can be traced to its source records.

## When things go wrong

| Failure | Response |
|---|---|
| Source data is late | The run waits instead of scoring an incomplete day |
| LLM output can't be parsed | Logged as an error, never saved as a success |
| LLM service is unavailable | The anomaly is still published, marked as awaiting explanation |
| One anomaly fails | The others continue, and the failed one is retried |
| A day is rerun | Idempotent writes prevent duplicates |
| A hosted model is retired | The replacement is set in configuration after passing release checks |

The most important rule is that **detection never depends on the LLM**. If the AI layer is down, users still see what changed.

## Cost control

| Lever | Effect |
|---|---|
| 99% prediction interval | Only strong signals reach an LLM |
| Check memory first | Finished work isn't repeated |
| Fixed sample size | Caps tokens per analysis |
| Agents only on demand | Open-ended reasoning runs when someone asks |
| Resource monitors and agent budgets | Limits on warehouse and agent spending |

## What to monitor

- **Pipeline:** run success, duration, and data freshness
- **Detection:** anomalies per day, where a sudden change suggests a data issue or drift
- **Explanations:** share verified, unconfirmed, and errored
- **Cost:** credits and tokens per verified analysis
- **Use:** findings opened, cases created, and reviewer feedback

---
Previous: [Trust and evaluation](06-trust-and-evaluation.md) · Next: [Roadmap](08-roadmap.md)
