# P10 · Monthly Returns Graph

**Section:** 04 — Quality 
**Workflow step:** Step 2 of 2  
**Current version:** v1.1
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text ( v1.1 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
Using the same role and data from the previous prompt, create one bar chart comparing Quantity Returned by Product Name. Show only the month and year selected in the previous prompt, and provide JSON for use in an external visual system. Do not generate a separate interactive chart or HTML file. Follow the instructions in this prompt only.

Include the following sections:
1. Product Name 
2. Quantity Returned

Format: Simple Bar chart for product returns
Style: Product Name x-axis and Total Quantity Returned y-axis. Show only the month and year selected in the previous prompt. 

As well as a visual bar chart, respond in JSON so the user can input into an external visual system e.g. Power BI or Tableau. Use the same csv file from the previous prompt to get the information to compare months 

In the JSON output using the from the previous prompt product_returns_defect_reasons_sample.csv include:
- filter to compare months for year selected in previous prompt 
- [Month Selected] is a placeholder for the month. Use the month shown in the previous prompt as the default month to be shown in the JSON. 
- Convert the date to MMMM, there should be one record per product per month, 
- For the external visual system, compare the months selected in the Month checkboxes. Show each selected month as a separate, side-by-side bar for each product; keep monthly
  Quantity Returned separate and do not add them together.
- Do not create a dropdown filter for year 

Use the following JSON structure
- In the example JSON, 0 is only a placeholder. Replace it with the actual variance value from the previous prompt. Use 0 only if the actual value is zero.
- Do not include Product ID in the chart or JSON.

{
  "title": "Product Returns by Product — [Month Selected] [Year]",
  "visual": {
    "type": "bar",
    "x": "Product Name",
    "y": "Quantity Returned",
    "defaultFilter": {
      "Month": "[Month Selected]",
      "Year": "[Year]"
    },
    "series": "Month",
    "grouping": "clustered"
  },
  "filters": [
    {
      "field": "Month",
      "Control": "Checkboxes",
      "selection": "multiple",
      "options": [
        "January",
        "February",
        "March",
        "April",
        "May",
        "June",
        "July",
        "August",
        "September",
        "October",
        "November",
        "December"
      ],
      "default": ["[Month Selected]"]
    }
  ],
  "data": [
    {
      "Month": "[Month]",
      "Year": "[Year]",
      "Product Name": "[Product Name]",
      "Quantity Returned": 0
    }
  ]
}
```

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the Quality chain.

- **Trigger:** Number of Product Returns P09
- **Actor:** Quality Team (reviews and adds JSON into an external visual program for more interactivity)
- **Integration:** JSON output is used for visual programs like Tableau or Power BI
- **Timing:** Within minutes of P09 


```
 [P09] → [P10 runs] → Quality manager reviews → Enters JSON into external visual programs for further analysis
                                              →  P10 output sent to key stakeholders and executives
```

---

## ❗ Problem Being Solved

The Quality team spend an average of **1-2 hours per month** drafting visuals and interactions.

In a manufacturing environment, time spent drafting this information takes 1 person away from production issues and performing daily tasks. For a single person collecting and organising data, this amounts to **~24 hours of data preparation per year**.

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Number of returns and the reason for return)
- Delays in sending (sometimes 1–2 days post-confirmation)
- Delay in using the information to make changes

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists after P09|
| Human judgment needed | Low — review only |
| Integration possibility | Could allow an external visualisation program to import the JSON automatically, without manual copying |
| Estimated time saving | ~75% (2 hours → ~30 minutes including review) |

**Human-in-the-loop role:** Quality Team reviews the graph and checks it against the source data.

**Scaling note:** Automation saves approximately **~18 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups product transactions | Low | Team review and version testing to catch grouping issues |
| The wrong month or year is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Managers may rely on the graph without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability |
| Calculations from P09 are incorrect or missing values | Low | Testing shows this is rare; team review catches it |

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
**Observed effect:** The prompt produced one bar chart with Quantity Returned shown separately for the selected month, along with JSON in the requested structure.
**Lesson learned:** Lessons from the first graph prompt (P02) were applied by specifying the chart type, month series, month scope, and JSON structure clearly. This helped produce the intended output.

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

- **Parent section:** [04_Quality/README.md](README.md)
- **Other prompts in section:** [P09-Number-of-Product-Returns.md](P09-Number-of-Product-Returns.md)