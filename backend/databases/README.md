# Relational data and transactions

The public Workplace backend role asks for relational database expertise and lists PostgreSQL as a plus. Use PostgreSQL for the study project. The actual database choice can vary by service. [Workplace backend posting](https://job-boards.greenhouse.io/verkada/jobs/5120808007)

Begin with primary and foreign keys, unique constraints, joins, indexes, transactions, isolation, and migrations. A constraint protects invariants regardless of which service writes the row. An index speeds up a supported lookup or sort while adding storage and write cost. Use a queue index shaped around the query, such as `(site_id, state, created_at)` for staff fetching pending visits ordered by arrival. [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) · [Indexes](https://www.postgresql.org/docs/current/indexes.html)

## Keep a decision and its notification intent together

Within one transaction, update the visit only if the caller's expected version and the current state match. Add an outbox event if the update succeeds. A separate worker can send the notification after commit. If delivery is retried, reuse a stable event ID for deduplication. [PostgreSQL transactions](https://www.postgresql.org/docs/current/tutorial-transactions.html) · [Transactional outbox pattern](https://docs.aws.amazon.com/prescriptive-guidance/latest/cloud-design-patterns/transactional-outbox.html)

```sql
UPDATE visits
SET state = 'approved', version = version + 1
WHERE site_id = $1
  AND id = $2
  AND version = $3
  AND state = 'pending_review'
RETURNING id, version;
```

Use trusted site context and parameterized SQL. A zero-row result means the update did not occur. Use an authorized scoped read if the API must distinguish missing records from stale versions. For creation, a unique key on site, operation, and idempotency key can prevent duplicate work. If the same key arrives with different input, return a conflict. Persist the original result or enough information to reconstruct it.

## Exercises

- Use two sessions to race the conditional update and check that only one returns a row. Roll back after inserting the outbox row and verify that neither change persists.
- Run `EXPLAIN` on a staff queue query before and after indexing. Use synthetic rows and compare both small and large datasets.
- Sketch a migration that adds a new optional field, handles older rows and clients, and backfills before enforcing a required constraint.
