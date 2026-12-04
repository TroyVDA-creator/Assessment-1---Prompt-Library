# P08 · Daily Performance Graph by Product

**Section:** 03 — Operational 
**Workflow step:** Step 3 of 3  
**Current version:** v1.1
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text ( v1.1 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
Using the same Operations Manager role and the data from the previous prompt, create one line chart with two separate line series: Production Variance and Material Variance. Put Product Name on the x-axis, Production Variance on the primary y-axis, and Material Variance on the secondary y-axis. Show only the date selected in the previous prompt. Also provide JSON for use in an external visual system. Do not generate a separate interactive chart or HTML file. Include the selected date in the JSON. Follow the instructions in this prompt only.

Include the following sections:
1. Product Name 
2. Production Variance 
3. Material Variance

Format: One line chart with two line series for quick review.
Style: Product Name on the x-axis; Production Variance on the primary y-axis; Material Variance on the secondary y-axis. Show only the date selected in the previous prompt.

In the JSON, use the Production Variance and Material Variance values from the previous prompt. Include one record per product for the selected date. Keep the two percentage values separate; do not add them together. Specify the two line series and their axes. Include the selected date in the JSON.

Use the following JSON structure
- In the example JSON, 0.0 is only a placeholder. Replace it with the actual variance value from the previous prompt. Use 0.0 only if the actual value is zero.
- Do not include Product ID in the chart or JSON.

{
  "title": "Production and Material Variance by Product — [Date]",
  "visual": {
    "type": "line",
    "x": "Product Name",
    "series": [
      {
        "name": "Production Variance",
        "field": "Production Variance",
        "axis": "primary"
      },
      {
        "name": "Material Variance",
        "field": "Material Variance",
        "axis": "secondary"
      }
    ],
    "defaultFilter": {
      "Date": "[Date]"
    }
  },
  "data": [
    {
      "Date": "[Date]",
      "Product Name": "[Product Name]",
      "Production Variance": 0.0,
      "Material Variance": 0.0
    }
  ]
}

```

---

## 🏢 Intended Workflow or Task

This prompt is **Step 3** of the Operational chain.

- **Trigger:** Material Usage Actual vs Standard by Product (P06) and Daily Production Performance by Product (P07).
- **Actor:** Operations Team (reviews and adds JSON into an external visual program for more interactivity)
- **Integration:** JSON output is used for visual programs like Tableau or Power BI
- **Timing:** Within minutes of P07 


```
 [P07] → [P08 runs] → Operations manager reviews → Enters JSON into external visual programs for further analysis
                                                 →  P08 output sent to key stakeholders and executives
```

---

## ❗ Problem Being Solved

The Operations team spend an average of **1-2 hours per day** drafting visuals and interactions.

In a manufacturing environment, time spent drafting this information takes 1 person  away from production issues and performing daily tasks. For a single person collecting and organising data, this amounts to  **~730 hours of data preparation per year** .

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Material Variance and Production Variance)
- Delays in sending (sometimes 1–2 days post-confirmation)
- Delay in using information to make production changes

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists after P07|
| Human judgment needed | Low — review only |
| Integration possibility | Could allow an external visualisation program to import the JSON automatically, without manual copying |
| Estimated time saving | ~75% (2 Hours → ~30 minutes including review) |

**Human-in-the-loop role:** Operations Team reviews the graph and checks it against the source data.

**Scaling note:** Automation saves approximately **~547.5 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups product transactions | Low | Team review and version testing to catch grouping issues  |
| The wrong date is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Managers may rely on the graph without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability. Team checks it against the source data before using it for decisions |
| Production or material variance values from the previous prompt are incorrect or missing | Low | Testing shows this is rare; team review catches it |

**Overall risk rating: Low** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 30 November 2026 
**Prompt:** `Produce a graph from the data above`  
**Output:** The output was generic and segmented, with no clear comparison of product performance across the organisation.
**Observed effect:** Further work was needed to make the graph interactive, so there was no time saving.
**Lesson learned:** Produce JSON output to enter into an external visual program for better interaction

---

### v1.1 — JSON output enforced ✅ Current
**Date:** 30 November 2026  
**Change:** Added JSON output requirements 
**Output:** JSON returned. 
**Observed effect:** The prompt produced one line chart with Production Variance and Material Variance shown separately for the selected date, along with JSON in the requested structure.
**Lesson learned:** Lessons from the first graph prompt were applied by specifying the chart type, data series, date scope, and JSON structure clearly. This helped produce the intended output.

---

## 📊 A/B Test Results

**Test date:** 30 November 2026  | **Evaluators:** Simulated comparison using the same test criteria.

| Criteria | v1.0 score | v1.1 score |
|----------|------------|------------|
| Readability | 1/5 | 5/5 |
| Completeness | 1/5 | 4/5 |
| Calculation Accuracy | 5/5 | 5/5 |
| Analysis readiness | 0/5  | 5/5  |
| **Overall** | **1.75/5** | **4.75/5** |

---

## 🔗 Related Prompts

- **Parent section:** [03_Operational/README.md](README.md)
- **Other prompts in section:** [P06-Material-Usage-Actual-vs-Standard-by-Product.md](P06-Material-Usage-Actual-vs-Standard-by-Product.md)
[P07-Daily-Production-Performance-by-Product.md](P07-Daily-Production-Performance-by-Product.md)
