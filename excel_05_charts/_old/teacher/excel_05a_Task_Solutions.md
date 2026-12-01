# Excel Lesson 05: Manage Charts
## Task 05a — Solution Key (Teacher)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Overview

Students build a clustered column chart from product data, add all required elements, style it, add alt text, and move it to a chart sheet. **Total: 20 points.** Grade the finished `.xlsx` — open it, click the chart, and verify each element on the ribbon/panes.

## Answer Data (for reference)

| Product | Q1 Units | Q2 Units |
|---|---|---|
| Keyboards | 320 | 410 |
| Mice | 540 | 600 |
| Monitors | 210 | 260 |
| Webcams | 150 | 195 |
| Headsets | 380 | 470 |

---

## Exact Steps (model solution)

1. **Create chart:** Select **A1:C6** → **Insert** → **Insert Column or Bar Chart** → **2-D Clustered Column**.
2. **Title:** Click title → delete placeholder → type `Quarterly Sales by Product`.
3. **Axis titles:** **Chart Design → Add Chart Element → Axis Titles → Primary Horizontal** (type `Product`) and **Primary Vertical** (type `Units Sold`).
4. **Data labels:** **Add Chart Element → Data Labels → Outside End**.
5. **Legend:** **Add Chart Element → Legend → Right**.
6. **Style:** **Chart Design → Chart Styles** gallery → any non-default style.
7. **Alt text:** **Format → Alt Text** → e.g., "Clustered column chart comparing Q1 and Q2 units sold for five products; every product sold more in Q2."
8. **Chart sheet:** **Chart Design → Move Chart → New sheet** → name `Sales by Product` → **OK**.
9. **Save** as `excel_05a_YourName.xlsx`.

---

## Point-by-Point Grading Checklist (20 pts)

- [ ] **(4)** Clustered Column chart exists, built from all data A1:C6 (two series: Q1 and Q2; five categories)
- [ ] **(2)** Chart title reads exactly `Quarterly Sales by Product`
- [ ] **(2)** Horizontal axis title = `Product`
- [ ] **(1)** Vertical axis title = `Units Sold`
- [ ] **(2)** Data labels visible (Outside End acceptable; any position gets credit if labels show)
- [ ] **(2)** Legend positioned on the Right
- [ ] **(2)** A non-default Chart Style applied (chart visibly restyled)
- [ ] **(3)** Alt text present and describes meaning (mentions comparing Q1/Q2 across products) — **0 pts if blank or marked decorative**
- [ ] **(2)** Chart on a chart sheet named `Sales by Product`

## Grading Notes

- **Wrong chart type** (bar, line, stacked) → deduct the 4 creation points; award element points if the elements are correct on whatever chart they made.
- **Placeholder title left as "Chart Title"** → 0 of 2 for title.
- **Alt text says only "chart" or "image"** → award 1 of 3 (attempted but not meaningful).
- **Chart embedded, not on a chart sheet** → 0 of 2 for the chart-sheet step (Move Chart → *Object in* instead of *New sheet* is the common mistake).
- Data-label position (Center vs. Outside End) is not penalized as long as labels are visible.

## Common Student Errors

- Selected only B1:C6 (forgot the Product header column) → categories show as 1,2,3,4,5. Deduct creation points or have them redo.
- Typed axis titles but forgot to click into the box first, so text landed in a cell instead.
- Applied a **Quick Layout** thinking it's a **Style** — remind them these are different controls (this task asks for a Style).
