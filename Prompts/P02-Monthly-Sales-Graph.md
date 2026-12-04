# P02 · Monthly Sales Graph by Customer

**Section:** 01 — Sales  
**Workflow step:** Step 2 of 2  
**Current version:** v1.2
**Status:** ✅ Tested and approved  
**Last updated:** November 2026

---

## 📌 Prompt Text (v1.2 — current)

> Copy this exactly into your AI tool. Replace all `[PLACEHOLDERS]` before running.

```
Using the same role and data as in the first prompt, build a bar chart to enable the user to compare the sales across the different customers. Create one bar chart and the JSON code. Don’t generate a separate interactive chart or HTML file. Put the Month, Region, and Sales Representative filter details in the JSON. follow the instructions in this prompt only 

Include the following sections:
1. Customer Name 
2. Sales Value

Format: Simple bar chart for quick review
Style: Customer name x-axis and Sales Value y-axis, only display the month specified in the previous prompt
Do not include: Customer addresses, payment details, a summary of the top performing customers. 

As well as a visual bar chart, respond in JSON so the user can input into an external visual system e.g. Power BI or Tableau. 

In the JSON output using the sales_data.csv include:
- Include filters for months within the year selected in P01, Region, and Sales Representative 
- [Month Selected] is a placeholder for the month. Use the month shown in the previous prompt as the default month to be shown in the JSON. 
- Convert the date to MMMM
- There should be one record per customer per month. 
- Data should be filled in as per the information above do not leave blank unless it is "NULL". 
- For the external visual system, compare the months selected in the Month checkboxes. Show each selected month as a separate, side-by-side bar for each customer; 
  keep monthly sales values separate and do not add them together.
- Do not use customer ID, if Null leave blank do not invent data,
- Do not create a dropdown filter for year 
- The below is the format of the JSON

{
  "title": "Sales by Customer — [Month Selected] [Year]",
  "visual": {
    "type": "bar",
    "x": "Customer Name",
    "y": "Sales Value",
    "defaultFilter": {
      "Month": "[Month Selected]",
      "Year": "[Year]"
    },
    "series": "Month",
    "grouping": "clustered",
    "sort": "Customer Name ascending"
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
    },
    {
      "field": "Region",
      "type": "dropdown",
      "options": [
        "", "New South Wales", "Queensland",
        "South Australia", "Victoria", "Western Australia"
      ]
    },
    {
      "field": "Sales Representative",
      "type": "dropdown",
      "options": [
        "", "Amelia Nguyen", "Daniel Wong", "Liam Patel",
        "Noah Williams", "Sophie Martin"
      ]
    }
  ],
  "Data": [
    {
      "Month": "[Month]",
      "Year": "[Year]",
      "Customer Name": "[Customer Name]",
      "Region": "[Region, or blank if missing]",
      "Sales Representative": "[Sales Representative, or blank if missing]",
      "Sales Value": 0
    }
  ]
}
```

---

## 🏢 Intended Workflow or Task

This prompt is **Step 2** of the Sales chain.

- **Trigger:** Monthly Sales table P01
- **Actor:** Sales Team (reviews and imports the JSON into an external visualisation program to create an interactive chart)
- **Integration:** JSON output is used for visual programs like Tableau or Power BI
- **Timing:** Within minutes of P01 


```
 [P01] → [P02 runs] → Sales manager reviews → Enters JSON into external visual programs for further analysis
                                            →  P02 output sent to key stakeholders and executives
```

---

## ❗ Problem Being Solved

The sales team spends an average of **1-2 hours per month** drafting visuals and interactions.

In a manufacturing environment time spent drafting this information takes 1 person away from supporting customers. For a single person collecting and organising data equates to **~24 hours of data preparation per year** .

**Pain points addressed:**
- Inconsistent formatting and content across team members 
- Key information sometimes omitted (Region and sales representative)
- Delays in sending (sometimes 1–2 days post-confirmation)

---

## ⚡ Automation Potential

**Level: High**

| Dimension | Assessment |
|-----------|------------|
| Repetitiveness | Very high — same structure every time |
| Data availability | All data exists after P01|
| Human judgment needed | Low — review only |
| Integration possibility | Could allow an external visualisation program to import the JSON automatically, without manual copying |
| Estimated time saving | ~75% (2 Hours → ~30 minutes including review) |

**Human-in-the-loop role:** Sales Team reviews the graph and checks it against the source dat

**Scaling note:** Automation saves approximately **~18 hours annually** at current manual rate.

---

## ⚠️ Risks and Limitations

| Risk | Level | Mitigation |
|------|-------|------------|
| AI incorrectly groups customer transactions | Low | Team review and version testing, to catch grouping errors  |
| The wrong month is included because of date-filtering errors | Low | Testing shows this is rare; team review catches it |
| Customer names and IDs may create privacy or confidentiality concerns | Low | The team needs to ensure that input data extracted from the ERP system doesn't contain any customers’ personal data. This was ensured from P01 |
| Managers may rely on the graph without checking the source data | Low | This prompt is scoped to help mitigate repetitiveness and has been tested for reliability. The sales manager compares the graph with the P01 sales table before sharing it with stakeholders |

**Overall risk rating: Low** — suitable for near-full automation with lightweight human review.

---

## 🔄 Version History

### v1.0 — Initial draft
**Date:** 30 November 2026 
**Prompt:** `Produce a graph from the data above`  
**Output:** Generic, no way to compare monthly, no interactions to view region or sales representatives’ contribution to the organisation, segmented
**Observed effect:** Further work was needed to make the graph interactive, so there was no time saving.
**Lesson learned:** Produce JSON output to enter into an external visualisation program for better interaction

---

### v1.1 — JSON output enforced
**Date:** 30 November 2026  
**Change:** Added JSON output requirements 
**Output:** JSON returned. 
**Observed effect:** The JSON contained fields that weren't required: Customer ID, sorted by customer ID instead of Customer Name, no way to compare months, produced an interactive HTML file. 
**Lesson learned:** Need to be explicit on what is required in the JSON code.

---

### v1.2 — JSON Refinement ✅ Current
**Date:** 30 November 2026  
**Change:** Refined JSON requirements
**Output:** JSON returned with better understanding of requirements 
**Observed effect:** The output produced a month-on-month comparison.  
**Lesson learned:** For integration with other systems, output format must be machine-readable, JSON is the right choice

---

## 📊 A/B Test Results

**Test date:** 29 November 2026  | **Evaluators:** Simulated comparison using the same test criteria.

| Criteria | v1.0 score | v1.2 score |
|----------|------------|------------|
| Readability | 1/5 | 5/5 |
| Completeness | 1/5 | 4/5 |
| Calculation Accuracy | 5/5 | 5/5 |
| Analysis readiness | 0/5  | 5/5  |
| **Overall** | **1.75/5** | **4.75/5** |

---

## 🔗 Related Prompts

- **Parent section:** [01_Sales/README.md](README.md)
