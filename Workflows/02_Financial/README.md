# 📂 02 — Financial Workflow

**Business function:** Finance  
**Trigger:** Monthly Financial Performance  
**Prompts in this section:** P03, P04, P05  

---

## Section Purpose

These prompts automate the process of formatting data in a meaningful way, enabling stakeholders and executives to see a quick snapshot of product sales and financial performance within the organisation. This process can take hours and is repetitive, with stakeholders and executives asking the team month after month to provide this information. This takes staff away from other tasks. This prompt chain will reduce the time sales reporting staff spend on this work from 6–8 hours to 2 hours, while improving consistency and delivery timeframes.

## Chain Diagram

```
Monthly Sales Data Confirmed and Standard Cost in ERP 
        │
        ▼
   P03 · Monthly Sales by Product                                   (Day 0 — Available within 2 hours of sales being confirmed)
        │
        ▼
   P04 · Products Profit Margins                                    (Day 0 — Able to use P03 to work out profit margins)
        │
        ▼
   P05 · Monthly Sales and Profit Margins Graph by Product          (Day 0 — Data from P04 to Produces a graph and JSON for external visualisations)
```

## Human-in-the-Loop Points

| Step | Human action required |
|------|-----------------------|
| P03 output | Finance team reviews output |
| P04 output | Finance team reviews output |
| P05 output | Finance manager checks the graph against the source data |

## CSV Files Needed

| Step | CSV File |
|------|-----------------------|
| P03 input | product_sales_sample.csv |
| P04 input | product_standard_costs_sample.csv |

## Prompts 

| File | Prompt | Status |
|------|--------|--------|
| [P03-Monthly-Sales-by-Product.md](P03-Monthly-Sales-by-Product.md) | Monthly Sales by Product | ✅ Tested — v1.2 |
| [P04-Products-Profit-Margins.md](P04-Products-Profit-Margins.md) | Products Profit Margins | ✅ Tested — v1.2 |
| [P05-Monthly-Sales-and-Profit-Margins-Graph-by-Product.md](P05-Monthly-Sales-and-Profit-Margins-Graph-by-Product.md) | Monthly Sales and Profit Margins Graph by Product| ✅ Tested — v1.1 |