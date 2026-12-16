# 0002. Use Snowflake ML for detection

**Status:** Accepted. Replaces the POC's z-score method.

## Context
The POC flagged days using a z-score and a volume-lift threshold. It was easy to explain, but it compares each day with a flat average and ignores trend and weekly patterns.

## Decision
Use Snowflake ML Anomaly Detection with a 99% prediction interval and a composite series key.

## Alternatives
- **Keep the z-score:** transparent and cheap, but weak on seasonal data.
- **Fourier-based seasonality with SQL:** handles cycles, but means maintaining custom math.
- **Custom model, such as XGBoost:** the most control, with the most work to train, deploy, and monitor.

## Consequences
- Trend and calendar effects are handled without custom modeling.
- One model covers many series, with expected ranges that can be shown to users.
- The algorithm can't be chosen or tuned in depth.
- Models can't be updated in place, so retraining must be scheduled.
- The z-score method remains useful as a baseline the new model has to beat.

[All decisions](README.md)
