# 0001. Keep the whole system inside Snowflake

**Status:** Accepted

## Context
The source data already lives in Snowflake and includes sensitive member information. The original process exported it to notebooks and spreadsheets.

## Decision
Run detection, LLM calls, retrieval, orchestration, and storage in Snowflake.

## Alternatives
- **External ML platform:** more modeling freedom, but sensitive data would be copied to a second system that also needs governing.
- **External LLM API:** wider model choice, but summaries would leave the governed boundary.
- **External scheduler,** as in the POC: familiar, but adds another system to run and monitor.

## Consequences
- One security model and one place to audit.
- Fewer systems to operate.
- Model choice is limited to what Snowflake hosts, and the design is tied to one vendor.

[All decisions](README.md)
