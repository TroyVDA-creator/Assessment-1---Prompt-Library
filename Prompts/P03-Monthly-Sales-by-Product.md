# P03 · Monthly Sales by Product

**Section:** 02 — Financial
**Workflow step:** Step 1 of 3  
**Current version:** v1.2
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text (v1.2 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
You are a Finance Manager for a Commercial Kitchen Manufacturer 

Produce a table summary of sales by product for a quick snapshot of the overall value each product provides to the organisation, for the [MONTH] in [YEAR].Use the date column to filter for the selected month. Using the CSV file product_sales_sample, group records by Product ID and sum Sales Value and Quantity Sold for the selected month. Check if data is complete. No cell should be [NULL], advise user to check data before producing table. If no month or year is selected do not analyse the data first, ask the user to select a month and year, do not make it up. Follow the instructions in this prompt only 

Include the following sections:
1. Product ID
2. Product Name 
3. Number of Items Sold
4. Sales Value

Format: Easy to Read Table format 
Length: 4 columns for titles outlined above, with one row per product
Do not include: Sales unit price, Currency Label 
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[MONTH]` | Current Month | June |
| `[YEAR]` | Current Year | 2026 |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of the Financial chain.

- **Trigger:** Sales are confirmed in the ERP 
- **Actor:** Finance Team (reviews and sends output)
- **Timing:** Within 1 hour of the Sales figures being confirmed for the month
- **Next step:** P04 (Product Profit Margins)

```
Sales confirmation → [P03 runs] → Finance team reviews
                                                         → P03 data used to form P04
```

---

## ❗ Problem Being Solved

The Finance team spend an average of **6-7 hours per month** drafting tables and reviewing data.

In a manufacturing environment, preparing this information takes one person away from supporting other departments. For one person collecting and organising the data, this equates to **~84 hours of data preparation per year** .

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Sales Unit Price or Quantity sold)
- Delays in sending (sometimes 2–4 days post-confirmation)

---

## ⚡ Automation Potential

**Level: Medium**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists in ERP|
| Human judgment needed | High — Needs to ensure that data is complete and correct before prompting |
| Integration possibility | Could trigger automatically from ERP system |
| Estimated time saving | ~71% (~7 hours → ~2 hours including review) |

**Human-in-the-loop role:** Finance Team reviews data completeness and output, checks that the placeholders are resolved correctly.

**Scaling note:** Automation saves approximately **~60 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups product transactions | High | Team review and version testing to catch errors in groupings |
| The wrong month is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Financial information creates privacy or confidentiality concerns | Low | The team needs to ensure that input data extracted from the ERP system doesn't contain any confidential information |
| Managers may rely on the table without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability |

**Overall risk rating: Medium** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 30 November 2026 
**Prompt:** `Summarise the CSV file`  
**Output:** Generic, no structure, extra data, a broad summary, too much information for a snapshot
**Observed effect:** Required complete rewrite by finance team — no time saving  
**Lesson learned:** Need role assignment, filtering, grouping, the required columns and rows, exclusions and missing data handling

---

### v1.1 — Added RACE framework 
**Date:** 30 November 2026  
**Change:** Added "Finance Manager for a Commercial Kitchen Manufacturer " role + structured section list  
**Output:** Much better structure; the finance team only needs to verify totals. 
**Observed effect:** Edit time reduced from 6-7 hours to ~2 hours  
**Lesson learned:** Produced a consistent product-level sales table suitable for the next workflow step

---

### v1.2 — Added a check ✅ Current
**Date:** 30 November 2026  
**Change:** Added a check to see if data is complete before producing a table of the data 
**Output:** Advises the user which cells are blank 
**Observed effect:** Saves time allowing AI to run through the prompt only to let user know data is missing, reducing token costs
**Lesson learned:** Saves time to have checks in place for data integrity 

---

## 📊 A/B Test Results

**Test date:** 30 November 2026  | **Evaluators:** Simulated comparison using the same test criteria.

| Criteria | v1.0 score | v1.2 score |
|----------|------------|------------|
| Readability | 1/5 | 5/5 |
| Completeness | 2/5 | 4/5 |
| Calculation Accuracy | 3/5 | 5/5 |
| Analysis readiness | 0/5  | 5/5  |
| **Overall** | **1.5/5** | **4.75/5** |

---

## 🔗 Related Prompts

- **Next in chain:** [P04-Products-Profit-Margins.md](P04-Products-Profit-Margins.md)
- **Also Uses:** [P05-Monthly-Sales-and-Profit-Margins-Graph-by-Product.md](P05-Monthly-Sales-and-Profit-Margins-Graph-by-Product.md)
- **Parent section:** [02_Financial/README.md](README.md)
