# 08. Freight Booking Email Agent

**Sector:** Logistics · **Month 2** (Jan 11 - Feb 7) · **Level 2 of 6** · ~14 hrs per project

Reads messy freight request emails, extracts a booking, looks up rates with tool calls, and asks for whatever is missing.

### MVP (definition of done)
- [ ] Extract origin, destination, dates, weight, dimensions and commodity as structured output
- [ ] Tool calls to a mock rate API and a mock capacity API
- [ ] Drafts a clarifying reply when required fields are missing
- [ ] 20 sample emails (clean, messy, multilingual, missing data) with expected bookings
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Handle email threads where details change across replies

**Stack:** Python, Claude or OpenAI tool use, FastAPI mock services
**Data:** Synthetic emails you write or generate
**Skills it proves:** Tool use, agent loops, clarifying-question design

**Rule:** synthetic or public data only. No employer or customer data, ever.
