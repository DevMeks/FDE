# 13. Payments MCP Server (Flagship 2)

> **Flagship project** - one of the three showcase pieces in this portfolio.

**Sector:** Fintech · **Month 4** (Mar 8 - Apr 4) · **Level 4 of 6** · ~14 hrs per project

An open-source MCP server that lets an AI agent create invoices, issue refunds and check payment status safely in Stripe test mode.

### MVP (definition of done)
- [ ] MCP tools: create customer, create invoice, refund, payment status
- [ ] Idempotency keys on every write and a confirmation step before refunds
- [ ] Webhook receiver that verifies signatures and updates local state
- [ ] Tests against Stripe test mode, docs, and a published package
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Add a second provider behind the same tool interface

**Stack:** Python or TypeScript MCP SDK, Stripe test mode, webhooks
**Data:** Stripe test mode (no real money)
**Skills it proves:** MCP, idempotency, webhooks, safe write actions

**Rule:** synthetic or public data only. No employer or customer data, ever.
