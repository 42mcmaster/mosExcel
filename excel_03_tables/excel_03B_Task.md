# Excel Lesson 3B: Filter, Sort, and Convert a Table
## Graded Task 3B — Filter, Sort, and Convert an Orders Table
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Before You Start

This is a **graded, performance-based** task. It covers the same skills as the Lesson 3B Walkthrough. Steps 1–3 are a quick review of Lesson 3A to set up the table. If you get stuck, use your Study Guide or look back at the Walkthrough.

- Open Excel and create a **Blank workbook**.
- Save it as `LastName_Excel03B.xlsx` (use your real last name).
- Save often with **Ctrl + S**.

**Point value:** 5 points.

---

## Part 1: Type This Sample Data

Type the following **exactly**, starting in cell **A1**.

| Order   | Region | Product   | UnitPrice | Quantity |
|---------|--------|-----------|-----------|----------|
| 1001    | East   | Notebook  | 4         | 30       |
| 1002    | West   | Pen       | 1         | 120      |
| 1003    | East   | Binder    | 6         | 15       |
| 1004    | North  | Pen       | 1         | 90       |
| 1005    | West   | Notebook  | 4         | 45       |
| 1006    | North  | Binder    | 6         | 25       |
| 1007    | East   | Pen       | 1         | 200      |
| 1008    | West   | Binder    | 6         | 10       |

Cell A1 must be `Order`. Row 2 begins with `1001`.

---

## Part 2: Your Tasks

Do these in order.

**Setup (review from 3A)**

1. Turn the range into an **Excel Table** named **`Orders`**.
2. In **F1** type **`LineTotal`**. In **F2** enter `=[@UnitPrice]*[@Quantity]` so it fills down the column.
3. Turn on the **Total Row** and set the **LineTotal** total to **Sum**.

**New skills (3B)**

4. **Filter** the **Region** column to show **only East**. In cell **H1** type `East Total`. In **H2**, **type the number** the LineTotal Total Row shows right now (East only).
5. **Clear** the Region filter so all rows show again.
6. Use the **Data → Sort** dialog to sort by **two** columns:
   - **Sort by:** Region — **A to Z**
   - **Then by:** LineTotal — **Largest to Smallest**
7. **Convert the table back to a range**.
8. **Save** the workbook.

---

## Submission Checklist

- [ ] Table named **Orders** with a `LineTotal` column and a Total Row (before converting)
- [ ] East-only total typed in H2, with the label `East Total` in H1
- [ ] Filter cleared — all 8 orders show
- [ ] Sorted by **Region (A–Z)**, then **LineTotal (Largest to Smallest)**
- [ ] Table **converted back to a range** (no filter arrows, no Table Design tab)
- [ ] Saved as `LastName_Excel03B.xlsx`

**Turn in** `LastName_Excel03B.xlsx` to the class dropbox.
