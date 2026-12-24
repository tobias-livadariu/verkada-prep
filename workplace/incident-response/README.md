# School visitor management and incident response

Guest for Schools supports visitor screening, school system integrations, and student arrival and pick-up workflows. An SIS is a student information system. Verkada also publicly documents Incident Response for tracking staff and visitors and, for schools, reuniting students with guardians. A response template can define the people tracked and a workflow for a response. Grace described emergency management as a possible area of work whose timing and scope were still open. [Guest for Schools](https://www.verkada.com/workplace/guest-for-schools/) · [Incident Response setup](https://help.verkada.com/incident-response/getting-started/get-started-with-incident-response)

## Model the software responsibilities

- **Roster and status.** Separate who is expected to be present from who has been accounted for. Record freshness and make unknown status visible to staff. Preserve a stable roster identity even if display details change.
- **Concurrent updates.** Two staff devices can update the same record. Decide when a later change is valid and when a conflict needs review. Keep an audit history of corrections.
- **Guardians and reunification.** Scope displayed information and permitted release actions to authorized personnel. A repeated update should not create a duplicate release record.
- **Drill workflow.** Store whether a response is a drill and use that mode in reporting and notification behavior. The public product supports separate drill behavior, including an option to notify staff. [Incident Response setup](https://help.verkada.com/incident-response/getting-started/get-started-with-incident-response)
- **Network loss.** Make stale information visible. Reconcile queued updates or refresh on reconnect according to the state rules. Show confirmation after the server acknowledges a change. [Incident Response portal](https://help.verkada.com/incident-response/getting-started/incident-response-portal) · [WebSockets](../../backend/websockets/README.md)

## Exercise

Use a fictional campus with a synthetic roster. Simulate staff on two screens recording status updates. Disconnect one screen during an update and verify how the system shows staleness and resolves a conflict on return. Explain why a demo drill must carry its mode through both notification and reporting paths.
