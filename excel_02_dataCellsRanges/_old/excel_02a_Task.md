# Excel Lesson 02: Manage Data Cells and Ranges
## Task 02a (Graded Performance Task)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Before You Start

This is a **performance task** — you'll be graded on what you actually do in Excel, not on multiple-choice answers. Work in **Microsoft 365 Excel** (desktop). Read every task, do the steps in Excel, and check them off as you go.

- Open Excel → **Blank workbook**.
- Save immediately as `LastName_Excel02a.xlsx` (use your real last name).
- Save often with **Ctrl+S**.
- This task covers **Objectives 2.1 and 2.2** — data manipulation and cell formatting.

**Total: 25 points.** Point values are shown next to each task.

---

## Part 1: Type the Sample Data

Type this exactly, starting in cell **A1**. Put each full name in a single cell.

| A | B | C | D |
|---|---|---|---|
| Employee | Region | Hours | Rate |
| Taylor Brooks | East | 38 | 15.5 |
| Jordan Kim | West | 40 | 16 |
| Casey Ford | East | 25 | 14.75 |
| Riley Shaw | North | 32 | 15 |
| Morgan Vale | West | 40 | 17.25 |

Save as `LastName_Excel02a.xlsx`.

---

## Part 2: Your Tasks

### 2.1 — Manipulate Data

1. **(2 pts)** Insert a **new column** to the left of column A. In the new **A1**, type `ID`.
2. **(2 pts)** In **A2** type `1`, in **A3** type `2`. Select both, then use **Auto Fill** (drag the fill handle) to fill `3`, `4`, `5` down to **A6**.
3. **(3 pts)** In a new column header **G1**, type `First`. Use **Flash Fill** to fill the **first names** from the Employee column into G2:G6. In **H1** type `Last` and Flash Fill the **last names** into H2:H6.
4. **(2 pts)** In **F1** type `Pay`. In **F2** type the formula `=D2*E2` (Hours × Rate) and fill it down to **F6**. *(D and E are Hours and Rate after your column insert.)*
5. **(2 pts)** Copy **F2:F6**. In **J2**, use **Paste Special → Values** so column J holds the pay amounts as plain numbers (no formulas).

### 2.2 — Format Cells and Ranges

6. **(2 pts)** In cell **A1**'s row area, add a title: click in an empty cell above your data if needed — first **insert one row above row 1**, then in the new **A1** type `Weekly Payroll`.
7. **(2 pts)** Select **A1 across to H1** and use **Merge & Center** to center the title over the table.
8. **(2 pts)** Apply the **Heading 1** (or **Title**) **cell style** to the merged title.
9. **(3 pts)** Select the pay/rate money columns (**Rate** and **Pay**, and the pasted values in J) and apply a **Currency** number format with **2 decimals** using the **Format Cells dialog (Ctrl+1)**.
10. **(2 pts)** Select the **header row** (Employee/Region/Hours/… ) and apply **Bold**, **Wrap Text**, and **Center** alignment.
11. **(1 pt)** Use **Format Painter** to copy the header formatting onto any one other cell, then undo the test (or leave it if it fits).
12. **(2 pts)** Pick any one cell, give it a fill color, then use **Clear → Clear Formats** to remove the color while keeping any contents.

---

## Submission Checklist

- [ ] Typed the sample data exactly and saved as `LastName_Excel02a.xlsx`
- [ ] Inserted a new **ID** column
- [ ] Used **Auto Fill** to number the rows 1–5
- [ ] Used **Flash Fill** for **First** and **Last** name columns
- [ ] Built the **Pay** formula `=D2*E2` and filled it down
- [ ] Used **Paste Special → Values** into column J
- [ ] Inserted a row and added the **Weekly Payroll** title
- [ ] **Merged & Centered** the title
- [ ] Applied a **Heading/Title cell style** to the title
- [ ] Applied **Currency** format via **Ctrl+1**
- [ ] Made the header row **Bold + Wrap + Center**
- [ ] Used **Format Painter**
- [ ] Used **Clear Formats**
- [ ] Saved the finished file and submitted it
