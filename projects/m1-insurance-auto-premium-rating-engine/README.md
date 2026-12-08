# 03. Auto Insurance Premium Rating Engine

**Sector:** Insurance · **Month 1** (Dec 14 - Jan 10) · **Level 1 of 6** · ~12 hrs per project

A rating engine that prices an auto policy from configurable rating tables, with every factor explained.

### MVP (definition of done)
- [ ] Rating tables (base rate, age, vehicle, territory, claims history) in YAML config
- [ ] Pure-function rating engine returning the premium plus a factor-by-factor breakdown
- [ ] Quote API with OpenAPI docs
- [ ] Property-based tests (Hypothesis) proving premiums never go negative and discounts cap correctly
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Version the rating tables and quote against an effective date

**Stack:** Python, FastAPI, Pydantic, Hypothesis
**Data:** Rating factors you define (document them as illustrative)
**Skills it proves:** Configuration-driven logic, explainability, property-based testing

**Rule:** synthetic or public data only. No employer or customer data, ever.
