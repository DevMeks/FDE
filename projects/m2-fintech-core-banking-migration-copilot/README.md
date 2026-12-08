# 05. Core Banking Migration Co-pilot (Flagship 1, v1)

> **Flagship project** - one of the three showcase pieces in this portfolio.

**Sector:** Fintech · **Month 2** (Jan 11 - Feb 7) · **Level 2 of 6** · ~14 hrs per project

Maps a messy legacy core-banking export onto a target schema, proposes transformations, and waits for human approval - the implementation co-pilot from your plan.

### MVP (definition of done)
- [ ] Upload a legacy CSV export; the agent profiles columns (types, nulls, sample values)
- [ ] LLM proposes field mappings and transformations as validated structured output (Pydantic)
- [ ] Confidence score per mapping; low-confidence fields flagged for review
- [ ] Streamlit review screen: approve, edit or reject each mapping, then export the transformed file
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Learns from approved mappings and reuses them on the next file

**Stack:** Python, Claude or OpenAI API, Pydantic, pandas, Streamlit
**Data:** Synthetic legacy exports with deliberately inconsistent column names and formats
**Skills it proves:** Structured outputs, human-in-the-loop design, data profiling

**Rule:** synthetic or public data only. No employer or customer data, ever.
