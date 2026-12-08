# 07. Policy Wording Explainer

**Sector:** Insurance · **Month 2** (Jan 11 - Feb 7) · **Level 2 of 6** · ~14 hrs per project

Ask 'am I covered for X?' against a policy document and get an answer tied to the exact clause, including exclusions.

### MVP (definition of done)
- [ ] Parse a sample home or auto policy PDF into sections and clauses
- [ ] RAG that retrieves coverage, exclusion and condition clauses together
- [ ] Answer format: covered / not covered / depends, plus the clause references
- [ ] Test set of 25 coverage questions with expected answers
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Compare two policies side by side for the same question

**Stack:** Python, PDF parsing, vector store, Claude or OpenAI API
**Data:** Publicly available sample policy wordings
**Skills it proves:** Document structure, retrieval over legal text, answer grounding

**Rule:** synthetic or public data only. No employer or customer data, ever.
