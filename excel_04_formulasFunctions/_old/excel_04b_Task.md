# Excel Lesson 04: Perform Operations with Formulas and Functions
## Task 04b — Text Functions (Graded Performance Task)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Overview

This is a graded performance task covering Objective 4.3: the text functions. You will take a list of raw employee records and parse the ID codes, standardize case, measure length, and build clean email addresses — all with formulas. You will also use SORT and UNIQUE (4.2) on the results. Every output must be **calculated** by a formula, not typed.

**Points: 50**

---

## Before You Start

1. Open Excel and create a **Blank workbook**.
2. Save it immediately as `LastName_Excel04b.xlsx`.
3. Rename **Sheet1** to `Staff` by double-clicking the tab.
4. Read all tasks first so you know the finished target.

---

## Starting Sample Content

Type the following EXACTLY. Press **Tab** across a row, **Enter** for the next row. The ID follows the pattern **DEPT-####-LOCATION** (3-letter department, 4-digit number, 3-letter location).

```
A1: First    B1: Last     C1: ID
A2: Ava      Reyes        MKT-1042-CLE
A3: Marcus   Okafor       ENG-2087-COL
A4: Lena     Nguyen       MKT-3391-CLE
A5: Diego    Santos       FIN-4410-AKR
A6: Priya    Kapoor       ENG-5578-COL
```

**Note:** Each ID has three parts separated by hyphens. You will pull each part out, standardize it, and reassemble new values from it.

---

## Part 2: Your Tasks

Complete every task in order. Every result must come from a formula.

1. **Department — LEFT.** In **D1** type `Dept`. In **D2** extract the first 3 characters of the ID: `=LEFT(C2,3)`. Fill down through **D6**.

2. **ID Number — MID.** In **E1** type `IDNum`. In **E2** extract the 4 digits starting at position 5: `=MID(C2,5,4)`. Fill down through **E6**.

3. **Location — RIGHT.** In **F1** type `Location`. In **F2** extract the last 3 characters: `=RIGHT(C2,3)`. Fill down through **F6**.

4. **Uppercase the last name — UPPER.** In **G1** type `LastUpper`. In **G2**: `=UPPER(B2)`. Fill down. (Reyes → REYES.)

5. **ID length — LEN.** In **H1** type `IDLength`. In **H2** count the characters in the full ID: `=LEN(C2)`. Fill down. (Each should be 12.)

6. **Build the email — CONCAT + LOWER.** In **I1** type `Email`. In **I2** build a lowercase email as *first initial + last name + @mccc.edu*: `=LOWER(CONCAT(LEFT(A2,1), B2, "@mccc.edu"))`. Fill down. (Ava Reyes → areyes@mccc.edu.)

7. **Build a badge code — TEXTJOIN.** In **J1** type `Badge`. In **J2** join the Department, ID number, and Location with a hyphen between each, using the parts you already extracted: `=TEXTJOIN("-", TRUE, D2, E2, F2)`. Fill down. (Should rebuild MKT-1042-CLE.)

8. **Unique departments — UNIQUE.** In **L1** type `Departments`. In **L2** list each department once: `=UNIQUE(D2:D6)`. It should spill MKT, ENG, FIN.

9. **Sort the staff — SORT.** In **N1** type `Sorted by Last`. In **N2** sort the First/Last columns alphabetically by last name: `=SORT(A2:B6, 2, 1)`. It should spill the five people ordered by last name (Kapoor, Nguyen, Okafor, Reyes, Santos).

Save your file when finished.

---

## Submission Checklist

- [ ] File saved as `LastName_Excel04b.xlsx`
- [ ] D2:D6 use LEFT to pull the 3-letter Dept
- [ ] E2:E6 use MID to pull the 4-digit IDNum
- [ ] F2:F6 use RIGHT to pull the 3-letter Location
- [ ] G2:G6 use UPPER on the last name
- [ ] H2:H6 use LEN and show 12 for each ID
- [ ] I2:I6 build lowercase emails with CONCAT + LEFT + LOWER (areyes@mccc.edu)
- [ ] J2:J6 rebuild the badge with TEXTJOIN and a hyphen delimiter
- [ ] L2 uses UNIQUE and spills MKT, ENG, FIN
- [ ] N2 uses SORT to order the staff by last name ascending
- [ ] File submitted to the LMS **Excel 04b** folder

**Reminder:** Character positions start at **1**, and hyphens count as characters — that's why MID starts at position **5** to reach the digits in `MKT-1042-CLE`.
