# 21. Small Business Cash-Flow Forecaster and AI CFO

**Sector:** Fintech · **Month 6** (May 3 - Jun 13) · **Level 6 of 6** · ~10-15 hrs per project (most components already built)

Forecasts a small business's cash flow, runs what-if scenarios, and answers questions about the numbers - multi-tenant and demo-ready.

### MVP (definition of done)
- [ ] Transaction ingestion (reuse the Month 1 categorizer and Month 4 payments server)
- [ ] 13-week cash-flow forecast with a statistical model and confidence bands
- [ ] Scenario agent: 'what if our biggest client pays 30 days late?'
- [ ] Multi-tenant auth, dashboard, demo video
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Evals that check every number the agent quotes against the database

**Stack:** Python, statsmodels or Prophet, FastAPI, a frontend, Postgres
**Data:** Synthetic business transactions
**Skills it proves:** Forecasting, grounded numeric answers, multi-tenant SaaS
**Builds on:** expense-categorizer-api, payments-mcp-server

**Rule:** synthetic or public data only. No employer or customer data, ever.
