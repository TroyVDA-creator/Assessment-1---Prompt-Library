# P07 · Daily Production Performance by Product

**Section:** 03 — Operational 
**Workflow step:** Step 2 of 3  
**Current version:** v1.1
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text ( v1.1 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
Using the same role as in the previous prompt, produce a table summarising daily production performance against standard. Use the same [DATE] selected in the previous prompt. Using the CSV file daily_production_performance_actual_sample, group records by Product ID and sum Planned Units and Actual Units Produced for the selected date. Calculate Production Variance as ((Actual Units Produced - Planned Units) / Planned Units) × 100, and display it as a percentage. Check whether the data is complete. If any required cell is [NULL], advise the user to check the data before producing the table. Follow the instructions in this prompt only.

Use the sum of Planned Units for Standard Output and the sum of Actual Units Produced for Actual Output. Add a Material Variance column using each product’s Percentage Variance from the previous prompt.

Include the following sections:
1. Product ID
2. Product Name 
3. Standard Output
4. Actual Output
5. Production Variance
6. Material Variance

Format: Easy to Read Table format, Date format DD/MM/YY
Length: 6 columns for titles outlined above, with one row per Product
Do not include:  Good Units, Rejected Units, or Downtime. Do not add other information.
```

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the Operational chain.

- **Trigger:** Production confirmed in the ERP 
- **Actor:** Production Team (reviews and sends output)
- **Timing:** Within 1 hour of the Production figures being confirmed for the day
- **Next step:** P08 (Daily Performance Graph by Product)

```
Production confirmation → [P07 runs] → Production team reviews
                                                                → P07 data used to form P08 
```

---

## ❗ Problem Being Solved

The Production team spend an average of **2-3 hours per day** drafting tables and reviewing data.

In a manufacturing environment, time spent drafting this information takes 1 person away from production issues and performing daily tasks. For a single person collecting and organising data, this amounts to **~1,095 hours of data preparation per year** .

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Planned and Actual outputs)  
- Delay in using information to make production changes
- Delays in sending (sometimes 1–2 days post-confirmation)

---

## ⚡ Automation Potential

**Level: Medium**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists in ERP|
| Human judgment needed | Medium — review only |
| Integration possibility | Could trigger automatically from ERP system |
| Estimated time saving | ~83.3% (3 hours → ~30 minutes including review) |

**Human-in-the-loop role:** Operations Team reviews output against the source data.

**Scaling note:** Automation saves approximately **~912.5 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups production dates | Medium | Team review and version testing to catch grouping errors. |
| The wrong date is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Managers may rely on the table without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability. Team checks it against the source data before using it for decisions |

**Overall risk rating: Medium** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 29 November 2026 
**Prompt:** `Summarise the CSV file`  
**Output:** Generic, no structure, extra data, a broad summary, too much information for a snapshot
**Observed effect:** Required complete rewrite by Operations team — no time saving  
**Lesson learned:** Need role assignment, filtering, grouping, the required columns and rows, exclusions and missing data handling

---

### v1.1 — Added RACE framework ✅ Current
**Date:** 29 November 2026  
**Change:** Added "Operations Manager for a Commercial Kitchen Manufacturer " role + structured section list  
**Output:** Much better structure; the operations team only needs to verify totals. 
**Observed effect:** Edit time reduced from 3 hours to ~30 minutes  
**Lesson learned:** Produced a consistent product-level production performance table suitable for next workflow step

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

- **Next in chain:** [P08-Daily-Performance-Graph-by-Product.md](P08-Daily-Performance-Graph-by-Product.md)
- **Parent section:** [03_Operational/README.md](README.md)
