# 1. Problem and context

## The setting

A healthcare contact center handles four interaction streams: member calls, member chats, provider calls, and provider chats. Each interaction has a topic, a line of business, a resolution outcome, a sentiment, and a short text summary.

When volume jumps for one topic in one line of business, something caused it. The useful question is what, and the answer usually sits in the summaries instead of the counts.

## Where it started

I inherited a detection model that ran in a Jupyter notebook. Each day meant running it by hand, exporting Excel reports, and emailing them out, alongside a standard Tableau dashboard. Two problems stood out:

- **It struggled to find the real needles.** Too much of what surfaced wasn't worth investigating.
- **The process was manual.** It was slow and hard to keep reliable.

Even a good detection left the hardest work to the reader: opening records, reading summaries, and working out the cause.

## Goals

- Detect unusual patterns across all monitored series every day, without manual steps.
- Explain each one with evidence a reader can check.
- Show whether it affected the KPIs the business cares about.
- Let a user go from finding to assigned case in one place.
- Keep sensitive data inside the governed platform.

## Non-goals

- **Real-time alerting.** Source data refreshes daily, so the system runs daily.
- **Autonomous remediation.** The system recommends. People decide.
- **Replacing analysts.** It takes on the first pass of an investigation so analysts can start from evidence.

## Constraints that shaped the design

| Constraint | Consequence |
|---|---|
| Summaries contain sensitive member information | Processing stays inside Snowflake, with role-based access |
| Findings influence operational decisions | Unverified explanations must be visibly marked |
| LLM cost grows with volume | A statistical gate sits before every LLM call |
| Capabilities are approved separately | Layers are independent, so each can ship without the next |

---
[Back to overview](../README.md) · Next: [Proof of concept](02-proof-of-concept.md)
