# Microservices and reliability

A microservice owns a bounded responsibility and exposes a contract. Grace described Verkada as using microservices. For preparation, sketch a fictional workflow service that owns visit state, a worker that delivers notifications, and an integration boundary that fetches external data. Keep the first Go lab in one process so you can test the domain before distributing it.

| Concern | Practice approach |
| --- | --- |
| Ownership | Assign one service authority over a visit's state. Have other services use its API or consume committed events. |
| HTTP vs. queue | Use synchronous HTTP when the caller needs an immediate answer. Queue retryable work, such as a notification, when the caller can proceed without it. |
| Timeouts and retries | Derive downstream budgets from the request deadline. Retry transient failures only when the operation is safe to repeat, with backoff, jitter, and a cap. |
| Delivery | Design for duplicate messages. Make state mutations idempotent and place an outbox event in the commit that changes the state. |
| Compatibility | Make new fields optional or add a new version when changing a contract. Verify that events queued by an older producer still work during rollouts. |
| Load | Limit worker concurrency and queue depth. Track queue age and request latency so backlogs are visible before they affect the whole service. |

[Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html) · [AWS guidance on timeouts, retries, and jitter](https://aws.amazon.com/builders-library/timeouts-retries-and-backoff-with-jitter/)

## Follow one visit across services

Use structured logs for individual events, metrics for aggregate behavior, and traces for timing across requests. Connect them with a request or trace ID. Record counts, error rates, latency, queue age, and review transitions. Keep metrics labels bounded and use approved, minimal fields in logs. [OpenTelemetry signals](https://opentelemetry.io/docs/concepts/signals/)

Exercise a failed notification provider after the visit has been approved. Explain why the decision remains committed, where the retry lives, and how the worker recognizes a duplicate. Then repeat the exercise for a failing eligibility dependency, where staff review may be needed before any approval. [Workflow guide](../../workplace/workflows/README.md)
