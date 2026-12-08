# 14. FHIR MCP Connector

**Sector:** Health · **Month 4** (Mar 8 - Apr 4) · **Level 4 of 6** · ~14 hrs per project

Connects an AI agent to a FHIR server so it can look up patients, conditions and observations through standard healthcare APIs.

### MVP (definition of done)
- [ ] MCP tools for Patient, Condition, Observation and MedicationRequest searches
- [ ] Pagination, error handling and response trimming so results fit in context
- [ ] Works against the public HAPI FHIR test server loaded with Synthea data
- [ ] Read-only by design, with the reasoning documented
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] SMART on FHIR OAuth flow against a sandbox

**Stack:** Python or TypeScript MCP SDK, FHIR R4
**Data:** Public HAPI FHIR test server (hapi.fhir.org) and Synthea patients
**Skills it proves:** Healthcare interoperability, OAuth, API design for agents

**Rule:** synthetic or public data only. No employer or customer data, ever.
