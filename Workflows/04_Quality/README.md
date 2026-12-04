# 📂 04 — Quality Workflow

**Business function:** Quality Control  
**Trigger:** Monthly Quality Returns  
**Prompts in this section:** P09, P10

---

## Section Purpose

These prompts automate the formatting of data into a meaningful format, enabling stakeholders and executives to see a quick snapshot of the number of product returns and which products are returned most often. This process can take hours and is repetitive, with stakeholders and executives asking the team month after month to provide this information. This takes staff away from other tasks. This prompt chain will reduce the time quality reporting staff spend on this work from 2 hours to 15–30 minutes, while improving consistency and delivery timeframes and helping the organisation monitor future production runs for products with frequent returns.

## Chain Diagram

```
Monthly Quality Returns Data Confirmed
        │
        ▼
   P09 · Number of Product Returns                         (Day 0 — Available within 15-30 minutes of data being confirmed)
        │
        ▼
   P10 · Monthly Returns Graph                             (Day 0 —  Data from P09 to Produces a graph and JSON for external visualisations)

```

## Human-in-the-Loop Points

| Step | Human action required |
|------|-----------------------|
| P09 output | Quality team reviews output |
| P10 output | Quality manager checks the graph against the source data |

## CSV Files Needed

| Step | CSV File |
|------|-----------------------|
| P09 input | product_returns_defect_reasons_sample.csv |

## Prompts 

| File | Prompt | Status |
|------|--------|--------|
| [P09-Number-of-Product-Returns.md](P09-Number-of-Product-Returns.md) | Number of Product Returns | ✅ Tested — v1.1 |
| [P10-Monthly-Returns-Graph.md](P10-Monthly-Returns-Graph.md) | Monthly Returns Graph | ✅ Tested — v1.1 |