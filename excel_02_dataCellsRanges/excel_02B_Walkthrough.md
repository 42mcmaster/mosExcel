# Excel Lesson 2B: Named Ranges and Visual Summaries
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers named ranges (2.3) and showing data visually with sparklines and conditional formatting (2.4). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

When you finish, do **Task 2B**.

---

## Part 1 — Open Your Walkthrough File

1. Open `Excel02_Snacks.xlsx` from your student folder (you saved it at the end of Lesson 2A).

**If you were absent:** do Parts 1–4 of the Lesson 2A Walkthrough first (this part needs the Total column from Part 4), then come back here. Some answers may look different from your classmates' — that's OK.

**YOUR ANSWER:** What is the file name? _______________________

---

## Part 2 — Named Ranges (Objective 2.3)

### Step A: Define a name with the Name Box

1. Select **G4:G8** (the Totals).
2. Click in the **Name Box** (left of the formula bar, where it says the cell address).
3. Type `SalesTotals` and press **Enter**.

**What to notice** — Click any other cell, then open the **Name Box** drop-down and pick **SalesTotals** — Excel jumps to and selects your range.

### Step B: Reference the name in a formula

1. Click an empty cell like **B10**. Type `Grand Total:` in **A10**.
2. In **B10** type `=SUM(SalesTotals)` and press **Enter**.

**What to notice** — The formula reads like a sentence. It still works even if you insert rows inside the range.

### Step C: Name Manager

1. **Formulas → Defined Names → Name Manager** (**Ctrl+F3**).
2. Confirm `SalesTotals` is listed with its range. Close the dialog.

**YOUR ANSWER:** What value did `=SUM(SalesTotals)` return? ____________________

---

## Part 3 — Summarize Data Visually (Objective 2.4)

### Step A: Sparklines

1. Widen column **H** a little. Click **H4**.
2. **Insert → Sparklines → Line**.
3. In the dialog, set **Data Range** to `D4:F4` and **Location Range** to `$H$4` → **OK**.
4. Copy **H4** down to **H8** with the fill handle.

**What to notice** — Each cell now holds a tiny line chart of that person's Jan–Feb–Mar trend. On the **Sparkline** tab, check **High Point** and **Low Point** to add markers.

### Step B: Data Bars

1. Select **G4:G8** (Totals).
2. **Home → Styles → Conditional Formatting ▾ → Data Bars** → pick a **Gradient Fill** bar.

**What to notice** — The biggest total gets the longest bar. Instant comparison, no chart needed.

### Step C: Color Scales

1. Select **D4:F8** (the monthly numbers).
2. **Conditional Formatting ▾ → Color Scales** → pick **Green-Yellow-Red**.

### Step D: Icon Sets

1. Keep **D4:F8** selected — actually first clear the color scale: **Conditional Formatting ▾ → Clear Rules → Clear Rules from Selected Cells**.
2. Re-select **D4:F8** → **Conditional Formatting ▾ → Icon Sets** → pick a **3 Arrows** set.

**What to notice** — Up/side/down arrows split the range into thirds. Choose the icon set that tells your story best.

### Step E: Highlight Cells Rule

1. Select **D4:F8**. **Conditional Formatting ▾ → Clear Rules → Clear Rules from Selected Cells** (so we start clean).
2. Re-select **D4:F8** → **Conditional Formatting ▾ → Highlight Cells Rules → Greater Than...**
3. Type `150` → choose **Green Fill with Dark Green Text** → **OK**.

**What to notice** — Every value above 150 turns green. Change a number to 200 and watch it recolor instantly.

### Step F: Manage and remove rules

1. **Conditional Formatting ▾ → Manage Rules...**
2. In **Show formatting rules for:** pick **This Worksheet** to see every rule at once.
3. Delete the **Greater Than** rule, then close.

**YOUR ANSWER:** How many conditional formatting rules were listed for this worksheet? ____________________

---

## Part 4 — Save Your Walkthrough File

1. Press **Ctrl + S**. Make sure the file is named `Excel02_Snacks.xlsx`.

---

## Completion Checklist

- [ ] Defined the named range **SalesTotals** and used it in `=SUM(SalesTotals)`
- [ ] Opened **Name Manager** (Ctrl+F3)
- [ ] Inserted **Sparklines**
- [ ] Applied **Data Bars**, **Color Scales**, and **Icon Sets**
- [ ] Added a **Highlight Cells** rule and opened **Manage Rules**
- [ ] Saved `Excel02_Snacks.xlsx`
