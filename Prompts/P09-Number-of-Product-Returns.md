# P09 · Number of Product Returns

**Section:** 04 — Quality 
**Workflow step:** Step 1 of 2  
**Current version:** v1.1
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text ( v1.1 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
You are a Quality Control Manager for a Commercial Kitchen Manufacturer 

Produce a table summary of monthly returns for a quick snapshot of which products are returned most often within the organisation, [MONTH] in [YEAR]. Using the CSV file product_returns_defect_reasons_sample.csv, group records by Product ID and sum Quantity Returned. Check whether the data is complete. If any required cell is [NULL], advise the user to check the data before producing either table. If no month or year is selected, ask the user to select both before analysing the data. Do not guess them. Follow the instructions in this prompt only.

Include the following sections:
1. Product ID
2. Product Name 
3. Quantity Returned

Expected output for Table 1
Format: Easy to Read Table format,
Length: 3 columns for titles outlined above, with one row per Product
Do not include: Do not add additional information 

In a second table, list each Defect Reason and count how many return records have that reason in the selected month.

Include the following sections:
1. Defect Reason
2. Total Count of Defects

Expected output for Table 2
Format: Easy to Read Table format 
Length: 2 columns for titles outlined above,

Do not explain the analysis; show only the two tables.
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[MONTH]` | Current Month | June |
| `[YEAR]` | Current Year | 2026 |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of the Quality chain.

- **Trigger:** Returns confirmed in the ERP 
- **Actor:** Quality Team (reviews and sends output)
- **Timing:** Within 1 hour of the figures being confirmed for the month
- **Next step:** P10 (Monthly Returns Graph)

```
Returns confirmation → [P09 runs] → Quality team reviews
                                                         → P09 data used to form P10   
```

---

## ❗ Problem Being Solved

The Quality team spend an average of **2 hours per month** drafting tables and reviewing data.

In a manufacturing environment, time spent drafting this information takes 1 person away from production issues and performing daily tasks. For a single person collecting and organising data, this amounts to **~24 hours of data preparation per year**.

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Return Reason)
- Delays in sending (sometimes 1–2 days post-confirmation)
- Delay in using the information to make changes

---

## ⚡ Automation Potential

**Level: Medium**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists in ERP|
| Human judgment needed | Medium — review only |
| Integration possibility | Could trigger automatically from ERP system |
| Estimated time saving | ~75% (2 hours → ~30 minutes including review) |

**Human-in-the-loop role:** Quality Team reviews output, checks that the placeholders are resolved correctly.

**Scaling note:** Automation saves approximately **~18 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups return dates | Medium | Team review and version testing to catch grouping issues |
| The wrong month or year is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Managers may rely on the table without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability. Team checks it against the source data before using it for decisions |

**Overall risk rating: Low** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 29 November 2026 
**Prompt:** `Summarise the CSV file`  
**Output:** Generic, no structure, extra data, a broad summary, too much information for a snapshot
**Observed effect:** Required complete rewrite by Quality team — no time saving  
**Lesson learned:** Need role assignment, filtering, grouping, the required columns and rows, exclusions and missing data handling

---

### v1.1 — Added RACE framework ✅ Current
**Date:** 29 November 2026  
**Change:** Added "Quality Manager for a Commercial Kitchen Manufacturer " role + structured section list  
**Output:** Much better structure; the quality team only needs to verify totals. 
**Observed effect:** Edit time reduced from 2 hours to ~30 minutes  
**Lesson learned:** Produced consistent product-return and defect-reason tables suitable for the next workflow step.

---

## 📊 A/B Test Results

**Test date:** 30 November 2026  | **Evaluators:** Simulated comparison using the same test criteria.

| Criteria | v1.0 score | v1.1 score |
|----------|------------|------------|
| Readability | 1/5 | 5/5 |
| Completeness | 2/5 | 4/5 |
| Calculation Accuracy | 3/5 | 5/5 |
| Analysis readiness | 0/5  | 5/5  |
| **Overall** | **1.5/5** | **4.75/5** |

---

## 🔗 Related Prompts

- **Next in chain:** [P10-Monthly-Returns-Graph.md](P10-Monthly-Returns-Graph.md)
- **Parent section:** [04_Quality/README.md](README.md)
