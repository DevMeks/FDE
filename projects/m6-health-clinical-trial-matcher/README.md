# 22. Clinical Trial Patient Matcher

**Sector:** Health · **Month 6** (May 3 - Jun 13) · **Level 6 of 6** · ~10-15 hrs per project (most components already built)

Matches synthetic patients to real recruiting trials by reading eligibility criteria and explaining every match and miss.

### MVP (definition of done)
- [ ] Pull recruiting trials from the public ClinicalTrials.gov API
- [ ] Parse inclusion and exclusion criteria into structured checks
- [ ] Match against patients through your FHIR connector; explain each criterion met or failed
- [ ] Labelled evaluation set of 40 patient-trial pairs
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Ranking that weighs distance to trial site and trial phase

**Stack:** Python, ClinicalTrials.gov API, your FHIR MCP connector, Claude or Bedrock
**Data:** ClinicalTrials.gov (public); Synthea patients
**Skills it proves:** Criteria reasoning, explainable matching, capstone integration
**Builds on:** fhir-mcp-connector

**Rule:** synthetic or public data only. No employer or customer data, ever.
