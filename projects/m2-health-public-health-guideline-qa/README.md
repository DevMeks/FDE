# 06. Public Health Guideline Q&A with Citations

**Sector:** Health · **Month 2** (Jan 11 - Feb 7) · **Level 2 of 6** · ~14 hrs per project

Answers questions from public health guidelines, cites the exact passage, and refuses to give personal medical advice.

### MVP (definition of done)
- [ ] Ingest 5-10 public guideline PDFs (for example CDC or WHO), chunk and embed them
- [ ] Retrieval plus answer generation that quotes and links the source passage
- [ ] Refusal behaviour for personal diagnosis questions, with a test set of 20 such prompts
- [ ] 'I don't know' when retrieval confidence is low
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Hybrid search (keyword + vector) and a comparison of answer quality

**Stack:** Python, embeddings, a vector store (Chroma or pgvector), Claude or OpenAI API
**Data:** Public guideline documents (check each source's reuse terms)
**Skills it proves:** RAG, citations, refusal and safety behaviour

**Rule:** synthetic or public data only. No employer or customer data, ever.
