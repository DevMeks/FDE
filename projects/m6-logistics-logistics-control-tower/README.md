# 24. Logistics Control Tower

**Sector:** Logistics · **Month 6** (May 3 - Jun 13) · **Level 6 of 6** · ~10-15 hrs per project (most components already built)

A live operations dashboard that ingests shipment events, surfaces exceptions, re-optimizes routes and answers ops questions in plain English.

### MVP (definition of done)
- [ ] Streaming ingestion of simulated events at realistic volume
- [ ] Exceptions from the Month 3 agent; re-routing through the Month 4 optimizer
- [ ] Natural-language ops queries ('which shipments to Ottawa are at risk today?') grounded in the database
- [ ] Load test and an architecture diagram in the README
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Daily ops briefing generated and emailed automatically

**Stack:** Python, Postgres, a queue, a frontend, your earlier services
**Data:** Simulated event streams
**Skills it proves:** Real-time systems, text-to-SQL with guardrails, capstone integration
**Builds on:** delivery-exception-agent, route-optimizer-nl

**Rule:** synthetic or public data only. No employer or customer data, ever.
