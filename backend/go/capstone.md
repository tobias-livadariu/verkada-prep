# Capstone: visitor approval service

Build a local demo with fictional sites, people, and documents. Each milestone stands on its own. Start from the [HTTP lab](services.md) and use the [workflow guide](../../workplace/workflows/README.md) as the domain reference.

| Milestone | Implement | Demonstrate |
| --- | --- | --- |
| 1. Go decision engine | Define `Visit`, `State`, and `Event`. Implement a pure transition function and table-driven tests. Add `POST /visits` and `GET /visits/{id}` against an in-memory store guarded by a mutex. | A routine delivery is approved, a contractor goes to review, and an invalid event yields a conflict without changing the stored state. |
| 2. Safe review and delivery | Add `POST /visits/{id}/decision` with a staff role in a test fixture. Persist site, state, version, and a notification outbox. Protect creation with an idempotency key scoped to the site and operation. | Double submit returns one visit. Two reviews based on the same version leave one committed decision and one outbox entry. Cross-site review is rejected. |
| 3. UI and live status | Build a React kiosk form and staff queue. Send an update over WebSocket after commit. On reconnect, reload a versioned HTTP snapshot. | Show submit, review, and status change. Disconnect before approval and verify that reconnect restores the decided state. Automate one flow in Playwright. |
| 4. Configuration assistant | Add a chat entrypoint and a fake Gemini adapter that proposes typed edits for questions and routing. Show an editable diff and explicit publish action. | Show an ambiguous request that needs clarification and a well-formed draft edited by the user. Demonstrate that closing the draft preserves the published workflow. |

## Choose an API boundary

A check-in returns an opaque visit ID and the state visible to that caller. Staff review submits an event and an expected version. A stale version results in an HTTP 409 and a refresh. For the practice kiosk, use a visit-scoped session to retrieve that visit's public status. Keep tenant identity and staff permissions in trusted server context. See [databases](../databases/README.md) and [healthcare privacy](../../workplace/healthcare-privacy/README.md) for the checks behind this boundary.

## Demo script

1. Show a routine visit and a second visit needing review.
2. Review the second visit twice from two sessions. Show the single resulting transition.
3. Disconnect the kiosk, make a change, reconnect, and show the refreshed state.
4. If the assistant is ready, draft a questionnaire through chat and adjust it by hand before publishing.

Bring an automated test for each completed milestone and a short explanation of what you would measure before optimizing the service.
