# P04 · Products Profit Margins

**Section:** 02 — Financial    
**Workflow step:** Step 2 of 3  
**Current version:** v1.2
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text (v1.2 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
Playing the same role from the first prompt and using the data from the first prompt build a table to calculate the the profit margin as a percentage of sales (Sales Value - Standard Cost)/Sales Value for each product. Using the CSV file product_standard_costs_sample.csv times by the number of items sold calculated in the previous output. Check whether the data is complete. If any cell is [NULL], advise the user to check the data before producing the table. Follow the instructions in this prompt only.

Include the following sections:
1. Product ID
2. Product Name 
3. Sales Value
4. Standard Cost
5. Profit Margin

Format: Easy to Read Table format 
Length: 5 columns for titles outlined above, with one row per product
Do not include: Number of Items Sold, Currency Label
```

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the Financial chain.

- **Trigger:** Monthly Sales by Product P03
- **Actor:** Finance Team (checks that calculations are correct) 
- **Timing:** Can run within minutes of P03
- **Next step:** P05 (Monthly Sales and Profit Margins Graph by Product)

```
[P03] → [P04 runs] → Finance team reviews
                                          → P04 data used to form P05
```

---

## ❗ Problem Being Solved

The Finance team spend an average of **2-3 hours per month** drafting tables and reviewing data.

In a manufacturing environment time spent drafting this information takes 1 person away from supporting other departments per month. For one person collecting and organising the data, this amounts to **~36 hours of data preparation per year** .

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Standard Unit Cost, Quantity sold)
- Delays in sending (sometimes 2–4 days post-confirmation)

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists in ERP and after P03|
| Human judgment needed | High — The finance team needs to ensure that data is complete and correct before prompting |
| Integration possibility | Could trigger automatically from ERP and P03|
| Estimated time saving | ~83% (3 hours → ~30 minutes including review) |

**Human-in-the-loop role:** The Finance team reviews data completeness and the output.

**Scaling note:** Automation saves approximately **~30 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups product transactions | Low | Team review and version testing to catch grouping errors |
| Calculations from P03 are incorrect or missing values | Low | Testing shows this is rare; team review catches it |
| Financial information creates privacy or confidentiality concerns | Low | The team needs to ensure that input data extracted from the ERP system doesn't contain any confidential information |
| Managers may rely on the table without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability |

**Overall risk rating: Low** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 30 November 2026 
**Prompt:** `Using previous information and the CSV calculate Profit`  
**Output:** Generic, extra data included, assumptions were made by adding in gross profit and profit margin. 
**Observed effect:** The output required review so the finance team could understand what each number represented; there was no time saving  
**Lesson learned:** Need role assignment, filtering, grouping, the required columns and rows, exclusions and missing data handling



### v1.1 — Added RACE framework 
**Date:** 30 November 2026  
**Change:** The role was maintained and a structured section list was added
**Output:** Much better structure; the finance team only needs to verify totals. 
**Observed effect:** Edit time reduced from 2-3 hours to ~30 minutes  
**Lesson learned:** Produced a consistent product-level profit margin table suitable for the next workflow step



### v1.2 — Added a Profit Margin Calculation ✅ Current
**Date:** 30 November 2026  
**Change:** Added the formula for calculating profit margin
**Output:** The AI follows the specified calculation
**Observed effect:** Consistent calculations  
**Lesson learned:** Including the calculation helps the AI understand what is expected and improves consistency

---

## 📊 A/B Test Results

**Test date:** 30 November 2026  | **Evaluators:** Simulated comparison using the same test criteria.

| Criteria | v1.0 score | v1.2 score |
|----------|------------|------------|
| Readability | 3/5 | 5/5 |
| Completeness | 4/5 | 4/5 |
| Calculation Accuracy | 4/5 | 5/5 |
| Analysis readiness | 2/5  | 5/5  |
| **Overall** | **3.25/5** | **4.75/5** |

---

## 🔗 Related Prompts

- **Next in chain:** [P05-Monthly-Sales-and-Profit-Margins-Graph-by-Product.md](P05-Monthly-Sales-and-Profit-Margins-Graph-by-Product.md)
- **Parent section:** [02_Financial/README.md](README.md)
