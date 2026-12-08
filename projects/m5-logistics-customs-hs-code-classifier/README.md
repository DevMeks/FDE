# 20. Customs HS Code Classifier

**Sector:** Logistics · **Month 5** (Apr 5 - May 2) · **Level 5 of 6** · ~11 hrs per project (certification month)

Suggests tariff (HS) codes for commercial invoice lines with RAG over the public tariff schedule, at batch scale on AWS.

### MVP (definition of done)
- [ ] RAG over the public US Harmonized Tariff Schedule (hts.usitc.gov) or the Canadian customs tariff
- [ ] Top-3 code suggestions per line item with reasoning and confidence
- [ ] Batch pipeline: upload invoice, queue lines (SQS), process (Lambda), collect results
- [ ] Labelled set of 50 products with known codes to measure accuracy
- [ ] README opens with the problem, the result and one number, then the architecture
- [ ] Code pushed to its own public repo (link it below)

### Stretch
- [ ] Human review screen that feeds corrections back as few-shot examples

**Stack:** AWS Lambda, SQS, S3, Amazon Bedrock, Python
**Data:** Public tariff schedule; synthetic commercial invoices
**Skills it proves:** Batch AI pipelines on AWS, retrieval over regulatory data

**Rule:** synthetic or public data only. No employer or customer data, ever.
