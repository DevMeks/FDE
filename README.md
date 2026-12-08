# AI Forward Deployed Engineer - Build Portfolio

24 projects over 6 months (Dec 14, 2026 - Jun 13, 2027): four a month, one each in fintech, health, insurance and logistics, getting harder every month.
This repo tracks them. Each project gets its own public repo when you start it; link it from the project's issue.

## How to track progress

- **Issues:** one per project, with the MVP as a checklist. Tick items as you finish them; close the issue when the MVP is done.
- **Milestones:** one per month, due on the last day of that month in the plan. The milestone page shows % complete.
- **Labels:** `fintech` `health` `insurance` `logistics` for sector, `level-1` to `level-6` for complexity, `flagship` for the three portfolio pieces.
- **Hours:** time is logged separately; this repo tracks what shipped.

## Ground rules

- MVP first. Stretch goals only once the MVP checklist is complete.
- Synthetic or public data only. No employer or customer data, ever.
- Every project README opens with the problem, the result and one number.
- A real-world initiative from day-to-day work can replace a Month 5 project in the same sector, as long as only a sanitized write-up goes public.
- Behind by more than a week? Ship the MVP of all four and drop the stretch goals; don't skip a sector.

## Month 1 - Foundations (Dec 14 - Jan 10)

Python, REST APIs, SQL, testing, and working with a coding agent. No LLM required yet. Budget: ~12 hrs per project.

| # | Sector | Project | What it proves |
| --- | --- | --- | --- |
| 01 | Fintech | [Expense Categorizer API](projects/m1-fintech-expense-categorizer-api/README.md) | REST design, SQL, parsing messy input, testing |
| 02 | Health | [Medication Schedule and Refill Reminder API](projects/m1-health-medication-schedule-api/README.md) | Data modeling, date/time edge cases, validation |
| 03 | Insurance | [Auto Insurance Premium Rating Engine](projects/m1-insurance-auto-premium-rating-engine/README.md) | Configuration-driven logic, explainability, property-based testing |
| 04 | Logistics | [Shipment Tracker with Status State Machine](projects/m1-logistics-shipment-tracker-state-machine/README.md) | State machines, idempotency, event ordering |

## Month 2 - LLM applications (Jan 11 - Feb 7)

Structured outputs, retrieval (RAG) with citations, tool use, human approval steps. Budget: ~14 hrs per project.

| # | Sector | Project | What it proves |
| --- | --- | --- | --- |
| 05 | Fintech | [Core Banking Migration Co-pilot (Flagship 1, v1)](projects/m2-fintech-core-banking-migration-copilot/README.md) ⭐ | Structured outputs, human-in-the-loop design, data profiling |
| 06 | Health | [Public Health Guideline Q&A with Citations](projects/m2-health-public-health-guideline-qa/README.md) | RAG, citations, refusal and safety behaviour |
| 07 | Insurance | [Policy Wording Explainer](projects/m2-insurance-policy-wording-explainer/README.md) | Document structure, retrieval over legal text, answer grounding |
| 08 | Logistics | [Freight Booking Email Agent](projects/m2-logistics-freight-email-booking-agent/README.md) | Tool use, agent loops, clarifying-question design |

## Month 3 - Production discipline (Feb 8 - Mar 7)

Evals, tracing, cost and latency, security (PII, prompt injection), Docker, CI, deployment. Budget: ~16 hrs per project.

| # | Sector | Project | What it proves |
| --- | --- | --- | --- |
| 09 | Fintech | [Migration Co-pilot to Production (Flagship 1, v2)](projects/m3-fintech-migration-copilot-production/README.md) ⭐ | Evals, observability, security, CI/CD |
| 10 | Health | [Patient Intake Summarizer with PHI Redaction](projects/m3-health-intake-summarizer-phi-redaction/README.md) | Privacy by design, faithfulness evals, audit trails |
| 11 | Insurance | [Claims Triage and Routing Service](projects/m3-insurance-claims-triage-router/README.md) | Classification evals, routing logic, model-vs-baseline thinking |
| 12 | Logistics | [Delivery Exception Agent](projects/m3-logistics-delivery-exception-agent/README.md) | Event-driven detection, guardrails, safe customer-facing output |

## Month 4 - Integration depth (Mar 8 - Apr 4)

MCP servers, OAuth, webhooks, queues, idempotency, real sandbox APIs, optimization. Budget: ~14 hrs per project.

| # | Sector | Project | What it proves |
| --- | --- | --- | --- |
| 13 | Fintech | [Payments MCP Server (Flagship 2)](projects/m4-fintech-payments-mcp-server/README.md) ⭐ | MCP, idempotency, webhooks, safe write actions |
| 14 | Health | [FHIR MCP Connector](projects/m4-health-fhir-mcp-connector/README.md) | Healthcare interoperability, OAuth, API design for agents |
| 15 | Insurance | [Policy Event Sync Service](projects/m4-insurance-policy-event-sync-service/README.md) | Queues, retries, idempotency, integration testing |
| 16 | Logistics | [Natural-Language Route Optimizer](projects/m4-logistics-route-optimizer-nl/README.md) | Optimization, LLM-to-config translation, validation |

## Month 5 - Cloud agents and multi-agent systems (Apr 5 - May 2)

Amazon Bedrock (doubles as AIP-C01 prep), multi-agent workflows, guardrails, audit trails. Budget: ~11 hrs per project (certification month).

| # | Sector | Project | What it proves |
| --- | --- | --- | --- |
| 17 | Fintech | [KYC Document Review Multi-Agent System](projects/m5-fintech-kyc-review-multi-agent/README.md) | Multi-agent orchestration, compliance-grade audit trails, AWS (AIP-C01 prep) |
| 18 | Health | [Prior Authorization Assistant](projects/m5-health-prior-authorization-assistant/README.md) | Agent + RAG + tools together, healthcare workflows |
| 19 | Insurance | [Underwriting Co-pilot on Bedrock](projects/m5-insurance-underwriting-copilot-bedrock/README.md) | Explainable decisions, consistency evals, responsible AI |
| 20 | Logistics | [Customs HS Code Classifier](projects/m5-logistics-customs-hs-code-classifier/README.md) | Batch AI pipelines on AWS, retrieval over regulatory data |

## Month 6 - Capstones (May 3 - Jun 13)

End-to-end systems that reuse earlier components; demo-ready, documented, load-tested. Budget: ~10-15 hrs per project (most components already built).

| # | Sector | Project | What it proves |
| --- | --- | --- | --- |
| 21 | Fintech | [Small Business Cash-Flow Forecaster and AI CFO](projects/m6-fintech-smb-cashflow-ai-cfo/README.md) | Forecasting, grounded numeric answers, multi-tenant SaaS |
| 22 | Health | [Clinical Trial Patient Matcher](projects/m6-health-clinical-trial-matcher/README.md) | Criteria reasoning, explainable matching, capstone integration |
| 23 | Insurance | [End-to-End FNOL Claims Platform](projects/m6-insurance-fnol-claims-platform/README.md) | System integration, multimodal AI, end-to-end product thinking |
| 24 | Logistics | [Logistics Control Tower](projects/m6-logistics-logistics-control-tower/README.md) | Real-time systems, text-to-SQL with guardrails, capstone integration |

⭐ = flagship project (a third flagship comes from a real-world initiative in Month 5).

## How complexity grows by sector

| Sector | Month 1 | Month 2 | Month 3 | Month 4 | Month 5 | Month 6 |
| --- | --- | --- | --- | --- | --- | --- |
| Fintech | Expense Categorizer API | Core Banking Migration Co-pilot (Flagship 1, v1) | Migration Co-pilot to Production (Flagship 1, v2) | Payments MCP Server (Flagship 2) | KYC Document Review Multi-Agent System | Small Business Cash-Flow Forecaster and AI CFO |
| Health | Medication Schedule and Refill Reminder API | Public Health Guideline Q&A with Citations | Patient Intake Summarizer with PHI Redaction | FHIR MCP Connector | Prior Authorization Assistant | Clinical Trial Patient Matcher |
| Insurance | Auto Insurance Premium Rating Engine | Policy Wording Explainer | Claims Triage and Routing Service | Policy Event Sync Service | Underwriting Co-pilot on Bedrock | End-to-End FNOL Claims Platform |
| Logistics | Shipment Tracker with Status State Machine | Freight Booking Email Agent | Delivery Exception Agent | Natural-Language Route Optimizer | Customs HS Code Classifier | Logistics Control Tower |
