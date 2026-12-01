# Excel Lesson 1A: Import Data and Navigate
## TEACHER KEY — Task 1A (Sales Workbook)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **5 points**. Grade the student's finished `.xlsx`.

**Fast-grade tip:** Open the file and check: sheet tabs (`Sales` with a color, `Notes`), `Notes` cell A1, the Name Box dropdown for `UnitsSold`, and cells A12 and A13.

---

## Answer Key

| # | Task | How to check / expected result |
|---|------|--------------------------------|
| 1 | Import CSV to A1 | **Data → Get & Transform Data → From Text/CSV** → `sales_data.csv` → Delimiter **Comma** → **Load**. Data is in 4 columns, 8 data rows, loaded as a table. |
| 2 | Rename `Sales` + tab color | Double-click tab → `Sales`. Right-click tab → **Tab Color**. |
| 3 | `Notes` sheet | Second tab named `Notes`. |
| 4 | Find `Monitor` | `Ctrl + F` → `Monitor` → **Find All**. `Notes` A1 = **3**. |
| 5 | Named range `UnitsSold` | Select the 8 Units cells → type `UnitsSold` in the **Name Box** → Enter. Check in **Formulas → Name Manager**: refers to C2:C9. |
| 6 | Hyperlink in A12 | A12 → `Ctrl + K` → Text `Company Site`, Address `https://www.microsoft.com`. Cell is blue/underlined and clickable. |
| 7 | Remove hyperlink in A13 | A13 shows `Remove Me` as plain text (not blue, not clickable). Right-click → **Remove Hyperlink**. |
| 8 | Save `.xlsx` | Filename `LastName_01A_Sales.xlsx`. |

## Scoring (out of 5)

| Score | What it looks like |
|-------|--------------------|
| **5** | All items done, or only one or two small things missing |
| **4** | Several items missing or wrong |
| **3** | About half the items done |
| **2** | A real attempt, but most items missing or wrong |
| **0** | No file turned in |

Use the answer key to note what each student missed.

---

## Common Student Mistakes

- **All data in one column** after import → wrong delimiter. (Item 1)
- **Named range with a space** (`Units Sold`) → Excel rejects it. Accept `UnitsSold`. (Item 5)
- **Named range includes the header** (C1:C9) → minor, note it. (Item 5)
- **Hyperlink text left blank** so the cell shows the URL → note it. (Item 6)
- **A13 deleted** instead of removing the link → no text left; item 7 is missed.

---

## Sample Correct Values

- `UnitsSold` = C2:C9: 120, 200, 80, 95, 60, 140, 175, 50.
- `Monitor` matches: B4 (East), B6 (North), and B9 (West) = **3**.
