# 0006. Treat the LLM as configuration

**Status:** Accepted

## Context
The POC specification named Claude 3.5 Sonnet. Snowflake [retired that model in March 2026](https://docs.snowflake.com/en/release-notes/bcr-bundles/un-bundled/bcr-april-model-deprecations), and calls to a retired model fail. The older `COMPLETE` function is also [being deprecated](https://docs.snowflake.com/en/sql-reference/functions/complete-snowflake-cortex) in favor of `AI_COMPLETE`.

## Decision
Store model names and prompts in versioned configuration. Call models through `AI_COMPLETE`. Record the model and prompt version with every result.

## Alternatives
- **Hard-code the model:** simpler, until it is retired.
- **Always use the newest model:** no maintenance, but behavior could change without testing.

## Consequences
- Changing models needs no pipeline change.
- Every result can be traced to the model and prompt that produced it.
- Each change has to pass the [release checks](../06-trust-and-evaluation.md#release-checks) first.

[All decisions](README.md)
