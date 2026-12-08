# 12. Delivery Exception Agent

**Sector:** Logistics · **Month 3** (Feb 8 - Mar 7) · **Level 3 of 6** · ~16 hrs per project

Watches carrier events, detects delays and address problems, and drafts customer notifications that can't be hijacked by injected text.

### MVP (definition of done)
- [ ] Exception detection on the Month 1 event stream (late, stuck, failed delivery, bad address)
- [ ] Drafted customer message per exception, reviewed against a tone and accuracy checklist
- [ ] Guardrails against prompt injection hidden in delivery notes or addresses
- [ ] Rate-limited API, Docker, CI with evals
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Suggest a recovery action (reroute, reschedule, refund) with an estimated cost

**Stack:** Python, FastAPI, Claude or OpenAI API, Redis, Docker
**Data:** Extend your Month 1 simulated event stream with exception scenarios
**Skills it proves:** Event-driven detection, guardrails, safe customer-facing output
**Builds on:** shipment-tracker-state-machine

**Rule:** synthetic or public data only. No employer or customer data, ever.
