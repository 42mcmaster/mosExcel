# Excel Lesson 03: Manage Tables and Table Data
## Graded Task 03b — Modify, Sort, and Convert a Table
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

This is a **performance task**. You will DO the skills in the real Excel app. Task 03b leans on **modifying** tables (columns, structured references), **multi-column sorting**, and **converting a table back to a range**.

**Total: 25 points**

---

## Before You Start

- [ ] Open Microsoft 365 Excel and create a **Blank workbook**.
- [ ] Save it as **`Lastname_Firstname_Excel03b.xlsx`**.
- [ ] Type the sample data yourself, then perform the tasks in order.
- [ ] Save often with **Ctrl + S**.

---

## Part 1: Type this sample data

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

1. **(3 pts)** Convert the range into an **Excel Table** (Ctrl + T). Confirm **"My table has headers"** is checked.

2. **(2 pts)** Rename the table to **`Orders`**.

3. **(4 pts)** Add a new column. In the empty header cell to the right of `Quantity` (cell **F1**), type **`LineTotal`**. Then in **F2** create a **structured-reference** formula that multiplies this row's UnitPrice by this row's Quantity:
   `=[@UnitPrice]*[@Quantity]`
   Excel should fill it down the whole column automatically.

4. **(3 pts)** Insert a table row: right-click the **Order 1005** row → **Insert → Table Rows Above**. In the new blank row type:
   `1009` → `North` → `Notebook` → `4` → `60`
   (The LineTotal formula should fill in on its own.)

5. **(3 pts)** Remove a row the correct way: right-click any cell in the **Order 1008** row → **Delete → Table Rows**.

6. **(4 pts)** Turn on the **Total Row** and set the **LineTotal** column to **Sum**.

7. **(4 pts)** Open the **Data tab → Sort** dialog and sort by **two** columns:
   - **Sort by: Region — A to Z**
   - **Then by: LineTotal — Largest to Smallest**
   Click OK.

8. **(2 pts)** **Convert the table back to a range** (Table Design → Convert to Range → Yes).

---

## Submission Checklist

- [ ] File saved as `Lastname_Firstname_Excel03b.xlsx`
- [ ] Data was made into a Table named **Orders**
- [ ] `LineTotal` column added with the `=[@UnitPrice]*[@Quantity]` structured reference
- [ ] Order 1009 row inserted with Table Rows Above
- [ ] Order 1008 row removed with Delete → Table Rows
- [ ] Total Row shows **Sum** on LineTotal
- [ ] Sorted by **Region (A-Z)** then **LineTotal (Largest to Smallest)**
- [ ] Table **converted back to a range** (no more filter arrows / Table Design tab)
- [ ] File uploaded to the **Excel 03b** drop box
