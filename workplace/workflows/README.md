# Visitor workflows and state machines

A guest type defines how someone checks in. An approval workflow decides what happens after each answer or review action. A state machine records where an individual visit stands and which events can move it forward. Grace described helping large customers express branching rules without requiring admins to manipulate a complex flowchart. Verkada publicly documents guest types, custom questions, and host selection. [Guest types](https://help.verkada.com/guest/configuration/configure-guest-types) · [Hosts with guest types](https://help.verkada.com/guest/configuration/configure-guest-types/hosts-with-guest-types)

## Example for a fictional site

| Current state | Event | Condition | Next state |
| --- | --- | --- | --- |
| Submitted | Evaluate | All routine conditions pass | Approved |
| Submitted | Evaluate | More information is needed or a dependency is unavailable | Pending review |
| Submitted | Evaluate | A policy rule explicitly denies the visit | Denied |
| Pending review | Approve | Reviewer is permitted and expected version matches | Approved |
| Pending review | Deny | Reviewer is permitted and expected version matches | Denied |
| Pending review | Expire | Review window elapsed | Expired |

Evaluate from validated inputs and an explicit version of a policy. Make precedence visible. If a deny rule and an automatic approval both match, the practice policy should pick the deny rule. Handle unknown inputs and conflicting rules before publication. Treat routing a review to a staff member and granting approval as two separate decisions. Log the decision source and relevant policy version with appropriate access controls.

## Separate definition, execution, and delivery

1. **Definition** holds versioned questions, conditions, allowed reviewer groups, and valid outcomes. Validate references and ensure branches can reach an end state before publishing.
2. **Execution** uses one immutable definition version for each active visit. A new edit can become active for forthcoming visits without changing the rules under a reviewer.
3. **Delivery** handles side effects such as notifying a reviewer after a committed transition. Use a durable outbox or equivalent and deduplicate retries. [Databases and transactions](../../backend/databases/README.md)

## Exercise

Write a table test for every row above and harmful combinations such as approving an expired visit or receiving the same review event twice. Present a readable summary such as “For a contractor without a host answer, send to reception.” Include a preview using sample answers and show the chosen branch. Ask what the UI should display when a visit must wait while a reviewer is unavailable. [Go capstone](../../backend/go/capstone.md) · [Gemini draft workflow](../gemini/README.md)
