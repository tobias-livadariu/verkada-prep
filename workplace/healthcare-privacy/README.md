# Healthcare visitor workflows and privacy

Verkada's public Guest documentation describes an electronic medical records integration, staff search in a role-gated portal, and patient-specific approved or denied visitor lists. The meeting described a more self-service flow where the public kiosk can request a decision without offering patient lookup. An EMR or EHR is the hospital's electronic record system. The VPN in the meeting was one element of that integration boundary. [Healthcare portal](https://help.verkada.com/guest/healthcare/use-the-guest-healthcare-portal) · [Guest for Healthcare](https://www.verkada.com/blog/introducing-guest-for-healthcare/)

## Translate privacy requirements into engineering boundaries

HIPAA's Security Rule addresses administrative, physical, and technical safeguards for electronic protected health information (ePHI). Grace described separate storage and very limited access for the healthcare product. Record those as product architecture requirements from the meeting. HHS discusses safeguards and facility-directory disclosures in separate materials. [HHS Security Rule summary](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html) · [HHS facility directory FAQs](https://www.hhs.gov/hipaa/for-professionals/faq/facility-directories/index.html)

| Surface | Practice design |
| --- | --- |
| Public kiosk | Send a scoped check-in request. Show a neutral request status or ask the visitor to see staff. Keep patient search results, room numbers, and private denial reasons out of the kiosk response. |
| Staff portal | Authorize role and site on each lookup and review action. Show only the fields needed for the specific task. |
| Eligibility service | Compare information behind a restricted boundary. Treat ambiguous matches, timeouts, stale data, and missing permissions as cases requiring staff handling. |
| Integration and storage | Use separate application identities with narrow grants, enforce tenant scope, restrict network paths, and follow the product's storage, retention, and audit policies. |
| Logs and events | Prefer opaque IDs and coarse statuses. Keep names, raw integration payloads, and free text out of general logs, metrics, traces, and public WebSocket updates. |

A neutral kiosk message can still disclose information if status transitions, response shapes, or badge output reveal which cases matched a patient. Review the whole user-visible interaction with the same privacy goal. Keep staff and kiosk projections separate. [HHS Security Rule summary](https://www.hhs.gov/hipaa/for-professionals/security/laws-regulations/index.html)

## Exercise

Use synthetic input to model a permitted visit, a restricted visit, an ambiguous request, and an unavailable integration. For each, write down the stored decision, the authorized staff view, and the public response. Add a test that compares the public response for cases that must be indistinguishable. Add a separate cross-site authorization test and a test for timeout routing. [Workflow states](../workflows/README.md) · [WebSockets](../../backend/websockets/README.md)
