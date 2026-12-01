# Excel Lesson 03: Manage Tables and Table Data
## DIY Challenge (Optional)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

Finished the two graded tasks and want more? This optional challenge pushes every Domain 3 skill at once. It's ungraded practice, but it's exactly the kind of thing the MOS exam throws at you.

## The Scenario

You run the concession stand for the school's home games. Build a table that tracks what sold at each game and use it to answer real questions.

## Build the data

Open a new workbook, save it as `Lastname_Excel03_DIY.xlsx`, and type this starting in **A1**:

| Game    | Item     | Category | Price | QtySold |
|---------|----------|----------|-------|---------|
| Game1   | Popcorn  | Snack    | 3     | 40      |
| Game1   | Water    | Drink    | 2     | 55      |
| Game1   | Nachos   | Snack    | 5     | 22      |
| Game2   | Soda     | Drink    | 3     | 48      |
| Game2   | Popcorn  | Snack    | 3     | 35      |
| Game2   | Pretzel  | Snack    | 4     | 18      |
| Game3   | Water    | Drink    | 2     | 60      |
| Game3   | Soda     | Drink    | 3     | 51      |
| Game3   | Nachos   | Snack    | 5     | 27      |

## Your Challenge

1. Convert the range to a **Table** and name it **`Concessions`**.
2. Apply any **Medium** table style.
3. Add a new column titled **`Revenue`**. Use a **structured-reference** formula so each row shows `Price × QtySold`. (Hint: `=[@Price]*[@QtySold]`.)
4. Turn on the **Total Row**. Set **Revenue → Sum** and **QtySold → Sum**.
5. **Sort** the table by **Category (A-Z)**, then by **Revenue (Largest to Smallest)**.
6. **Filter** to show only the **Snack** category. Write down the Revenue total that SUBTOTAL now shows for snacks only.
7. Clear the filter.
8. **Convert the table back to a range**, then take a screenshot.

## Stretch goals (pick one)

- Add a **Banded Columns** effect, then remove it.
- Use a **Number Filter** to show only rows where **QtySold is greater than 40**.
- Add a second Total-Row summary using **Average** on the Price column, and explain in one sentence why the average didn't change when you filtered.

## Submission note

This challenge is **optional and ungraded**, but if you'd like feedback, submit `Lastname_Excel03_DIY.xlsx` to the **Excel 03 DIY** drop box and add a one-line comment telling me your **Snacks-only Revenue total** from step 6. I'll check your structured-reference formula and your sort order.
