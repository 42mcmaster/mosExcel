# Excel Lesson 04: Perform Operations with Formulas and Functions
## DIY Challenge (Optional)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## The Challenge: Build a Formula-Driven Mini-Gradebook or Budget

Pick ONE project and build it from scratch with live formulas — no starter file. You decide the content; the requirements decide the skills. Every number on your sheet must be **calculated by a formula**, not typed by hand.

**Option A — Mini-Gradebook:** track 6 students across at least 4 assignments.
**Option B — Monthly Budget:** track your income and at least 8 expenses.

This is optional practice. It is not graded, but doing it is the fastest way to feel ready for the graded tasks and the MOS exam.

---

## Requirements (both options)

Your workbook must use ALL of the following. Aim for real, working formulas:

**References**
- Use at least one **absolute reference** ($) for a value that every row shares — a tax rate, a total-points value, or a budget goal in one cell.
- Create at least one **named range** and use it in a formula (e.g., name a cell `Goal` or `TaxRate`).

**Math & counting**
- Use **SUM**, **AVERAGE**, **MAX**, and **MIN** somewhere on the sheet.
- Use **COUNT**, **COUNTA**, and **COUNTBLANK** to summarize your data (e.g., how many assignments turned in, how many blanks).

**Decisions**
- Use an **IF()** formula to label rows — Pass/Fail, Over/Under budget, or On Track/Behind.

**Dynamic arrays**
- Use **SORT()** to rank your list highest-to-lowest.
- Use **UNIQUE()** on a column that has repeats (categories, sports, expense types).

**Text**
- Build an **ID or email** for each person/row using at least two text functions (**LEFT/MID/RIGHT**, **UPPER/LOWER**, **CONCAT** or **TEXTJOIN**).

---

## Stretch Goals (Extra Credit Vibes)

- Use **SEQUENCE()** to auto-number your rows or build a week/day column.
- Use **RANDBETWEEN()** to generate sample scores or a random "student of the week."
- Turn your data into a real **Excel Table** and use a **structured reference** like `=SUM(Grades[Total])`.
- Nest functions: build an email with `=LOWER(CONCAT(LEFT(A2,1),B2,"@mccc.edu"))`.
- Add a **mixed reference** ($A1 or A$1) in a small multiplication or projection grid.

---

## Tips

- Every formula starts with **=**. If it shows as text, you forgot it.
- Press **F4** to lock a reference instead of typing dollar signs.
- Leave empty space below/right of SORT and UNIQUE so they can **spill**.
- Save early, save often: **Ctrl+S**.

---

## Submission Note

This challenge is optional and ungraded. If you want feedback, save your file as `LastName_Excel04_DIY.xlsx` and drop it in the **Excel 04 — DIY (Optional)** folder in the LMS. Your teacher may feature strong examples in class. Even if you don't submit, building this once will make the graded Task A and Task B feel easy.
