# Excel Lesson 01: Manage Worksheets and Workbooks
## TEACHER KEY — Task 01a (Sales Workbook)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **50 points**. This is a performance task — grade the student's finished `.xlsx` and `.pdf`. Exact steps are below for each item so you can verify quickly. Award partial credit per the point column.

**Fast-grade tip:** Open the `.xlsx`, check the sheet name/tab color, Name Box dropdown, header/footer (Page Layout view), File → Info properties, and Review tab for the comment. Open the `.pdf` to confirm landscape + print area.

---

## Answer Key with Exact Steps

| # | Task | Exact steps to verify / expected result | Pts |
|---|------|------------------------------------------|-----|
| 1 | Import CSV to A1 | **Data → Get & Transform Data → From Text/CSV** → `sales_data.csv` → Delimiter **Comma** → **Load**. 8 data rows land. | 5 |
| 2 | Rename sheet `Sales` | Double-click tab → type `Sales` → Enter. | 2 |
| 3 | Tab color | Right-click tab → **Tab Color** → any color. | 2 |
| 4 | Named range `UnitsSold` | Select the 8 Units cells → type `UnitsSold` in **Name Box** → Enter. Verify in **Formulas → Name Manager**. | 4 |
| 5 | Jump via Name Box | **Name Box dropdown → UnitsSold** selects the range. | 2 |
| 6 | AutoFit columns | Select A:D → **Home → Cells → Format → AutoFit Column Width**. | 3 |
| 7 | Row 1 height = 24 | Select row 1 → **Home → Format → Row Height → 24**. | 3 |
| 8 | Landscape | **Page Layout → Orientation → Landscape**. | 2 |
| 9 | Scale to Fit Width 1 | **Page Layout → Scale to Fit → Width: 1 page**. | 3 |
| 10 | Center header text | **Insert → Header & Footer** → center header `Quarterly Sales`. | 3 |
| 11 | Footer sheet name + page # | In footer: left = **Sheet Name** (`&[Tab]`), center = **Page Number** (`&[Page]`). | 4 |
| 12 | Freeze top row | **View → Freeze Panes → Freeze Top Row**. Line under row 1. | 3 |
| 13 | Hyperlink in A12 | A12 → `Ctrl+K` → Text `Company Site`, Address `https://www.microsoft.com`. | 3 |
| 14 | Title + Tag | **File → Info → Properties**: Title `Quarterly Sales Report`, Tag `sales`. | 3 |
| 15 | Print area | Select data → **Page Layout → Print Area → Set Print Area**. | 3 |
| 16 | Comment on C4 | C4 → **Review → New Comment** → `Verify East monitor count.` | 3 |
| 17 | Document Inspector run | **File → Info → Check for Issues → Inspect Document**. (Run only.) | 2 |
| 18 | Save `.xlsx` | Correct filename `LastName_01a_Sales.xlsx`. | 1 |
| 19 | Export `.pdf` | `LastName_01a_Sales.pdf` present, landscape, print area only. | 1 |

**Total: 50**

---

## Common Student Mistakes (dock accordingly)

- **All data in one column** on import → wrong delimiter was chosen. (Item 1)
- **Named range has a space** (e.g., `Units Sold`) → Excel rejects it; they used underscore or mashed word. Accept `UnitsSold`. (Item 4)
- **Header/footer text typed in a cell** instead of the header/footer area → no credit for 10/11.
- **Froze the wrong row** because they didn't select A2 first — Freeze Top Row doesn't need a selection, but Freeze Panes does. (Item 12)
- **Hyperlink text left blank** so the cell shows the URL — dock 1 pt on item 13.
- **Confused Note with Comment** — item 16 requires a **Comment** (threaded), not a Note.
- **PDF is portrait** — means landscape/print area not set before export. (Items 8/15/19)

---

## Sample Correct Values

- UnitsSold range = the 8 cells: 120, 200, 80, 95, 60, 140, 175, 50.
- Footer codes should read `&[Tab]` (left) and `&[Page]` (center).
- Title property = `Quarterly Sales Report`; Tag = `sales`.
