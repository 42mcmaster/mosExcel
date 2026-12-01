# Excel Lesson 3B: Filter, Sort, and Convert a Table
## TEACHER KEY — Task 3B
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **5 points**. Grade the finished `.xlsx`.

**Fast-grade tip:** Open the file. There should be **no** filter arrows and no Table Design tab (converted to a range). H2 should be 410. The rows should be grouped East, North, West, with the biggest LineTotal first in each group.

---

## Answer Key

| # | Task | How to check / expected result |
|---|------|--------------------------------|
| 1 | Table `Orders` | Can't see after converting — count it if the LineTotal column and the Total Row are there. |
| 2 | LineTotal column | F2:F9 hold LineTotal values (after converting, formulas show as regular cell references or values). |
| 3 | Total Row | A total row under the data with LineTotal = **1010**. |
| 4 | East filter total | H1 = `East Total`, H2 = **410**. |
| 5 | Clear filter | All 8 orders show (none hidden). |
| 6 | Two-level sort | Order: East 1007, 1001, 1003 → North 1006, 1004 → West 1005, 1002, 1008. |
| 7 | Convert to range | No filter arrows; clicking a cell does not show the Table Design tab. |
| 8 | Save | Filename `LastName_Excel03B.xlsx`. |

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

- **H2 shows 1010** → they typed the total before filtering, or after clearing. (Item 4)
- **Filter left on** → only East rows show. (Item 5)
- **Sorted by Region only** → North and West orders not in LineTotal order. (Item 6)
- **Total Row included in the sort** because they sorted outside the table. Note it.

---

## Answer Values

| Order | Region | Product | UnitPrice | Quantity | LineTotal |
|---|---|---|---|---|---|
| 1007 | East | Pen | 1 | 200 | 200 |
| 1001 | East | Notebook | 4 | 30 | 120 |
| 1003 | East | Binder | 6 | 15 | 90 |
| 1006 | North | Binder | 6 | 25 | 150 |
| 1004 | North | Pen | 1 | 90 | 90 |
| 1005 | West | Notebook | 4 | 45 | 180 |
| 1002 | West | Pen | 1 | 120 | 120 |
| 1008 | West | Binder | 6 | 10 | 60 |
| **Total** | | | | | **1010** |
