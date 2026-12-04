# 📂 01 — Sales Workflow

**Business function:** Sales  
**Trigger:** Monthly Sales Reporting  
**Prompts in this section:** P01, P02  

---

## Section Purpose

These prompts automate the formatting of sales data into a clear snapshot of customer sales performance for executives and stakeholders. The process is repetitive and can take several hours, taking the sales team away from other work. This prompt chain is expected to reduce reporting time from 3–4 hours to 1 hour while improving consistency and delivery timeframes

## Chain Diagram

```
Monthly Sales Data Confirmed 
        │
        ▼
   P01 · Sales by Customer           (Day 0 — Available within an hour of sales being confirmed)
        │
        ▼
   P02 · Monthly Sales Graph         (Day 0 — Data from P01 to Produces a graph and JSON for external visualisations)
```

## Human-in-the-Loop Points

| Step | Human action required |
|------|-----------------------|
| P01 output | Sales team reviews output |
| P02 output | Sales manager confirms sales graph matches expected outcome |

## CSV Files Needed

| Step | CSV File |
|------|-----------------------|
| P01 input | sales_data.csv |



## Prompts 

| File | Prompt | Status |
|------|--------|--------|
| [P01-Sales-by-Customer.md](P01-Sales-by-Customer.md) | Sales by Customer | ✅ Tested — v1.2 |
| [P02-Monthly-Sales-Graph.md](P02-Monthly-Sales-Graph.md) | Monthly Sales Graph | ✅ Tested — v1.2 |