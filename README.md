# Verkada Workplace internship prep

Start with [Go](backend/go/README.md). Use one practice project throughout this repo: a visitor approval service for a fictional site. Start with a tested decision function, expose it over HTTP, and then add persistence, a review UI, and live status updates as time permits. The [capstone](backend/go/capstone.md) gives each milestone a finish line.

## Study sequence

| Block | Study | End-of-block check |
| --- | --- | --- |
| 1 | [Go fundamentals](backend/go/README.md) and [HTTP services and testing](backend/go/services.md) | Run the HTTP lab and explain how invalid input differs from a valid request that requires staff review. |
| 2 | [Concurrency](backend/concurrency/README.md), [databases](backend/databases/README.md), and [workflow modeling](workplace/workflows/README.md) | Two simultaneous approvals produce one valid transition and one notification intent. |
| 3 | [Microservices](backend/microservices/README.md), [Python](backend/python/README.md), [WebSockets](backend/websockets/README.md), and [CI](ci/README.md) | Trace one check-in through storage, notification delivery, and client reconnect. |
| 4 | [React](frontend/react/README.md), [TypeScript](frontend/typescript/README.md), [CSS](frontend/css/README.md), and [Playwright](frontend/playwright/README.md) | A reviewer completes one approval flow using only the keyboard, with a passing browser test. |
| 5 | [AWS](backend/aws/README.md), [Terraform](backend/terraform/README.md), and [Kubernetes](backend/kubernetes/README.md) | Explain where compute, configuration, data, and authorization live in your practice design. |
| 6 | [Gemini and PDFs](workplace/gemini/README.md), [healthcare privacy](workplace/healthcare-privacy/README.md), and [incident response](workplace/incident-response/README.md) | Demo a synthetic draft-and-review flow and explain what the public kiosk can display. |
| Brief review | [iOS and Android](mobile/README.md) and [C++ firmware](firmware/README.md) | Explain how device lifecycle and connectivity affect a check-in. |

A block can take several sessions. If time is short, finish the Go HTTP lab, practice cancellation, and build the first two [capstone milestones](backend/go/capstone.md). Read the [Workplace context](workplace/README.md) for the vocabulary behind the examples.

## Directory audit

The original folders covered Go, concurrency, WebSockets, AWS, Terraform, Kubernetes, React, Playwright, and mobile. The Playwright directory spelling is now `frontend/playwright`. All of those topics have guides.

The meeting notes also called for Python, TypeScript, CSS, GitHub-triggered CI, backend builds, C++ firmware, microservices, approval workflows, healthcare privacy, incident response, and Gemini-assisted configuration and document processing. Those have guides now. Relational databases are an additional study topic because Verkada’s public Workplace backend posting calls out relational databases and lists PostgreSQL as a plus. [Workplace backend posting](https://job-boards.greenhouse.io/verkada/jobs/5120808007)

The [Workplace guide](workplace/README.md) distinguishes what came from the Dec. 22 conversation, what public sources confirm, and what remains uncertain about the May assignment.
