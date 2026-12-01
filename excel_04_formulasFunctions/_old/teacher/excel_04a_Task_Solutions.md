# Excel Lesson 04: Perform Operations with Formulas and Functions
## Task 04a — SOLUTION KEY (References, Math, Count & IF)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Summary

**Total: 50 points.** Award full points only when the result is produced by the CORRECT formula (not typed by hand). Students may use a named range OR an absolute reference where either is allowed — both are correct. Check the formula bar to confirm a real formula is present.

---

## Expected Formulas by Cell

| Cell | Expected Formula | Result |
|---|---|---|
| E2 | `=C2*D2` | 3000 |
| E3 | `=C3*D3` | 2125 |
| E4 | `=C4*D4` | 5250 |
| E5 | `=C5*D5` | 1000 |
| E6 | `=C6*D6` | 4375 |
| F2 | `=E2*CommRate` or `=E2*$J$1` | 240 |
| F3 | `=E3*CommRate` or `=E3*$J$1` | 170 |
| F4 | `=E4*CommRate` or `=E4*$J$1` | 420 |
| F5 | `=E5*CommRate` or `=E5*$J$1` | 80 |
| F6 | `=E6*CommRate` or `=E6*$J$1` | 350 |
| G2 | `=IF(E2>=$J$2,"Met Goal","Below Goal")` | Met Goal |
| G3 | `=IF(E3>=$J$2,"Met Goal","Below Goal")` | Below Goal |
| G4 | `=IF(E4>=$J$2,"Met Goal","Below Goal")` | Met Goal |
| G5 | `=IF(E5>=$J$2,"Met Goal","Below Goal")` | Below Goal |
| G6 | `=IF(E6>=$J$2,"Met Goal","Below Goal")` | Met Goal |
| B8 | `=SUM(E2:E6)` | 15750 |
| B9 | `=AVERAGE(E2:E6)` | 3150 |
| B10 | `=MAX(E2:E6)` | 5250 |
| B11 | `=MIN(E2:E6)` | 1000 |
| B12 | `=COUNTA(A2:A6)` | 5 |
| B13 | `=COUNT(C2:C6)` | 4 (after C4 deleted) / 5 (if restored) |
| B14 | `=COUNTBLANK(C2:C6)` | 1 (after C4 deleted) / 0 (if restored) |

> Sales math check: Ava 120×25=3000, Marcus 85×25=2125, Lena 210×25=5250, Diego 40×25=1000, Priya 175×25=4375. Total = 15750, Average = 3150.
> Goal is 3000. Met Goal: Ava (3000, exactly meets with `>=`), Lena (5250), Priya (4375). Below Goal: Marcus (2125), Diego (1000).
> Note on Task 10: after deleting C4, COUNT(C2:C6)=4 and COUNTBLANK(C2:C6)=1. Lena's Sales in E4 then becomes 0 (blank Units), which is acceptable — the task's focus is the count formulas.

---

## Step-by-Step Answer Key

### Task 1 — Sales relative reference (6 pts)
- `=C2*D2` in E2, filled down. Each row references its OWN Units and Price.
- Grading: 6 pts if all five use a filled relative formula. Deduct 3 if values are typed by hand.

### Task 2 — Name the rate (4 pts)
- J1 named `CommRate` via the Name Box (verify in **Formulas → Name Manager**).
- Grading: 4 pts if the name exists and points to J1.

### Task 3 — Commission absolute/named (8 pts)
- `=E2*CommRate` OR `=E2*$J$1`, filled down; the rate cell does not shift.
- Grading: 8 pts if commission is correct AND the rate stayed locked (check F6 = `=E6*CommRate` or `=E6*$J$1`). Deduct 4 if they used plain `J1` and lower rows broke.

### Task 4 — IF status (8 pts)
- `=IF(E2>=$J$2,"Met Goal","Below Goal")`, filled down.
- Correct labels: Ava Met, Marcus Below, Lena Met, Diego Below, Priya Met.
- Grading: 8 pts correct labels with J2 locked. Deduct 4 if `>` used instead of `>=` (Ava would flip to Below). Deduct 4 if J2 not locked and lower rows misread.

### Task 5 — SUM (4 pts)
- `=SUM(E2:E6)` = 15750. Grading: 4 pts.

### Task 6 — AVERAGE (4 pts)
- `=AVERAGE(E2:E6)` = 3150. Grading: 4 pts.

### Task 7 — MAX and MIN (6 pts)
- `=MAX(E2:E6)` = 5250; `=MIN(E2:E6)` = 1000. Grading: 3 pts each.

### Task 8 — COUNTA (4 pts)
- `=COUNTA(A2:A6)` = 5. Grading: 4 pts.

### Task 9 — COUNT (4 pts)
- `=COUNT(C2:C6)` = 4 after C4 deleted (or 5 if restored). Grading: 4 pts if COUNT (numbers only) is used.

### Task 10 — COUNTBLANK (2 pts)
- Deletes C4, then `=COUNTBLANK(C2:C6)` = 1. Grading: 2 pts if COUNTBLANK reflects the blank.

---

## Point Checklist (50 total)

- [ ] Task 1 — Sales relative refs filled (6)
- [ ] Task 2 — CommRate named range (4)
- [ ] Task 3 — Commission via named/absolute, rate locked (8)
- [ ] Task 4 — IF Met/Below Goal against $J$2 (8)
- [ ] Task 5 — SUM total (4)
- [ ] Task 6 — AVERAGE (4)
- [ ] Task 7 — MAX and MIN (6)
- [ ] Task 8 — COUNTA reps (4)
- [ ] Task 9 — COUNT unit entries (4)
- [ ] Task 10 — COUNTBLANK reflects deleted cell (2)

**Common student errors:** typing results instead of formulas; using `>` instead of `>=` in the IF (Ava's exactly-3000 flips); forgetting to lock the rate/goal so filled-down rows point at empty cells; confusing COUNT (numbers only) with COUNTA (anything) — COUNT on the names column would return 0; naming the range with a space (rejected by Excel).
