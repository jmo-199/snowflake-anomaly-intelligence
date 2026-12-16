# 0003. Limit the LLM to interpretation

**Status:** Accepted

## Context
LLMs are good at summarizing text and unreliable at arithmetic. Explanations here combine both.

## Decision
SQL computes every number before the LLM runs. The LLM receives those numbers as facts, explains them, and returns structured output.

## Alternatives
- **Give the LLM raw records:** simpler to build, but its numbers couldn't be trusted.
- **Let the LLM write its own SQL in the daily run:** flexible, but harder to test. This approach is kept for interactive questions through Cortex Analyst.

## Consequences
- Figures can be reproduced and checked.
- Prompts are smaller and cheaper.
- The LLM can only explain what was computed, so new kinds of evidence need new SQL.

[All decisions](README.md)
