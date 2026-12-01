# Excel Lesson 02: Manage Data Cells and Ranges
## Task 02b (Graded Performance Task)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Before You Start

This is a **performance task** covering **Objectives 2.3 and 2.4** — named ranges and visual summaries — plus a little review of 2.1/2.2. You'll be graded on what you build in Excel.

- Open Excel → **Blank workbook**.
- Save immediately as `LastName_Excel02b.xlsx`.
- Save often with **Ctrl+S**.

**Total: 25 points.** Point values are shown next to each task.

---

## Part 1: Type the Sample Data

Type this exactly, starting in cell **A1**.

| A | B | C | D |
|---|---|---|---|
| Store | Jan | Feb | Mar |
| Akron | 1200 | 1450 | 1310 |
| Medina | 980 | 1020 | 1500 |
| Wooster | 1600 | 1580 | 1620 |
| Brunswick | 750 | 890 | 1010 |
| Strongsville | 1340 | 1290 | 1400 |

Save as `LastName_Excel02b.xlsx`.

---

## Part 2: Your Tasks

### Setup and Review (2.1 / 2.2)

1. **(2 pts)** In **E1** type `Q1 Total`. In **E2** type `=SUM(B2:D2)` and fill it down to **E6**.
2. **(2 pts)** Insert a **row above row 1** and type the title `First Quarter Sales` in the new **A1**. **Merge & Center** it across **A1:E1**.
3. **(2 pts)** Apply a **Comma** or **Currency** number format (no decimals) to all the sales numbers and totals.

### 2.3 — Named Ranges

4. **(3 pts)** Select the **Q1 Total** values (E3:E7 after the row insert) and, using the **Name Box**, define a named range called `QuarterTotals`.
5. **(3 pts)** In an empty cell below the data (label it `Company Total` in the cell to its left), enter `=SUM(QuarterTotals)`.
6. **(2 pts)** Open the **Name Manager** (**Ctrl+F3**) and confirm `QuarterTotals` is listed with the correct range. (Nothing to change — just verify it exists.)

### 2.4 — Summarize Data Visually

7. **(3 pts)** Add a **Sparkline** (Line) for each store showing the Jan–Feb–Mar trend. Put them in column **F** next to each store's row. Set the correct **Data Range** for each row.
8. **(3 pts)** Select the **Q1 Total** column values and apply **Data Bars** (any gradient fill).
9. **(3 pts)** Select the three month columns (Jan/Feb/Mar values) and apply a **3-color Color Scale**.
10. **(2 pts)** Add a **Highlight Cells Rule → Greater Than** to the month values so any value over **1400** is filled green.

---

## Submission Checklist

- [ ] Typed the sample data exactly and saved as `LastName_Excel02b.xlsx`
- [ ] Built the **Q1 Total** formula and filled it down
- [ ] Inserted a title row and **Merged & Centered** `First Quarter Sales`
- [ ] Applied a **number format** to the sales figures
- [ ] Defined the named range **QuarterTotals** with the **Name Box**
- [ ] Used `=SUM(QuarterTotals)` for the company total
- [ ] Verified the name in **Name Manager (Ctrl+F3)**
- [ ] Added a **Sparkline** for every store row
- [ ] Applied **Data Bars** to the totals
- [ ] Applied a **Color Scale** to the month columns
- [ ] Added a **Highlight Cells → Greater Than 1400** rule
- [ ] Saved the finished file and submitted it
