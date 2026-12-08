# 02. Medication Schedule and Refill Reminder API

**Sector:** Health · **Month 1** (Dec 14 - Jan 10) · **Level 1 of 6** · ~12 hrs per project

A service that turns prescriptions into a timezone-aware dosing schedule and flags refills before they run out.

### MVP (definition of done)
- [ ] Data model for patients, prescriptions (dose, frequency, quantity) and doses taken
- [ ] Schedule generator that handles 'twice daily', 'every 8 hours', and timezone changes
- [ ] Refill-due calculation and an endpoint listing upcoming refills
- [ ] Validation that rejects impossible schedules, with tests
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Webhook or email notification when a refill is due

**Stack:** Python, FastAPI, SQLAlchemy, pytest
**Data:** Synthetic patients only - no real health data
**Skills it proves:** Data modeling, date/time edge cases, validation

**Rule:** synthetic or public data only. No employer or customer data, ever.
