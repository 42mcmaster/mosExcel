# Excel Lesson 4B: IF, COUNT, and Dynamic Array Functions
## Graded Task 4B — Status, Counts, and Lists
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Before You Start

This is a **graded, performance-based** task. It covers the same skills as the Lesson 4B Walkthrough. Every answer must come from a **formula**, not typed by hand.

1. Open your `LastName_Excel04A.xlsx` file from Task 4A.
2. Use **Save As** to save a new copy named `LastName_Excel04B.xlsx`. Do all of the work below in this new copy.

**If you were absent for Task 4A:** do Task 4A first (it is short), then continue here.

**Point value:** 5 points.

---

## Part 1: Add a Notes Column

In **H1** type `Notes`. In **H3** type `New hire`. In **H5** type `On leave`. Leave **H2**, **H4**, and **H6** empty.

---

## Part 2: Your Tasks

Complete every task in order, on the `Sales` sheet.

1. **IF.** In **G2**, compare each rep's Sales to the Sales Goal in **J2**: `=IF(E2>=$J$2, "Met Goal", "Below Goal")`. Fill down through **G6**.
2. **COUNTA.** In **A12** type `# Reps`. In **B12**: `=COUNTA(A2:A6)`.
3. **COUNT.** In **A13** type `# Unit Entries`. In **B13**: `=COUNT(C2:C6)`.
4. **COUNTBLANK.** In **A14** type `# No Notes`. In **B14**: `=COUNTBLANK(H2:H6)`. It should show **3**.
5. **SORT.** In **A16** type `Ranked by Sales`. In **A17**, sort the reps from highest to lowest Sales: `=SORT(A2:E6, 5, -1)`. The results spill into A17:E21.
6. **UNIQUE.** In **G16** type `Regions`. In **G17**, list each region only once: `=UNIQUE(B2:B6)`.
7. **RANDBETWEEN.** In **I16** type `Lucky Number`. In **I17**, make a random whole number from 1 to 100: `=RANDBETWEEN(1,100)`.
8. **SEQUENCE.** In **K16** type `Rep #`. In **K17**, number the five reps: `=SEQUENCE(5)`. The results spill into K17:K21.
9. **Save** the workbook.

---

## Submission Checklist

- [ ] Notes column typed in H1:H6 (three cells empty)
- [ ] IF formulas in G2:G6 using a locked `$J$2`
- [ ] COUNTA, COUNT, and COUNTBLANK in B12:B14
- [ ] SORT spill starting in A17
- [ ] UNIQUE spill starting in G17
- [ ] RANDBETWEEN in I17
- [ ] SEQUENCE spill starting in K17
- [ ] Saved as `LastName_Excel04B.xlsx`

**Turn in** `LastName_Excel04B.xlsx` to the class dropbox.
