# 0005. Build a React application instead of a dashboard

**Status:** Accepted. Replaces the POC's Tableau dashboard and an earlier Streamlit plan.

## Context
A dashboard shows a finding. Users also need to investigate it, add it to a report, and assign it to someone.

## Decision
Build a React application backed by Snowflake.

## Alternatives
- **Tableau:** already in use and strong for charts, but not designed for case workflows or conversation.
- **Streamlit in Snowflake:** fastest to build, with less control over complex interaction.

## Consequences
- Investigation, reporting, cases, and the assistant share one interface.
- More to build and maintain than a dashboard.
- The app needs a server layer for credentials and per-user access.

[All decisions](README.md)
