# P05 · Monthly Sales and Profit Margins Graph by Produc

**Section:** 02 — Financial  
**Workflow step:** Step 3 of 3  
**Current version:** v1.1
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text (v1.1 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
Using the same role and data as in the first prompt, build a bar chart for Sales value and a line graph for profit margin on a secondary Y axis to enable the user to compare the sales and profit margin across the different products. Create only one bar, line chart and the JSON code. Don’t generate a separate interactive chart or HTML file. Put the Month filter details in the JSON. Follow the instructions in this prompt only.

Include the following sections:
1. Product Name 
2. Sales Value
3. Profit Margin

Format: Simple bar chart for sales value y-axis and a line graph for profit margin secondary y-axis for quick review.
Style: Product Name x-axis and Sale value y-axis, secondary Y axis Profit Margin only display the month specified in the previous prompt.
Do not include: Product ID, standard cost. 


As well as a visual bar and line chart, respond in JSON so the user can input into an external visual system e.g. Power BI or Tableau. 

In the JSON output using the product_sales_sample.csv include:
- filter to compare months for the year selected in previous prompt 
- [Month Selected] is a placeholder for the month. Use the month shown in the previous prompt as the default month to be shown in the JSON. 
- Convert the date to MMMM 
- There should be one record per product per month. 
- For the external visual system, compare the months selected in the Month checkboxes. Show each selected month as a separate, side-by-side bar for each product; keep
  monthly sales values separate and do not add them together.
- Do not use Product ID, if NULL leave blank do not invent data
- Do not create a dropdown filter for year 
- The below is the format of the JSON

{
  "title": "Sales Value and Profit Margin by Product — [Month Selected] [Year]",
  "visual": {
    "type": "combo",
    "x": "Product Name",
    "barSeries": {
      "field": "Sales Value",
      "groupBy": "Month",
      "display": "side-by-side"
    },
    "lineSeries": {
      "field": "Profit Margin",
      "groupBy": "Month",
      "axis": "secondary",
      "format": "percentage"
    },
    "defaultFilter": {
      "Month": "[Month Selected]",
      "Year": "[Year]"
    },
    "sort": "Product Name ascending"
  },
  "filters": [
    {
      "field": "Month",
      "Control": "Checkboxes",
      "selection": "multiple",
      "options": [
        "January", "February", "March", "April", "May", "June",
        "July", "August", "September", "October", "November", "December"
      ],
      "default": ["[Month Selected]"]
    }
  ],
  "Data": [
    {
      "Month": "[Month]",
      "Year": "[Year]",
      "Product Name": "[Product Name]",
      "Sales Value": 0,
      "Profit Margin": 0.0
    }
  ]
}
```

---

## 🏢 Intended Workflow or Task

This prompt is **Step 3** of the Financial chain.

- **Trigger:** Products Profit Margins P04
- **Actor:** Finance Team (reviews the output and imports the JSON into an external visual program for more interactivity)
- **Integration:** JSON output is used for visual programs like Tableau or Power BI
- **Timing:** Within minutes of P04 


```
 [P04] → [P05 runs] → Finance manager reviews → Enters JSON into external visual programs for further analysis
                                              →  P05 output sent to key stakeholders and executives
```

---

## ❗ Problem Being Solved

The Finance team spends an average of **1-2 hours per month** drafting visuals and interactions.

In a manufacturing environment, preparing this information takes one person away from supporting other departments. For one person collecting and organising data, this amounts to **~24 hours of data preparation per year**.

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Profit Margin and Sales Value)
- Delays in sending (sometimes 1–2 days post-confirmation)

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists after P04|
| Human judgment needed | Low — review only |
| Integration possibility | Could allow an external visualisation program to import the JSON automatically, without manual copying  |
| Estimated time saving | ~75% (2 hours → ~30 minutes including review) |

**Human-in-the-loop role:** Finance Team reviews the graph and checks it against the source data.

**Scaling note:** Automation saves approximately **~18 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups product transactions | Low | Team review and version testing to catch grouping errors |
| The wrong month is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Financial information creates privacy or confidentiality concerns | Low | The team needs to ensure that input data extracted from the ERP system doesn't contain any confidential information |
| Managers may rely on the graph without checking the source data | Medium | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability |
| Calculations from P04 are incorrect or missing values | Low | Testing shows this is rare; team review catches it |

**Overall risk rating: Low** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 30 November 2026 
**Prompt:** `Produce a graph from the data above`  
**Output:** Generic, no way to compare monthly, segmented
**Observed effect:** Further work was needed to make the graph interactive, so there was no time saving   
**Lesson learned:** Produce JSON output to enter into an external visual program for better interaction

---

### v1.1 — JSON output enforced ✅ Current
**Date:** 30 November 2026  
**Change:** Added JSON output requirements 
**Output:** JSON returned. 
**Observed effect:** The prompt produced one bar chart with Sales value and secondary line chart profit margin shown separately for the selected month, along with JSON in the requested structure.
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

- **Parent section:** [02_Financial/README.md](README.md)
- **Other prompts in section:** [P03-Monthly-Sales-by-Product.md](P03-Monthly-Sales-by-Product.md) 
[P04-Products-Profit-Margins.md](P04-Products-Profit-Margins.md)
