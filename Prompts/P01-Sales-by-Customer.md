# P01 · Sales by Customer

**Section:** 01 — Sales  
**Workflow step:** Step 1 of 2  
**Current version:** v1.2
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text (v1.2 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
You are a Sales Manager for a Commercial Kitchen Manufacturer 

Produce a summary of sales by customers to provide a quick snapshot of each customer’s overall value to the organisation for the [MONTH] in [YEAR], Use the date column to filter for the selected month. Using the CSV file sales_data.csv, group records by Customer ID and sum Sales Value for the selected month.  Do not invent data. Use ‘Null’ when data is missing from a column. If no month or year is selected do not analyse the data first. Ask the user to select a month and year, do not make it up. follow the instructions in this prompt only 

Include the following sections:
1. Customer ID
2. Customer Name 
3. Sales Value
4. Region 
5. Sales Representative 

Format: Easy to Read Table format 
Length: 5 columns for titles outlined above, with one row per customer 
Do not include: Customer addresses, payment details, a summary of the top performing customers, Currency Label  
```

**Placeholders to fill:**

| Placeholder | Source | Example |
|-------------|--------|---------|
| `[MONTH]` | Current Month | June |
| `[YEAR]` | Current Year | 2026 |

---

## 🏢 Intended Workflow or Task

This prompt is **Step 1** of the Sales chain.

- **Trigger:** Sales are confirmed in the ERP 
- **Actor:** Sales Team (reviews and sends output)
- **Timing:** Within 1 hour of the Sales figures being confirmed for the month
- **Next step:** P02 (Monthly Sales Graph)

```
Sales confirmation → [P01 runs] → Sales team reviews
                                                         → P01 data used to form P02 
                                                         → P02 is sent to key stakeholders and executives
```

---

## ❗ Problem Being Solved

The Sales team spend an average of **3-4 hours per month** drafting tables and reviewing data.

In a manufacturing environment time spent drafting this information takes 1 person away from supporting customers per month, for a single person per month collecting and organising data equates to **~48 hours of data preparation per year** .

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Region and sales representative)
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
| Estimated time saving | ~75% (~4 Hours → ~1 Hour including review) |

**Human-in-the-loop role:** Sales Team reviews output, checks that placeholders are resolved correctly.

**Scaling note:** Automation saves approximately **~36 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups customer transactions | Medium | Team review and version testing to catch, such as grouping errors  |
| The wrong month is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Customer names and IDs may create privacy or confidentiality concerns | Low | The team needs to ensure that input data extracted from the ERP system doesn't contain any customers’ personal data |
| Managers may rely on the table without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability |

**Overall risk rating: Medium** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 29 November 2026 
**Prompt:** `Summarise the CSV file`  
**Output:** Generic, no structure, extra data, a broad summary, too much information for a snapshot
**Observed effect:** Required complete rewrite by sales team — no time saving  
**Lesson learned:** Need role assignment, filtering, grouping, the required columns and rows, exclusions and missing data handling

---

### v1.1 — Added RACE framework 
**Date:** 29 November 2026  
**Change:** Added "Sales Manager for a Commercial Kitchen Manufacturer " role + structured section list  
**Output:** Much better structure; the sales team only needs to verify totals, assumes working month and year. 
**Observed effect:** Edit time reduced from 3-4 hours to ~1 hour  
**Lesson learned:** Produced a consistent customer-level sales table suitable for next workflow step

---

### v1.2 — Changed Expected output ✅ Current
**Date:** 30 November 2026  
**Change:** Added Rule to stop AI guessing Month and Year 
**Output:** Now asks for Month and Year if the user forgets to input it 
**Observed effect:** It stops AI from guessing the month and year 
**Lesson learned:** To be more precise in setting rules for AI

---

## 📊 A/B Test Results

**Test date:** 29 November 2026  | **Evaluators:** Simulated comparison using the same test criteria.

| Criteria | v1.0 score | v1.2 score |
|----------|------------|------------|
| Readability | 1/5 | 5/5 |
| Completeness | 2/5 | 4/5 |
| Calculation Accuracy | 3/5 | 5/5 |
| Analysis readiness | 0/5  | 5/5  |
| **Overall** | **1.5/5** | **4.75/5** |

---

## 🔗 Related Prompts

- **Next in chain:** [P02-Monthly-Sales-Graph.md](P02-Monthly-Sales-Graph.md)
- **Parent section:** [01_Sales/README.md](README.md)
