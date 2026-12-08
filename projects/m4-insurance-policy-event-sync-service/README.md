# 15. Policy Event Sync Service

**Sector:** Insurance · **Month 4** (Mar 8 - Apr 4) · **Level 4 of 6** · ~14 hrs per project

An event-driven service that receives policy changes by webhook and syncs them to a CRM reliably - retries, dead letters and all.

### MVP (definition of done)
- [ ] Webhook endpoint that validates and enqueues policy events (new, endorsement, cancellation)
- [ ] Worker that syncs to a CRM sandbox (for example a HubSpot developer test account)
- [ ] Retries with backoff, dead-letter queue, idempotent processing
- [ ] Replay tool and an integration test that kills the worker mid-run
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] LLM summary of each policy change written to the CRM timeline

**Stack:** Python, FastAPI, Redis or SQS, CRM sandbox API
**Data:** Synthetic policy events
**Skills it proves:** Queues, retries, idempotency, integration testing

**Rule:** synthetic or public data only. No employer or customer data, ever.
