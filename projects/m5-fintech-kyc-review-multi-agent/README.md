# 17. KYC Document Review Multi-Agent System

**Sector:** Fintech · **Month 5** (Apr 5 - May 2) · **Level 5 of 6** · ~11 hrs per project (certification month)

A multi-agent workflow on Amazon Bedrock that extracts identity details, screens them against the public sanctions list, scores risk and hands edge cases to a human.

### MVP (definition of done)
- [ ] Extraction agent for synthetic ID documents and proof of address
- [ ] Sanctions screening tool against the public OFAC SDN list with fuzzy name matching
- [ ] Risk-scoring agent with written reasons; human review queue for medium and high risk
- [ ] Complete audit trail of every agent decision
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Bedrock Guardrails for PII and a cost report per case

**Stack:** Amazon Bedrock (Agents or AgentCore), Python, S3, DynamoDB
**Data:** Synthetic ID documents; public OFAC SDN list
**Skills it proves:** Multi-agent orchestration, compliance-grade audit trails, AWS (AIP-C01 prep)

**Rule:** synthetic or public data only. No employer or customer data, ever.
