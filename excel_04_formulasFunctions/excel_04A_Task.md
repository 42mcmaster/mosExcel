# Excel Lesson 4A: References and Basic Math
## Graded Task 4A — Sales and Commission Sheet
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Before You Start

This is a **graded, performance-based** task. It covers the same skills as the Lesson 4A Walkthrough. Every answer must come from a **formula**, not typed by hand.

1. Open Excel and create a **Blank workbook**.
2. Save it as `LastName_Excel04A.xlsx` (use your real last name).
3. Rename **Sheet1** to `Sales`.

**Point value:** 5 points.

---

## Part 1: Type This Sample Data

Type the following **exactly**. Press **Tab** to move across a row and **Enter** to drop to the next row.

```
A1: Rep       B1: Region   C1: Units   D1: Price   E1: Sales   F1: Commission   G1: Status
A2: Ava       East         120         25
A3: Marcus    West         85          25
A4: Lena      East         210         25
A5: Diego     South        40          25
A6: Priya     West         175         25
```

Now type these helper cells:

```
I1: Commission Rate   J1: 0.08
I2: Sales Goal        J2: 3000
```

**Note:** The commission rate (8%) lives in **J1**, and the sales goal ($3000) lives in **J2**. Every rep uses these SAME two cells — a perfect job for absolute references or named ranges.

---

## Part 2: Your Tasks

Complete every task in order.

1. **Sales (relative reference).** In **E2**, calculate Sales as Units × Price: `=C2*D2`. Fill it down through **E6**.
2. **Name the rate.** Click **J1** and use the **Name Box** to name it `CommRate`.
3. **Commission (absolute reference or named range).** In **F2**, calculate Sales × the rate. Use EITHER `=E2*CommRate` OR `=E2*$J$1` (press **F4** to lock it). Fill down through **F6**. The rate cell must NOT shift as you copy.
4. **SUM.** In **A8** type `Total Sales`. In **B8**: `=SUM(E2:E6)`.
5. **AVERAGE.** In **A9** type `Average Sales`. In **B9**: `=AVERAGE(E2:E6)`.
6. **MAX and MIN.** In **A10** type `Top Sales` and in **B10**: `=MAX(E2:E6)`. In **A11** type `Lowest Sales` and in **B11**: `=MIN(E2:E6)`.
7. **Save** the workbook. **Keep this file** — you will use it in Task 4B.

---

## Submission Checklist

- [ ] Sales formulas in E2:E6 (relative reference)
- [ ] `CommRate` named range on J1
- [ ] Commission formulas in F2:F6 use `CommRate` or `$J$1`
- [ ] Total, Average, Top, and Lowest Sales in B8:B11 (all formulas)
- [ ] Saved as `LastName_Excel04A.xlsx`

**Turn in** `LastName_Excel04A.xlsx` to the class dropbox.
