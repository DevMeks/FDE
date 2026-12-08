# 11. Claims Triage and Routing Service

**Sector:** Insurance · **Month 3** (Feb 8 - Mar 7) · **Level 3 of 6** · ~16 hrs per project

Classifies first-notice-of-loss descriptions by line of business, severity and fraud indicators, then routes them - with a confusion matrix to prove it works.

### MVP (definition of done)
- [ ] Classifier returning line of business, severity (1-5), fraud flags and a reason
- [ ] Labelled set of 100 synthetic claims; precision, recall and confusion matrix per class
- [ ] Routing rules that send claims to queues, with an override path for adjusters
- [ ] Cost and latency dashboard; deployed behind an authenticated API
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Compare the LLM against a small classic ML baseline (scikit-learn) on the same set

**Stack:** Python, FastAPI, Claude or OpenAI API, scikit-learn, Docker
**Data:** Synthetic claim narratives you generate and label
**Skills it proves:** Classification evals, routing logic, model-vs-baseline thinking

**Rule:** synthetic or public data only. No employer or customer data, ever.
