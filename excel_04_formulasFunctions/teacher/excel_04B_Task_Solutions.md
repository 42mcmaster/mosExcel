# Excel Lesson 4B: IF, COUNT, and Dynamic Array Functions
## TEACHER KEY — Task 4B
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **5 points**. Grade the finished `.xlsx`.

**Fast-grade tip:** Press **Ctrl + `** to see the formulas, then turn it off. Look for the blue spill borders at A17, G17, and K17.

---

## Answer Key

| # | Task | How to check / expected result |
|---|------|--------------------------------|
| 1 | IF | G2:G6 = `=IF(E2>=$J$2,"Met Goal","Below Goal")`: Met, Below, Met, Below, Met. |
| 2 | COUNTA | B12 = **5**. |
| 3 | COUNT | B13 = **5**. |
| 4 | COUNTBLANK | B14 = `=COUNTBLANK(H2:H6)` = **3** (Notes typed in H3 and H5 only). |
| 5 | SORT | A17 = `=SORT(A2:E6,5,-1)`. Spill order: Lena, Priya, Ava, Marcus, Diego. |
| 6 | UNIQUE | G17 = `=UNIQUE(B2:B6)`. Spill: East, West, South. |
| 7 | RANDBETWEEN | I17 = `=RANDBETWEEN(1,100)` — any whole number 1–100 (it changes every time the sheet recalculates). |
| 8 | SEQUENCE | K17 = `=SEQUENCE(5)`. Spill: 1, 2, 3, 4, 5. |
| 9 | Save | Filename `LastName_Excel04B.xlsx`. |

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

- **`#SPILL!` error** → something is typed in the cells where the results need to go. Clear those cells. (Items 5, 6, 8)
- **IF not locked** (`J2` instead of `$J$2`) → rows 3–6 compare to empty cells and all say Met Goal. (Item 1)
- **Text in IF without quotes** → `#NAME?` error. (Item 1)
- **SORT used `1` instead of `-1`** → lowest Sales first. (Item 5)
- **Ava shows Met Goal** — that's right. Her Sales is exactly 3000, and `>=` counts it.
