# Excel Lesson 4B: IF, COUNT, and Dynamic Array Functions
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers IF, the COUNT functions, SORT, UNIQUE, RANDBETWEEN, and SEQUENCE (4.2). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

When you finish, do **Task 4B**.

---

## Part 1 — Open Your Walkthrough File

1. Open `LastName_Excel04_Walkthrough.xlsx` from your student folder (you saved it at the end of Lesson 4A).

**If you were absent:** do Parts 1, 2, 3, and 5 of the Lesson 4A Walkthrough first (type the data, build the Total and Average columns, and make the PassLine named range), then come back here. Some answers may look different from your classmates' — that's OK.

**YOUR ANSWER:** What is the file name? _______________________

---

## Part 2 — IF() for Pass/Fail

1. Click cell **H1**... actually use column **J**. Click **J1** and type `Result`.
2. Click **J2**. Type exactly: `=IF(F2>=PassLine, "Pass", "Fail")` and press **Enter**.
3. Double-click the fill handle to copy J2 down through J6.

**What to notice:** Diego's average is below 60, so his cell reads **Fail**; everyone else reads **Pass**. The text answers are in quotation marks; the comparison uses `>=` (greater than or equal to). Because you used the named range `PassLine`, the test compares against 60 for every row.

**YOUR ANSWER:** What result appears for **Diego** in J5, and why? __________________

---

## Part 3 — COUNT, COUNTA, and COUNTBLANK

1. First, empty one cell to test with: click **C4** (Diego's Test2, currently 60) and press **Delete**. Leave it blank for this step.
2. Click **A12** and type `# Numbers`. In **B12** type `=COUNT(B2:D6)` and press **Enter**.
3. Click **A13** and type `# Filled`. In **B13** type `=COUNTA(A2:A6)` and press **Enter**.
4. Click **A14** and type `# Blanks`. In **B14** type `=COUNTBLANK(B2:D6)` and press **Enter**.

**What to notice:** COUNT looked at 15 score cells but found only 14 numbers (you blanked one). COUNTA counted all 5 names (text counts). COUNTBLANK found the 1 empty cell you created.

5. Click **C4** and type `60` again to restore Diego's score.

**YOUR ANSWER:** With one score cell blank, what did **COUNT** (B12) show, and what did **COUNTBLANK** (B14) show? __________________

---

## Part 4 — SORT() the Class by Total

1. Click cell **A16** and type `Ranked`.
2. Click **A17**. Type exactly: `=SORT(A2:E6, 5, -1)` and press **Enter**.

**What to notice:** A whole block of results **spills** down and to the right, with a light blue border around it. The `5` means sort by the 5th column (Total), and `-1` means descending (highest first). You typed ONE formula and it filled a whole grid. Priya and Lena should be near the top.

**YOUR ANSWER:** Which student landed in the FIRST row of your sorted list, and what does the `-1` control? __________________

---

## Part 5 — UNIQUE() on a List

1. Click cell **D16** and type these sports going down, one per cell, D16 through D22: `Soccer`, `Track`, `Soccer`, `Swim`, `Track`, `Soccer`, `Swim`.
2. Click cell **F16** and type `Sports:`.
3. Click **F17**. Type exactly: `=UNIQUE(D16:D22)` and press **Enter**.

**What to notice:** The result spills down showing each sport only ONCE: Soccer, Track, Swim. Duplicates are gone. Change any cell in D16:D22 and watch the unique list update itself.

**YOUR ANSWER:** How many rows did UNIQUE return, and which three sports? __________________

---

## Part 6 — Generate Data: RANDBETWEEN and SEQUENCE

1. Click cell **H16** and type `Random`. In **H17** type `=RANDBETWEEN(1,100)` and press **Enter**. A random number 1–100 appears.
2. Press the **F9** key twice and watch the number change each time (F9 recalculates the sheet).
3. Click cell **J16** and type `Seq`. In **J17** type `=SEQUENCE(5,1,10,5)` and press **Enter**.

**What to notice:** RANDBETWEEN gives a fresh random whole number each recalculation. SEQUENCE spilled five numbers — 10, 15, 20, 25, 30 — because you asked for 5 rows, starting at 10, stepping by 5.

**YOUR ANSWER:** What five numbers did **SEQUENCE(5,1,10,5)** produce? __________________

---

## Part 7 — Save Your Walkthrough File

1. Press **Ctrl + S**. Make sure the file is named `LastName_Excel04_Walkthrough.xlsx`. You will use this same file in the next lesson.

---

## Completion Checklist

- [ ] Wrote an **IF()** pass/fail formula and filled it down
- [ ] Used **COUNT**, **COUNTA**, and **COUNTBLANK**
- [ ] Used **SORT()** to rank the class and saw the spill range
- [ ] Used **UNIQUE()** to de-duplicate a sports list
- [ ] Generated data with **RANDBETWEEN** and **SEQUENCE**
- [ ] Saved `LastName_Excel04_Walkthrough.xlsx`
