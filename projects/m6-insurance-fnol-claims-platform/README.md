# 23. End-to-End FNOL Claims Platform

**Sector:** Insurance · **Month 6** (May 3 - Jun 13) · **Level 6 of 6** · ~10-15 hrs per project (most components already built)

A first-notice-of-loss platform: chat intake, photo damage triage, coverage check and routing to an adjuster dashboard.

### MVP (definition of done)
- [ ] Conversational intake that collects a complete claim
- [ ] Photo damage assessment with a vision model (severity plus visible damage list)
- [ ] Coverage check reusing the Month 2 policy explainer; routing reusing Month 3 triage
- [ ] Adjuster dashboard with the full claim file and AI reasoning
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Load test (for example Locust) and a cost-per-claim report

**Stack:** Python, FastAPI, a frontend, vision-capable model, your earlier services
**Data:** Synthetic claims and public-domain or self-taken vehicle photos
**Skills it proves:** System integration, multimodal AI, end-to-end product thinking
**Builds on:** policy-wording-explainer, claims-triage-router

**Rule:** synthetic or public data only. No employer or customer data, ever.
