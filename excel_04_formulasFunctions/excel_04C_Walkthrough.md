# Excel Lesson 4C: Text Functions
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers the text functions LEFT, RIGHT, MID, UPPER, LOWER, LEN, CONCAT, and TEXTJOIN (4.3). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

When you finish, do **Task 4C**.

---

## Part 1 — Open Your Walkthrough File

1. Open `LastName_Excel04_Walkthrough.xlsx` from your student folder (you saved it at the end of Lesson 4B).

**If you were absent:** create a Blank workbook, save it as `LastName_Excel04_Walkthrough.xlsx`, and start at Part 2. This lesson uses a new sheet, so you don't need the earlier work.

**YOUR ANSWER:** What is the file name? _______________________

---

## Part 2 — Build a New Sheet for Text Functions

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

## Part 3 — LEFT, RIGHT, and MID

1. Click **D1** and type `Program`. In **D2** type `=LEFT(C2,3)` and press **Enter**. Fill down to D4.
2. Click **E1** and type `Number`. In **E2** type `=MID(C2,5,4)` and press **Enter**. Fill down to E4.
3. Click **F1** and type `Level`. In **F2** type `=RIGHT(C2,2)` and press **Enter**. Fill down to F4.

**What to notice:** LEFT grabbed the first 3 characters (`SE1`), MID grabbed 4 characters starting at position 5 (`1042`), and RIGHT grabbed the last 2 (`JR`). You parsed a code into three clean pieces.

**YOUR ANSWER:** For Lena's ID `SE1-3391-SR`, what did MID(C4,5,4) return, and what did RIGHT(C4,2) return? __________________

---

## Part 4 — UPPER, LOWER, and LEN

1. Click **G1** and type `ID Upper`. In **G2** type `=UPPER(C2)` and press **Enter**. Fill down.
2. Click **H1** and type `ID Length`. In **H2** type `=LEN(C2)` and press **Enter**. Fill down.

**What to notice:** UPPER forced everything to capitals (it was already caps here, so it stays the same — try it on a lowercase name to see it work). LEN counted the characters in the ID, including the two hyphens.

**YOUR ANSWER:** What number did **LEN(C2)** return for `SE1-1042-JR`? (Count the hyphens too.) __________________

---

## Part 5 — CONCAT and TEXTJOIN to Build Emails

1. Click **I1** and type `Email`.
2. Click **I2**. Type exactly: `=LOWER(CONCAT(LEFT(A2,1), B2, "@mccc.edu"))` and press **Enter**. Fill down to I4.
3. Click **J1** and type `Full ID`. Click **J2** and type: `=TEXTJOIN("-", TRUE, A2, B2, F2)` and press **Enter**. Fill down.

**What to notice:** The email formula took the first letter of the first name, glued on the last name and the domain, then forced it all lowercase → `areyes@mccc.edu`. TEXTJOIN stitched First, Last, and Level together with a hyphen between each piece automatically.

**YOUR ANSWER:** What email did the formula build for **Marcus Okafor**? __________________

---

## Part 6 — Save Your Walkthrough File

1. Press **Ctrl + S**. Make sure the file is named `LastName_Excel04_Walkthrough.xlsx`.

---

## Completion Checklist

- [ ] Parsed an ID with **LEFT**, **MID**, and **RIGHT**
- [ ] Used **UPPER** and **LEN**
- [ ] Built emails with **CONCAT**/**LOWER** and IDs with **TEXTJOIN**
- [ ] Saved `LastName_Excel04_Walkthrough.xlsx`
