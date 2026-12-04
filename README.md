# 📚 Prompt Library - Manufacturing 

>**Assessmnet 1 | Generative AI for Business**  
>Student: Troy Van Den Akker | Business Field: Business Performance Analysis  
>Model tested on: GPT-6 Luna  High  
>Last Updated: November 2026

---

## What this Library Does:

This prompt library supports workflow automation in **manufacturing**, by providing executives and stakeholders with a quick analysis of the company’s business performance.. It contains **10 documented, tested and iterated prompts** organised by the business function they support.

Each prompt entry follows the same structure:
- The exact prompt text (with placeholders)
- The workflow task it supports
- The problem it solves
- Its automation potential
- Known risks and mitigations
- Version history and test results

---

## 📂 Folder Structure

```
prompt-library/
│
├── README.md                        ← You are here (library index)
│
├── 01-Sales/
│   ├── README.md                    
│   ├── P01-Sales by Customer.md
│   └── P02-Monthly Sales Graph.md
│
├── 02-Financial/
│   ├── README.md
│   ├── P03-Monthly Sales by Product.md
│   ├── P04-Products Profit Margins.md
│   └── P05-Monthly Sales and Profit Margins Graph by Product.md
│
├── 03-Operational/
│   ├── README.md
│   ├── P06-Material Usage Actual vs Standard by Product.md
│   ├── P07-Daily Production Performance by Product.md
│   └── P08-Weekly Performance Graph by Product.md
│
└── 04-Quality/
    ├── README.md
    ├── P09-Number of Product Returns.md
    └── P10-Monthly Returns Graph.md   
```

---

## 📊 Library Summary Table

| ID | Prompt Name | Workflow | Automation Level | Risk Level | Status |
|----|-------------|----------|-----------------|------------|--------|
| P01 | Sales by Customer | Sales | Medium | High | ✅ Tested |
| P02 | Monthly Sales Graph | Sales | Very High | Low | ✅ Tested |
| P03 | Monthly Sales by Product | Financial | Medium | High | ✅ Tested |
| P04 | Products Profit Margins | Financial | Medium | High | ✅ Tested |
| P05 | Monthly Sales and Profit Margins Graph by Product | Financial | Very High | Low | ✅ Tested |
| P06 | Material Usage Actual vs Standard by Product | Operational | Medium | High| ✅ Tested |
| P07 | Daily Production Performance | Operational | Medium| Medium | ✅ Tested |
| P08 | Weekly Performance Graph by Product | Operational | Very High | Low | ✅ Tested |
| P09 | Product Returns | Quality | Very High | Medium | ✅ Tested |
| P10 | Monthly Returns Graph | Quality | Very High | Low | ✅ Tested |

**Automation levels:** Very High / High / Medium / Low  
**Risk levels:** High (always needs human review) / Medium (spot-check recommended) / Low (can automate with audit)

---

## 🔗 Prompt Chaining Map

Some prompts in this library are designed to work in sequence. The chains below show how outputs from one prompt feed the next.

```
Sales CHAIN
P01 (Sales by Customer) → P02 (Monthly Sales Graph)

Financial CHAIN  
P03 (Monthly Sales by Product) → P04 (Products Profit Margins) → P05 (Monthly Sales and Profit Margins Graph by Product)

Operational CHAIN
P06 (Material Usage Actual vs Standard by Product) → P07 (Daily Production Performance) → P08 (Weekly Performance Graph by Product)

Quality CHAIN
P09 (Number of Product Returns) → P10 (Monthly Returns Graph)

```

---

## CSV Files To Use For Each Prompt

| Step | CSV File |
|------|-----------------------|
| P01 input | sales_data.csv |
| P03 input | product_sales_sample.csv |
| P04 input | product_standard_costs_sample.csv |
| P06 input | daily_material_usage_standard_vs_actual_sample.csv |
| P07 input | daily_production_performance_actual_sample.csv |
| P09 input | product_returns_defect_reasons_sample.csv |

---

## ⚙️ Prompting Strategies Used

| Strategy | Prompts | Why chosen |
|----------|---------|------------|
| RACE framework (Role–Action–Context–Evaluation) | All | Consistent structure; comparable outputs for A/B testing |
| Grounding constraint ("using only...") | All | To prevent AI from inventing figures |
| JSON output format | P02, P05, P08, P10 | Consistent graph-ready information |
| Format limits | All | Ensures output is production-ready without heavy editing |
| Data validation/calculation checks | All | Flag missing, inconsistent or duplicated data and verify totals, percentages and margins before reporting |
| Prompt chaining | All | Outputs from one analysis feed the next prompt |

---

## 📝 Iteration Evidence

All prompt versions are saved in this repository. See individual prompt files for version histories.  
**Commit history = version log** — each commit message describes what changed and why.

| Prompt | Versions | Key improvement |
|--------|----------|-----------------|
| P01 | v1.0 → v1.2 | Added customer-level grouping and a rule to ask for the month and year instead of guessing. |
| P02 | v1.0 → v1.2 | Defined the chart and JSON structure, with filters for month, region, and sales representative. |
| P03 | v1.0 → v1.2 | Added a data-completeness check before producing the table. |
| P04 | v1.0 → v1.2 | Specified the profit-margin calculation using sales value and standard cost. |
| P05 | v1.0 → v1.1 | Added a combined chart with sales bars, a profit-margin line, and JSON for external visualisation. |
| P06 | v1.0 → v1.1 | Structured daily material and product usage tables, with variance calculations and production flags. |
| P07 | v1.0 → v1.1 | Added production variance calculations and carried material variance into the product summary. |
| P08 | v1.0 → v1.1 | Defined two line series for production and material variance, with a JSON example for the selected date. |
| P09 | v1.0 → v1.1 | Added a product return summary and a separate count of defect reasons. |
| P10 | v1.0 → v1.1 | Defined a product returns bar chart and JSON structure for comparing monthly return quantities. |