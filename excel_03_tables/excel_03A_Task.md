# Excel Lesson 3A: Build a Table
## Graded Task 3A — Build and Total a Team Table
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Before You Start

This is a **graded, performance-based** task. It covers the same skills as the Lesson 3A Walkthrough. If you get stuck, use your Study Guide or look back at the Walkthrough.

- Open Excel and create a **Blank workbook**.
- Save it as `LastName_Excel03A.xlsx` (use your real last name).
- Save often with **Ctrl + S**.

**Point value:** 5 points.

---

## Part 1: Type This Sample Data

Type the following **exactly**, starting in cell **A1**. Use **Tab** to move right and **Enter** to go to the next row.

| Player   | Team    | Position | Points | Rebounds |
|----------|---------|----------|--------|----------|
| Alvarez  | Falcons | Guard    | 18     | 4        |
| Kim      | Hawks   | Center   | 12     | 11       |
| Osei     | Falcons | Forward  | 22     | 7        |
| Petrov   | Wolves  | Guard    | 9      | 3        |
| Nguyen   | Hawks   | Forward  | 15     | 8        |
| Brown    | Wolves  | Center   | 6      | 13       |
| Silva    | Falcons | Guard    | 25     | 5        |
| Duval    | Hawks   | Forward  | 14     | 6        |

Cell A1 must be `Player`. Row 2 begins with `Alvarez`.

---

## Part 2: Your Tasks

Do these in order.

1. Turn the range **A1:E9** into an **Excel Table**. Make sure **"My table has headers"** is checked.
2. Rename the table to **`Roster`**.
3. Apply any **Medium** table style.
4. Add a new record by **auto-expanding** the table. In the first empty row below the table, type: `Reyes` → `Wolves` → `Guard` → `20` → `2`
5. Add a new column. In **F1** type **`Total`**. In **F2** enter the structured-reference formula `=[@Points]+[@Rebounds]`. Excel should fill it down the whole column by itself.
6. Remove **Brown's** row the correct way, using **Delete → Table Rows**.
7. In **Table Style Options**, turn on **First Column**.
8. Turn on the **Total Row**. Set the **Points** total to **Sum** and the **Rebounds** total to **Average**.
9. **Save** the workbook.

---

## Submission Checklist

- [ ] Data is a real **Table** (filter arrows and the Table Design tab show up)
- [ ] Table is named **Roster** with a Medium style
- [ ] Reyes row added by auto-expand
- [ ] `Total` column uses `=[@Points]+[@Rebounds]`
- [ ] Brown's row removed with Delete → Table Rows
- [ ] First Column turned on
- [ ] Total Row shows **Sum** on Points and **Average** on Rebounds
- [ ] Saved as `LastName_Excel03A.xlsx`

**Turn in** `LastName_Excel03A.xlsx` to the class dropbox.
