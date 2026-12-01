# Excel Lesson 04: Perform Operations with Formulas and Functions
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

You are going to build one workbook that exercises every Domain 4 skill. By the end you will have a working mini-gradebook that adds, averages, ranks, decides pass/fail, and even builds student emails out of raw text — all with live formulas. Follow every step. Type each formula exactly as shown, including the **=** sign. When you see **YOUR ANSWER:**, write what Excel actually shows so your teacher can check your work.

Open Excel and start a **Blank workbook**. Save it right now as `LastName_Excel04_Walkthrough.xlsx` (**File → Save As**). Rename **Sheet1** to `Grades` by double-clicking the tab at the bottom.

---

## Part 1 — Type the Starter Data

1. Click cell **A1** and type these headers, pressing **Tab** to move right:

```
A1: Student   B1: Test1   C1: Test2   D1: Test3   E1: Total   F1: Average
```

2. Click **A2** and type the data below. Press **Tab** across a row, then **Enter** to drop to the next row (Excel returns you to column A automatically):

```
Ava       88   95   79
Marcus    72   68   80
Lena      100  91   85
Diego     55   60   58
Priya     90   93   97
```

3. In cell **H1** type `Tax Demo`, and in **H2** type `Pass Line`, and in **I2** type `60`. You will use this cell later as a locked reference.

**What to notice:** Column A holds text (names); columns B–D hold numbers. Excel right-aligns numbers and left-aligns text automatically — that is your clue about which is which.

**YOUR ANSWER:** How can you tell, just by looking, that the scores are numbers and the names are text? __________________

---

## Part 2 — Relative References (SUM across a row)

1. Click cell **E2**.
2. Type exactly: `=SUM(B2:D2)` and press **Enter**.
3. Click **E2** again. Point at the small green square at its bottom-right corner (the **fill handle**) and **double-click** it to copy the formula down through E6.
4. Click **E3** and look at the formula bar.

**What to notice:** E2 says `=SUM(B2:D2)` but E3 automatically says `=SUM(B3:D3)`. The reference **shifted** as you copied it down. That is a **relative reference** doing its job.

**YOUR ANSWER:** What formula is now in cell **E5**, and what total does it show? __________________

---

## Part 3 — AVERAGE, MAX, MIN

1. Click **F2** and type `=AVERAGE(B2:D2)` then **Enter**. Double-click the fill handle to copy F2 down through F6.
2. Click **A8** and type `Class High`. In **B8** type `=MAX(E2:E6)` and press **Enter**.
3. Click **A9** and type `Class Low`. In **B9** type `=MIN(E2:E6)` and press **Enter**.
4. Click **A10** and type `Class Average`. In **B10** type `=AVERAGE(E2:E6)` and press **Enter**.

**What to notice:** MAX found the biggest total, MIN the smallest, and AVERAGE the mean of the five totals. Every one updates the instant you change a score.

**YOUR ANSWER:** What number appears in **B8** (Class High) and whose total is it? __________________

---

## Part 4 — Absolute Reference with the F4 Key

You will compute how many points each student is ABOVE the pass line (60), which lives in **I2**.

1. Click cell **G1** and type `Above Pass`.
2. Click **G2**. Type `=F2-` (do not press Enter yet).
3. Now click cell **I2**. The formula shows `=F2-I2`.
4. Press the **F4** key ONCE. The reference becomes `=F2-$I$2`. Press **Enter**.
5. Double-click the fill handle on G2 to copy down through G6.
6. Click **G4** and read the formula bar.

**What to notice:** G4 reads `=F4-$I$2`. The `F4` part shifted (relative), but `$I$2` stayed locked because you pressed F4 to add the dollar signs. If you had left it as plain `I2`, copying down would have wrongly pointed at I3, I4 (which are empty).

**YOUR ANSWER:** What does the **F4** key do to a reference, and what formula is in **G4**? __________________

---

## Part 5 — Name a Range and Use It

1. Click cell **I2** (the pass line, 60).
2. Click in the **Name Box** — the small box on the LEFT end of the formula bar that currently shows "I2".
3. Type `PassLine` and press **Enter**. You just named the cell.
4. Click **H4** and type `Named Test`. In **I4** type `=I2*PassLine` — wait, instead type this to prove the name works: `=PassLine+0` and press **Enter**. It should show **60**.

**What to notice:** `PassLine` now refers to cell I2 anywhere in the workbook, and it acts like an absolute reference automatically — no dollar signs needed. Click the Name Box drop-down arrow to see your name listed.

**YOUR ANSWER:** What is one advantage of writing `PassLine` instead of `$I$2` in a formula? __________________

---

## Part 6 — IF() for Pass/Fail

1. Click cell **H1**... actually use column **J**. Click **J1** and type `Result`.
2. Click **J2**. Type exactly: `=IF(F2>=PassLine, "Pass", "Fail")` and press **Enter**.
3. Double-click the fill handle to copy J2 down through J6.

**What to notice:** Diego's average is below 60, so his cell reads **Fail**; everyone else reads **Pass**. The text answers are in quotation marks; the comparison uses `>=` (greater than or equal to). Because you used the named range `PassLine`, the test compares against 60 for every row.

**YOUR ANSWER:** What result appears for **Diego** in J5, and why? __________________

---

## Part 7 — COUNT, COUNTA, and COUNTBLANK

1. First, empty one cell to test with: click **C4** (Diego's Test2, currently 60) and press **Delete**. Leave it blank for this step.
2. Click **A12** and type `# Numbers`. In **B12** type `=COUNT(B2:D6)` and press **Enter**.
3. Click **A13** and type `# Filled`. In **B13** type `=COUNTA(A2:A6)` and press **Enter**.
4. Click **A14** and type `# Blanks`. In **B14** type `=COUNTBLANK(B2:D6)` and press **Enter**.

**What to notice:** COUNT looked at 15 score cells but found only 14 numbers (you blanked one). COUNTA counted all 5 names (text counts). COUNTBLANK found the 1 empty cell you created.

5. Click **C4** and type `60` again to restore Diego's score.

**YOUR ANSWER:** With one score cell blank, what did **COUNT** (B12) show, and what did **COUNTBLANK** (B14) show? __________________

---

## Part 8 — SORT() the Class by Total

1. Click cell **A16** and type `Ranked`.
2. Click **A17**. Type exactly: `=SORT(A2:E6, 5, -1)` and press **Enter**.

**What to notice:** A whole block of results **spills** down and to the right, with a light blue border around it. The `5` means sort by the 5th column (Total), and `-1` means descending (highest first). You typed ONE formula and it filled a whole grid. Priya and Lena should be near the top.

**YOUR ANSWER:** Which student landed in the FIRST row of your sorted list, and what does the `-1` control? __________________

---

## Part 9 — UNIQUE() on a List

1. Click cell **D16** and type these sports going down, one per cell, D16 through D22: `Soccer`, `Track`, `Soccer`, `Swim`, `Track`, `Soccer`, `Swim`.
2. Click cell **F16** and type `Sports:`.
3. Click **F17**. Type exactly: `=UNIQUE(D16:D22)` and press **Enter**.

**What to notice:** The result spills down showing each sport only ONCE: Soccer, Track, Swim. Duplicates are gone. Change any cell in D16:D22 and watch the unique list update itself.

**YOUR ANSWER:** How many rows did UNIQUE return, and which three sports? __________________

---

## Part 10 — Generate Data: RANDBETWEEN and SEQUENCE

1. Click cell **H16** and type `Random`. In **H17** type `=RANDBETWEEN(1,100)` and press **Enter**. A random number 1–100 appears.
2. Press the **F9** key twice and watch the number change each time (F9 recalculates the sheet).
3. Click cell **J16** and type `Seq`. In **J17** type `=SEQUENCE(5,1,10,5)` and press **Enter**.

**What to notice:** RANDBETWEEN gives a fresh random whole number each recalculation. SEQUENCE spilled five numbers — 10, 15, 20, 25, 30 — because you asked for 5 rows, starting at 10, stepping by 5.

**YOUR ANSWER:** What five numbers did **SEQUENCE(5,1,10,5)** produce? __________________

---

## Part 11 — Build a New Sheet for Text Functions

1. Click the **+** next to your sheet tabs to add a new sheet. Rename it `Text`.
2. On the Text sheet, type these headers in row 1: **A1:** `First`  **B1:** `Last`  **C1:** `ID`.
3. Type this data starting in A2:

```
Ava       Reyes     SE1-1042-JR
Marcus    Okafor    SE1-2087-JR
Lena      Nguyen    SE1-3391-SR
```

**What to notice:** The ID has three parts separated by hyphens: a program code, a 4-digit number, and a grade level. You will pull those apart next.

---

## Part 12 — LEFT, RIGHT, and MID

1. Click **D1** and type `Program`. In **D2** type `=LEFT(C2,3)` and press **Enter**. Fill down to D4.
2. Click **E1** and type `Number`. In **E2** type `=MID(C2,5,4)` and press **Enter**. Fill down to E4.
3. Click **F1** and type `Level`. In **F2** type `=RIGHT(C2,2)` and press **Enter**. Fill down to F4.

**What to notice:** LEFT grabbed the first 3 characters (`SE1`), MID grabbed 4 characters starting at position 5 (`1042`), and RIGHT grabbed the last 2 (`JR`). You parsed a code into three clean pieces.

**YOUR ANSWER:** For Lena's ID `SE1-3391-SR`, what did MID(C4,5,4) return, and what did RIGHT(C4,2) return? __________________

---

## Part 13 — UPPER, LOWER, and LEN

1. Click **G1** and type `ID Upper`. In **G2** type `=UPPER(C2)` and press **Enter**. Fill down.
2. Click **H1** and type `ID Length`. In **H2** type `=LEN(C2)` and press **Enter**. Fill down.

**What to notice:** UPPER forced everything to capitals (it was already caps here, so it stays the same — try it on a lowercase name to see it work). LEN counted the characters in the ID, including the two hyphens.

**YOUR ANSWER:** What number did **LEN(C2)** return for `SE1-1042-JR`? (Count the hyphens too.) __________________

---

## Part 14 — CONCAT and TEXTJOIN to Build Emails

1. Click **I1** and type `Email`.
2. Click **I2**. Type exactly: `=LOWER(CONCAT(LEFT(A2,1), B2, "@mccc.edu"))` and press **Enter**. Fill down to I4.
3. Click **J1** and type `Full ID`. Click **J2** and type: `=TEXTJOIN("-", TRUE, A2, B2, F2)` and press **Enter**. Fill down.

**What to notice:** The email formula took the first letter of the first name, glued on the last name and the domain, then forced it all lowercase → `areyes@mccc.edu`. TEXTJOIN stitched First, Last, and Level together with a hyphen between each piece automatically.

**YOUR ANSWER:** What email did the formula build for **Marcus Okafor**? __________________

---

## Completion Checklist

- [ ] Typed the starter gradebook data on the **Grades** sheet
- [ ] Used **=SUM** with a relative reference and filled it down
- [ ] Used **AVERAGE**, **MAX**, and **MIN**
- [ ] Built an **absolute reference** ($I$2) using the **F4** key
- [ ] Created a **named range** (PassLine) and used it in a formula
- [ ] Wrote an **IF()** pass/fail formula and filled it down
- [ ] Used **COUNT**, **COUNTA**, and **COUNTBLANK**
- [ ] Used **SORT()** to rank the class and saw the spill range
- [ ] Used **UNIQUE()** to de-duplicate a sports list
- [ ] Generated data with **RANDBETWEEN** and **SEQUENCE**
- [ ] Parsed an ID with **LEFT**, **MID**, and **RIGHT**
- [ ] Used **UPPER** and **LEN**
- [ ] Built emails with **CONCAT**/**LOWER** and IDs with **TEXTJOIN**
- [ ] Saved the file as LastName_Excel04_Walkthrough.xlsx

When every box is checked, save and submit. You just performed all of MO-210 Domain 4.
