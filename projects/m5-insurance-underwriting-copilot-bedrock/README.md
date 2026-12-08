# 19. Underwriting Co-pilot on Bedrock

**Sector:** Insurance · **Month 5** (Apr 5 - May 2) · **Level 5 of 6** · ~11 hrs per project (certification month)

Pulls applicant data from mocked third-party sources, applies underwriting guidelines via RAG, and produces a referral with reasons an underwriter can trust.

### MVP (definition of done)
- [ ] Mock third-party data APIs (property data, claims history, credit-style score)
- [ ] Guideline RAG that cites the rule behind each recommendation
- [ ] Recommendation: accept, refer or decline, with reasons and missing information
- [ ] Consistency eval: the same applicant gets the same decision across 10 runs
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Fairness check: confirm protected attributes never reach the model

**Stack:** Amazon Bedrock Knowledge Bases and Agents, Python, Lambda
**Data:** Synthetic applicants and illustrative underwriting guidelines
**Skills it proves:** Explainable decisions, consistency evals, responsible AI
**Builds on:** auto-premium-rating-engine

**Rule:** synthetic or public data only. No employer or customer data, ever.
