# Excel Lesson 02: Manage Data Cells and Ranges
## Task 02a — Solution Key (Teacher)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## How to Grade

Total = **25 points**. Award full points if the result is correct even if the student found a different valid ribbon path. Exact steps below are the expected route. A quick way to grade: open the student's file and verify each checklist item is present.

**File named** `LastName_Excel02a.xlsx` — remind students, not graded.

---

## Part 1 — Data Entry (not scored, required)

Data must be present starting in A1 with full names in one cell (e.g., `Taylor Brooks`). If names were pre-split, Flash Fill can't be demonstrated — flag it.

---

## Part 2 — Scored Tasks

### Task 1 — Insert column (2 pts)
- **Steps:** Right-click **column A** header → **Insert** (or **Home → Cells → Insert ▾ → Insert Sheet Columns**). Type `ID` in A1.
- **Full credit:** A new blank column exists at A with header `ID`; original Employee data shifted to column B.
- **Partial:** 1 pt if column inserted but not labeled.

### Task 2 — Auto Fill number series (2 pts)
- **Steps:** A2=`1`, A3=`2`, select **A2:A3**, drag the **fill handle** to A6.
- **Full credit:** A2:A6 = 1,2,3,4,5.
- **Common error:** Only one cell selected → Excel copies `1,1,1,1,1`. Award 0–1.

### Task 3 — Flash Fill First/Last (3 pts)
- **Steps:** G1=`First`, G2=`Taylor`, then G3 begin typing / **Ctrl+E**. H1=`Last`, H2=`Brooks`, **Ctrl+E**.
- **Full credit:** G2:G6 = first names, H2:H6 = last names (2 pts First correct, 1 pt Last correct — or 3 if both perfect).
- **Watch for:** Students typing names manually. That's not Flash Fill but the visible result is identical — accept if correct (skill intent met); note it.

### Task 4 — Pay formula (2 pts)
- **Steps:** F1=`Pay`, F2=`=D2*E2`, fill down to F6. (D=Hours, E=Rate after the insert.)
- **Full credit:** F2:F6 contain formulas multiplying Hours × Rate. Values: 589, 640, 368.75, 480, 690.
- **Partial:** 1 pt if typed as values instead of a formula.

### Task 5 — Paste Special Values (2 pts)
- **Steps:** Copy **F2:F6** (Ctrl+C) → click **J2** → **Home → Clipboard → Paste ▾ → Paste Special → Values** (Ctrl+Alt+V).
- **Full credit:** J2:J6 hold plain numbers; formula bar shows a value, not `=D2*E2`.
- **Partial:** 1 pt if pasted normally (formulas) instead of values.

### Task 6 — Insert title row (2 pts)
- **Steps:** Right-click **row 1** → **Insert**; type `Weekly Payroll` in new A1.
- **Full credit:** A blank row added above the data with the title text in A1.

### Task 7 — Merge & Center (2 pts)
- **Steps:** Select **A1:H1** → **Home → Alignment → Merge & Center**.
- **Full credit:** Title merged into one cell and centered over the table.
- **Partial:** 1 pt if merged but not centered (used Merge Cells).

### Task 8 — Cell Style on title (2 pts)
- **Steps:** Click merged title → **Home → Styles → Cell Styles ▾ → Heading 1** (or **Title**).
- **Full credit:** A heading/title style is visibly applied.

### Task 9 — Currency via Format Cells (3 pts)
- **Steps:** Select Rate, Pay, and pasted J values → **Ctrl+1 → Number tab → Currency → 2 decimals → OK**.
- **Full credit:** Selected money cells show `$` with 2 decimals (e.g., `$15.50`).
- **Partial:** 2 pts if currency applied via ribbon button instead of dialog; 1 pt if only some columns done.

### Task 10 — Header Bold + Wrap + Center (2 pts)
- **Steps:** Select header row → **Ctrl+B**; **Home → Alignment → Wrap Text**; **Center**.
- **Full credit:** All three applied to the header row.
- **Partial:** 1 pt if only one or two of the three.

### Task 11 — Format Painter (1 pt)
- **Steps:** Click a formatted cell → **Home → Clipboard → Format Painter** → click/drag a target.
- **Full credit:** Evidence the tool was used (matching format), or student states they tested and undid it. Give the point generously.

### Task 12 — Clear Formats (2 pts)
- **Steps:** Add a fill color to a cell → **Home → Editing → Clear ▾ → Clear Formats**.
- **Full credit:** The cell has no fill color but any contents remain. If they used **Clear All** and lost contents, award 1 pt.

---

## Answer Values Reference

| Employee | Hours | Rate | Pay (=D2*E2) |
|---|---|---|---|
| Taylor Brooks | 38 | 15.5 | 589.00 |
| Jordan Kim | 40 | 16 | 640.00 |
| Casey Ford | 25 | 14.75 | 368.75 |
| Riley Shaw | 32 | 15 | 480.00 |
| Morgan Vale | 40 | 17.25 | 690.00 |

---

## Point Summary

| Task | Pts |
|---|---|
| 1 Insert column | 2 |
| 2 Auto Fill | 2 |
| 3 Flash Fill | 3 |
| 4 Pay formula | 2 |
| 5 Paste Special Values | 2 |
| 6 Insert title row | 2 |
| 7 Merge & Center | 2 |
| 8 Cell style | 2 |
| 9 Currency (Ctrl+1) | 3 |
| 10 Header formatting | 2 |
| 11 Format Painter | 1 |
| 12 Clear Formats | 2 |
| **Total** | **25** |
