# Excel Lesson 04: Perform Operations with Formulas and Functions
## Task 04a — References, Math, Count & IF (Graded Performance Task)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Overview

This is a graded performance task covering Objectives 4.1 and 4.2: relative/absolute references, named ranges, the math functions (SUM, AVERAGE, MAX, MIN), the counting functions (COUNT, COUNTA, COUNTBLANK), and conditional logic with IF. You will build a working sales/commission sheet. Points are awarded for each formula that produces the correct result — the answer must be **calculated**, not typed by hand.

**Points: 50**

---

## Before You Start

1. Open Excel and create a **Blank workbook**.
2. Save it immediately as `LastName_Excel04a.xlsx` (use your real last name).
3. Rename **Sheet1** to `Sales` by double-clicking the tab.
4. Read all tasks before you begin so you know the finished target.

---

## Starting Sample Content

Type the following EXACTLY into your worksheet. Press **Tab** to move across a row, **Enter** to drop to the next row. Do not add extra spaces.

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

Complete every task in order. Every result must come from a formula.

1. **Sales (relative reference).** In **E2**, calculate Sales as Units × Price: `=C2*D2`. Fill the formula down through **E6**. Confirm each row multiplies its own Units and Price.

2. **Name the rate.** Click **J1**, then use the **Name Box** to name it `CommRate`. (Type `CommRate` in the Name Box and press Enter.)

3. **Commission (absolute reference or named range).** In **F2**, calculate commission as Sales × the rate. Use EITHER the named range — `=E2*CommRate` — OR an absolute reference `=E2*$J$1` (press **F4** to lock it). Fill down through **F6**. The rate cell must NOT shift as you copy.

4. **Status with IF.** In **G2**, use IF to compare each rep's Sales against the Sales Goal in **J2**: `=IF(E2>=$J$2, "Met Goal", "Below Goal")`. Fill down through **G6**. (Lock J2 with F4 so it stays put.)

5. **Team totals — SUM.** In **A8** type `Total Sales`. In **B8** calculate the sum of all Sales: `=SUM(E2:E6)`.

6. **Team average — AVERAGE.** In **A9** type `Average Sales`. In **B9**: `=AVERAGE(E2:E6)`.

7. **Best and worst — MAX and MIN.** In **A10** type `Top Sales`, and in **B10**: `=MAX(E2:E6)`. In **A11** type `Lowest Sales`, and in **B11**: `=MIN(E2:E6)`.

8. **Count the reps — COUNTA.** In **A12** type `# Reps`, and in **B12** count the rep names: `=COUNTA(A2:A6)`.

9. **Count numeric entries — COUNT.** In **A13** type `# Unit Entries`, and in **B13**: `=COUNT(C2:C6)`.

10. **Find the gaps — COUNTBLANK.** First **delete** the value in **C4** (Lena's Units) to create a blank. In **A14** type `# Missing`, and in **B14**: `=COUNTBLANK(C2:C6)`. It should show **1**. (Leave C4 blank for grading, or restore it and note that COUNTBLANK would then show 0 — your teacher will tell you which.)

Save your file when finished.

---

## Submission Checklist

- [ ] File saved as `LastName_Excel04a.xlsx`
- [ ] E2:E6 calculate Sales with a relative reference (`=C2*D2` filled down)
- [ ] J1 named `CommRate` via the Name Box
- [ ] F2:F6 calculate commission using the named range OR an absolute `$J$1`
- [ ] G2:G6 use IF to show "Met Goal" / "Below Goal" against `$J$2`
- [ ] B8 uses SUM for Total Sales
- [ ] B9 uses AVERAGE for Average Sales
- [ ] B10 uses MAX and B11 uses MIN
- [ ] B12 uses COUNTA (# reps), B13 uses COUNT (# unit entries)
- [ ] B14 uses COUNTBLANK and reflects the deleted C4
- [ ] File submitted to the LMS **Excel 04a** folder

**Reminder:** If copying a formula breaks it (it starts pointing at empty cells), you needed an **absolute** reference — click the cell in the formula bar and press **F4** to add the `$` locks.
