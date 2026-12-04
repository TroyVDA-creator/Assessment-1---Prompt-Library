# 📂 03 — Operational Workflow

**Business function:** Operations  
**Trigger:** Daily Production Performance  
**Prompts in this section:** P06, P07, P08

---

## Section Purpose

These prompts automate the process of formatting data in a meaningful way, enabling stakeholders and executives to see a quick snapshot of the organisation’s operational performance. This process can take hours and is repetitive, with stakeholders and executives asking the team day after day to provide this information. This takes staff away from other tasks. This prompt chain will reduce the time production reporting staff spend on this work from 6–8 hours to 1 hour and shorten the 8–24-hour lag between production confirmation and reporting. It will also improve consistency and delivery timeframes, enabling decisions to be made in a timely manner.

## Chain Diagram

```
Daily Production Data Confirmed and Standards in ERP 
        │
        ▼
   P06 · Material Usage Actual vs Standard by Product                   (Day 0 — Available within an hour of production being confirmed)
        │
        ▼
   P07 · Daily Production Performance by Product                        (Day 0 — Able to use P06 to work out production performance)
        │
        ▼
   P08 · Daily Performance Graph by Product                             (Day 0 — Data from P07 to Produces a graph and JSON for external visualisations)
```

## Human-in-the-Loop Points

| Step | Human action required |
|------|-----------------------|
| P06 output | Production team reviews output |
| P07 output | Production manager reviews output |
| P08 output | Production manager checks the graph against the source data |

## CSV Files Needed

| Step | CSV File |
|------|-----------------------|
| P06 input | daily_material_usage_standard_vs_actual_sample.csv |
| P07 input | daily_production_performance_actual_sample.csv |

## Prompts 

| File | Prompt | Status |
|------|--------|--------|
| [P06-Material-Usage-Actual-vs-Standard-by-Product.md](P06-Material-Usage-Actual-vs-Standard-by-Product.md) | Material Usage Actual vs Standard by Product  | ✅ Tested — v1.1 |
| [P07-Daily-Production-Performance-by-Product.md](P07-Daily-Production-Performance-by-Product.md) | Daily Production Performance by Product | ✅ Tested — v1.1 |
| [P08-Daily-Performance-Graph-by-Product.md](P08-Daily-Performance-Graph-by-Product.md) | Daily Performance Graph by Product | ✅ Tested — v1.1 |