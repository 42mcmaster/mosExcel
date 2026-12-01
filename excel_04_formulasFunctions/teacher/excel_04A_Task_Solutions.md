# Excel Lesson 4A: References and Basic Math
## TEACHER KEY — Task 4A
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **5 points**. Grade the finished `.xlsx`.

**Fast-grade tip:** Press **Ctrl + `** (Show Formulas) to see every formula at once. Check that F3 still points at `CommRate` or `$J$1`, then turn Show Formulas off and check B8:B11.

---

## Answer Key

| # | Task | How to check / expected result |
|---|------|--------------------------------|
| 1 | Sales | E2:E6 are `=C2*D2` (relative): 3000, 2125, 5250, 1000, 4375. |
| 2 | Name `CommRate` | **Formulas → Name Manager** shows `CommRate` = J1. |
| 3 | Commission | F2:F6 use `CommRate` or `$J$1`: 240, 170, 420, 80, 350. |
| 4 | SUM | B8 = `=SUM(E2:E6)` = **15,750**. |
| 5 | AVERAGE | B9 = `=AVERAGE(E2:E6)` = **3,150**. |
| 6 | MAX and MIN | B10 = **5,250**; B11 = **1,000**. |
| 7 | Save | Filename `LastName_Excel04A.xlsx`. |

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

- **Commission not locked** (`=E2*J1`) → the reference slides down (J2, J3, …), so F3:F6 show wrong numbers. F3 would be 2125 × 3000. (Item 3)
- **Typed numbers** instead of formulas → check the formula bar.
- **MAX/MIN on the wrong column** (Units instead of Sales).
