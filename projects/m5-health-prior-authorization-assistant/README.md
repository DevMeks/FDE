# 18. Prior Authorization Assistant

**Sector:** Health · **Month 5** (Apr 5 - May 2) · **Level 5 of 6** · ~11 hrs per project (certification month)

Checks a treatment request against payer criteria, gathers supporting evidence from FHIR, and drafts the prior-authorization packet.

### MVP (definition of done)
- [ ] RAG over synthetic payer policy documents to find the matching criteria
- [ ] Evidence gathering through your Month 4 FHIR connector
- [ ] Criteria checklist: met / not met / missing evidence, with sources
- [ ] Drafted submission for human review; never auto-submits
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Bedrock Guardrails plus an eval set of 30 requests with known outcomes

**Stack:** Amazon Bedrock, Python, your FHIR MCP connector
**Data:** Synthetic payer policies; Synthea patients
**Skills it proves:** Agent + RAG + tools together, healthcare workflows
**Builds on:** fhir-mcp-connector

**Rule:** synthetic or public data only. No employer or customer data, ever.
