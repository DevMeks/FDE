# 09. Migration Co-pilot to Production (Flagship 1, v2)

> **Flagship project** - one of the three showcase pieces in this portfolio.

**Sector:** Fintech · **Month 3** (Feb 8 - Mar 7) · **Level 3 of 6** · ~16 hrs per project

Takes the Month 2 co-pilot from demo to production grade: measured, traced, secured and deployed.

### MVP (definition of done)
- [ ] Eval set of 50 labelled mapping cases with automated scoring; track the score over 5+ iterations
- [ ] Tracing of every model call (Langfuse or similar) with cost and latency per run
- [ ] Prompt-injection tests (malicious column names and cell values)
- [ ] Docker image, CI running tests and evals on every push, public deployment
- [ ] Write-up: 'How I took an AI agent from demo to production grade'
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Model comparison table: accuracy versus cost across two or three models

**Stack:** Previous stack plus Langfuse, Docker, GitHub Actions, one cloud host
**Data:** Your Month 2 synthetic exports plus new edge cases
**Skills it proves:** Evals, observability, security, CI/CD
**Builds on:** core-banking-migration-copilot

**Rule:** synthetic or public data only. No employer or customer data, ever.
