# Excel Lesson 02: Manage Data Cells and Ranges
## DIY Task (Optional Challenge)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Why Do This?

The graded tasks give you steps to follow. This one gives you a *goal* and lets you figure out the path. That's exactly what the MOS exam and real jobs feel like. Do this if you want extra practice or a challenge grade.

---

## The Challenge: Build a "Video Game Sales Tracker"

You run a small game shop. Build a one-page workbook that a manager could glance at and understand in five seconds.

### Step 1 — Type this raw data

Start in **A1** on a blank sheet. Type it exactly (names in one column, on purpose):

| A | B | C | D |
|---|---|---|---|
| Player | Units_Q1 | Units_Q2 | Units_Q3 |
| Sam Carter | 45 | 60 | 52 |
| Dana Cross | 88 | 74 | 95 |
| Leo Park | 30 | 41 | 38 |
| Mia Flynn | 102 | 99 | 120 |
| Owen Diaz | 67 | 70 | 66 |

### Step 2 — Make it do all of this

You choose the ribbon paths — no step-by-step hand-holding.

1. Add a **title** in a row above the data: `Video Game Sales Tracker`. **Merge & Center** it across all the columns and give it the **Title** or **Heading 1** cell style.
2. Use **Flash Fill** to split `Player` into two new columns, **First** and **Last**.
3. Add a **Total** column that uses `=SUM()` across Q1–Q3 for each player.
4. **Name** the Total range `GameTotals`. In a cell below, use `=SUM(GameTotals)` for a grand total, labeled clearly.
5. Apply a **number format** of your choice to the quarter and total numbers (comma or currency), with no decimals.
6. Add a **Sparkline** (Line or Column) for each player showing the Q1–Q3 trend.
7. Apply **Data Bars** to the Total column.
8. Add a **Color Scale** to the three quarter columns.
9. **Bold**, **wrap**, and **center** the header row.
10. Use **Format Painter** at least once and a **cell style** at least once.

### Step 3 — Stretch goals (pick at least one)

- Add a **Highlight Cells Rule** that turns any quarter value over 90 green.
- Use a **custom number format** (Ctrl+1 → Custom) so totals show like `1,000 units`.
- Add a second sheet, **group** both sheets, and type a shared footer note on both at once — then **ungroup**.

---

## Submission Note

Save your file as `LastName_Excel02_DIY.xlsx` and submit it in the class drop folder. In a text cell at the bottom of the sheet (or a short comment in the submission), list **which stretch goal(s)** you completed. This is optional but earns challenge credit — partial attempts still count, so turn in whatever you finish.
