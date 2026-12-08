# 04. Shipment Tracker with Status State Machine

**Sector:** Logistics · **Month 1** (Dec 14 - Jan 10) · **Level 1 of 6** · ~12 hrs per project

Ingest carrier tracking events, move each shipment through a strict status state machine, and estimate arrival.

### MVP (definition of done)
- [ ] State machine (created, picked up, in transit, out for delivery, delivered, exception) that rejects invalid jumps
- [ ] Event ingestion endpoint that is idempotent on duplicate events
- [ ] ETA estimate from distance (haversine) and average speed per mode
- [ ] Tests for out-of-order and duplicate events
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Simple web page showing a shipment's timeline

**Stack:** Python or TypeScript, FastAPI or Express, SQLite, pytest/Jest
**Data:** Simulated event stream you generate
**Skills it proves:** State machines, idempotency, event ordering

**Rule:** synthetic or public data only. No employer or customer data, ever.
