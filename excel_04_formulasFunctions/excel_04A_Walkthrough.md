# Excel Lesson 4A: References and Basic Math
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers cell references (4.1) and the SUM, AVERAGE, MAX, and MIN functions (4.2). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

Open Excel and start a **Blank workbook**. Save it right now as `LastName_Excel04_Walkthrough.xlsx` (**File → Save As**). Rename **Sheet1** to `Grades` by double-clicking the tab at the bottom.

When you finish, do **Task 4A**.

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
4. Click **H4** and type `Named Test`. In **I4** type `=PassLine+0` and press **Enter** to prove the name works. It should show **60**.

**What to notice:** `PassLine` now refers to cell I2 anywhere in the workbook, and it acts like an absolute reference automatically — no dollar signs needed. Click the Name Box drop-down arrow to see your name listed.

**YOUR ANSWER:** What is one advantage of writing `PassLine` instead of `$I$2` in a formula? __________________

---

## Part 6 — Save Your Walkthrough File

1. Press **Ctrl + S**. Make sure the file is named `LastName_Excel04_Walkthrough.xlsx`. You will use this same file in the next lesson.

---

## Completion Checklist

- [ ] Typed the starter gradebook data on the **Grades** sheet
- [ ] Used **=SUM** with a relative reference and filled it down
- [ ] Used **AVERAGE**, **MAX**, and **MIN**
- [ ] Built an **absolute reference** ($I$2) using the **F4** key
- [ ] Created a **named range** (PassLine) and used it in a formula
- [ ] Saved `LastName_Excel04_Walkthrough.xlsx`
