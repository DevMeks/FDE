# 10. Patient Intake Summarizer with PHI Redaction

**Sector:** Health · **Month 3** (Feb 8 - Mar 7) · **Level 3 of 6** · ~16 hrs per project

Summarizes synthetic patient intake forms for a clinician after stripping personal health identifiers, and proves both with evals.

### MVP (definition of done)
- [ ] PHI detection and redaction (names, dates, IDs, addresses) before any model call
- [ ] Clinician summary in a fixed structure (complaint, history, medications, flags)
- [ ] Two evals: redaction recall (did anything leak?) and summary faithfulness (anything invented?)
- [ ] Audit log of what was redacted, without storing the original values
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Run the redaction step with a local model so raw text never leaves the machine

**Stack:** Python, Presidio or similar, Claude or OpenAI API, pytest-based eval harness
**Data:** Synthea synthetic patients (synthetichealth.github.io) rendered as intake forms
**Skills it proves:** Privacy by design, faithfulness evals, audit trails

**Rule:** synthetic or public data only. No employer or customer data, ever.
