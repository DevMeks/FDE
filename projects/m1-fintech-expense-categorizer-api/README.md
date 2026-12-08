# 01. Expense Categorizer API

**Sector:** Fintech · **Month 1** (Dec 14 - Jan 10) · **Level 1 of 6** · ~12 hrs per project

Import a bank-statement CSV, categorize every transaction with rules, and serve monthly summaries over a REST API.

### MVP (definition of done)
- [ ] CSV importer that handles two different bank export formats
- [ ] Rules engine (merchant keywords, amount ranges) stored in SQLite
- [ ] FastAPI endpoints: upload, list transactions, monthly summary by category
- [ ] pytest suite with 15+ tests, including malformed CSV rows
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] LLM fallback that suggests a category for unmatched transactions, with a confidence score

**Stack:** Python, FastAPI, SQLite, pytest
**Data:** Synthetic statements you generate with Faker
**Skills it proves:** REST design, SQL, parsing messy input, testing

**Rule:** synthetic or public data only. No employer or customer data, ever.
