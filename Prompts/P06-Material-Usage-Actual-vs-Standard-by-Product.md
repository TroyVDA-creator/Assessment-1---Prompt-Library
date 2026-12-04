# P06 · Material Usage Actual vs Standard by Product

**Section:** 03 — Operational 
**Workflow step:** Step 1 of 3  
**Current version:** v1.1
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text (v1.1 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
You are an Operations Manager for a Commercial Kitchen Manufacturer 

Produce a table summary of daily production usage for a quick snapshot of how much material each product uses above or below the standard within the organisation, [DATE]. Using the CSV file material_usage_standard_vs_actual_sample, group records by Material ID and sum Standard Quantity Allowed and Actual Quantity Used for the selected date. Calculate the Variance as Actual - Standard. Check if data is complete. o cell should be [NULL]. If any cell is [NULL], advise the user to check the data before producing either table. If no date is selected, do not analyse the data first, ask the user to select a date DD/MM/YY, do not make it up. Follow the instructions in this prompt only.

Include the following sections:
1. Material ID
2. Material Name 
3. Standard Usage 
4. Actual Usage
5. Variance

Expected output for Table 1 named "Material Usage Variance"
Format: Easy to Read Table format, Date format DD/MM/YY
Length: 5 columns for titles outlined above, with one row per Material
Do not include:  Product ID, Product Name, Unit of measure, Units Produced, Standard Usage per Unit, do not add additional information 

In a second table, add all materials together into a standard and actual column, calculate percentage variance as (Actual-Standard)/ Standard*100. This is to help determine which product is using more materials.

Include the following sections:
1. Product ID
2. Product Name 
3. Standard Usage
4. Actual Usage 
5. Percentage Variance

Expected output for Table 2 named "Product Material Variance"
Format: Easy to Read Table format 
Length: 5 columns for titles outlined above,

Do not explain what you did or did not do. Show only the two tables and Check Production as outlined If a product-material usage variance is greater than 5% or less than −5%, flag it as: “Check Production: [Product] for [Material].”
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[DATE]` | Production Date | 29/11/26 |


---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of the Operational chain.

- **Trigger:** Production confirmed in the ERP 
- **Actor:** Production Team (reviews and sends output)
- **Timing:** Within 1 hour of the Production figures being confirmed for the day
- **Next step:** P07 (Daily Production Performance)

```
Production confirmation → [P06 runs] → Production team reviews
                                                         → P06 data used to form P07 
```

---

## ❗ Problem Being Solved

The Production team spend an average of **8 hours per day** drafting tables and reviewing data.

In a manufacturing environment, time spent drafting this information takes 1 person away from production issues and performing daily tasks. For a single person collecting and organising data, this amounts to **~2,920 hours of data preparation per year**.

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Standard and Actual usage)
- Delays in sending (sometimes 1–2 days post-confirmation)
- Delay in using information to make production changes

---

## ⚡ Automation Potential

**Level: Medium**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists in ERP|
| Human judgment needed | Medium — review only |
| Integration possibility | Could trigger automatically from ERP system |
| Estimated time saving | ~87.5% (8 hours → ~1 Hour including review) |

**Human-in-the-loop role:** Operations Team reviews output, checks that the placeholders are resolved correctly.

**Scaling note:** Automation saves approximately **~2,555 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups production dates | Medium | Team review and version testing to catch grouping issues |
| The wrong date is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Managers may rely on the table without checking the source data | Medium | Production team checks both tables against the source data before using them to make decisions |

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
**Observed effect:** Edit time reduced from 8 hours to ~1 Hour  
**Lesson learned:** Produced a consistent material variance table suitable for next workflow step

---

### v1.2 — Changed Expected output - superseded
**Date:** 30 November 2026  
**Change:** Added Rule to produce an HTML table so the values can be highlighted 
**Output:** The values are highlighted if they are less than or greater than 10% 
**Observed effect:** It helps AI to be able to highlight text within a table 
**Lesson learned:** To be more precise in setting rules for AI, found out that AI can't highlight unless it produces an external file like a csv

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

- **Next in chain:** [P07-Daily-Production-Performance-by-Product.md](P07-Daily-Production-Performance-by-Product.md)
- **Also Uses:** [P08-Daily-Performance-Graph-by-Product.md](P08-Weekly-Performance-Graph-by-Product.md)
- **Parent section:** [03_Operational/README.md](README.md)
