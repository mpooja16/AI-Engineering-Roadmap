# Model Lifecycle and Monitoring

## Lifecycle
Data/version tracking → experiment → evaluation → model packaging → release approval → deployment → monitoring → rollback or retraining decision.

## What to monitor
- Service health: uptime, errors, latency.
- Model behavior: quality metrics and task success.
- Data: schema changes, missing values, distribution shifts.
- LLM systems: token use, provider errors, refusal rates, cost, and evaluation regressions.
- Security: access anomalies and secret exposure.

## Practice
Add structured logs and a health endpoint to a small model API. Define alerts and a rollback plan. Avoid collecting sensitive user content unless necessary and permitted.
