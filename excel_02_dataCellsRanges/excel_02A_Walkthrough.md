# Excel Lesson 2A: Fill, Paste, and Format Cells
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers moving and filling data (2.1) and formatting cells and ranges (2.2). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

Open Excel and create a **Blank workbook** before you begin.

When you finish, do **Task 2A**.

---

## Part 1 — Type the Starting Data

1. In cell **A1**, type: `Snack Bar Sales`
2. Starting in **A3**, type these column headers across row 3:

   | A3 | B3 | C3 | D3 | E3 | F3 |
   |----|----|----|----|----|----|
   | Full Name | Item | Jan | Feb | Mar | Total |

3. Type this data starting in **A4** (type names exactly, with one space):

   | Full Name | Item | Jan | Feb | Mar |
   |---|---|---|---|---|
   | Ryan McMaster | Water | 120 | 95 | 140 |
   | Ava Delgado | Chips | 60 | 88 | 45 |
   | Marcus Lee | Cookie | 210 | 175 | 260 |
   | Priya Nair | Water | 75 | 110 | 90 |
   | Jordan Ruiz | Chips | 130 | 130 | 130 |

4. Press **Ctrl+S** and save as `Excel02_Snacks.xlsx`.

**What to notice** — The title in A1 spills across empty cells to its right. It isn't centered yet — we'll fix that in Part 4.

**YOUR ANSWER:** How many data rows did you enter (not counting the header)? ____

---

## Part 2 — Auto Fill and Flash Fill (Objective 2.1)

### Step A: Auto Fill a month series

We need a helper area. We'll build it below the table, then delete it later.

1. Click **A12** and type `Week 1`.
2. Grab the **fill handle** — the tiny square at the bottom-right corner of A12.
3. **Drag** down to **A16** and release.

**What to notice** — Excel fills **Week 2, Week 3, Week 4, Week 5**. It recognized the pattern from one cell.

4. Click the **Auto Fill Options** button that appeared at the bottom-right of the fill.

**YOUR ANSWER:** List two options you see in that menu: ____________________

### Step B: Auto Fill a number series

1. In **B12** type `5`, in **B13** type `10`.
2. Select **B12:B13** together.
3. Drag the fill handle down to **B16**.

**What to notice** — Excel continues **15, 20, 25** — it saw the step of 5. One cell alone would just *copy*; two cells teach it the *pattern*.

### Step C: Flash Fill to split a name

1. Click **G3** and type the header `First`.
2. Click **G4** and type `Ryan` (just the first name from A4).
3. Click **G5** and start typing `Ava` — a **gray preview** of all the first names appears.
4. Press **Enter** to accept.

**What to notice** — If no preview shows, click **G5** and press **Ctrl+E** to force Flash Fill.

5. Now do last names: **H3** = `Last`, **H4** = `McMaster`, then **H5** press **Ctrl+E**.

**What to notice** — **Flash Fill** recognized the *pattern* ("first word / last word") from your example. This is different from Auto Fill, which copies or continues a series.

**YOUR ANSWER:** In one sentence, what is the difference between Flash Fill and Auto Fill? ____________________

---

## Part 3 — Insert, Delete, and Paste Special (Objective 2.1)

### Step A: Insert a column

1. Right-click the **column B** header (the letter B) → **Insert**.
2. A new blank column appears at B. In **B3** type `Grade`.
3. Fill grades down **B4:B8**: `11`, `11`, `12`, `11`, `12`.

**What to notice** — Columns insert to the **left** of the one you right-clicked. Everything to the right shifted over — your Item data is now in column C.

### Step B: Insert rows

1. Select row headers **6 and 7** (click 6, Shift+click 7).
2. Right-click → **Insert**.

**What to notice** — **Two** blank rows appear *above* row 6, because you selected two rows. Undo this with **Ctrl+Z** — we don't need them.

### Step C: Paste Special — Values only

1. Click any Total cell — let's build one. In **G4** type `=D4+E4+F4` and press **Enter**. (Those are the Jan/Feb/Mar cells after the column shift.)
2. Copy **G4** with **Ctrl+C**.
3. Click **I4**. Go to **Home → Clipboard → Paste ▾ → Paste Special...** (or **Ctrl+Alt+V**).
4. Choose **Values** → **OK**.

**What to notice** — I4 shows the *number*, not the formula. Click I4 and look at the formula bar — it's a plain value. If you now deleted G4, I4 wouldn't break.

**YOUR ANSWER:** What appears in the formula bar when you click I4? ____________________

5. Clean up: delete the helper cells. Select **A12:B16**, press **Delete**. Select columns **G, H, I** helper data if you added extras — leave your main table intact (A3 headers, data through F).

> Reset checkpoint: Your table should have headers in row 3 (**Full Name, Grade, Item, Jan, Feb, Mar, Total**) and 5 data rows (4–8).

---

## Part 4 — Format Cells and Ranges (Objective 2.2)

### Step A: Merge & Center the title

1. Select **A1 through G1** (drag across).
2. **Home → Alignment → Merge & Center**.

**What to notice** — The six cells became one, and *Snack Bar Sales* is centered over the whole table. Only the value from A1 survived.

### Step B: Build the Total column with a formula, then format

1. In **G4** type `=SUM(D4:F4)` and press **Enter**.
2. Copy **G4** down to **G8** (fill handle, drag).

### Step C: Number formats

1. Select **D4:G8** (all the sales numbers and totals).
2. **Home → Number** group → click the **Comma Style** button ( **,** ).
3. Click **Decrease Decimal** twice so there are no decimals.

**What to notice** — The numbers now show thousands separators (e.g., **1,000**) but the stored values didn't change.

### Step D: Format Cells dialog — currency, the precise way

1. Keep **D4:G8** selected. Press **Ctrl+1** to open **Format Cells**.
2. On the **Number** tab, click **Currency**, set **Decimal places** to `0`, symbol `$` → **OK**.

**What to notice** — **Ctrl+1** is the master dialog. Every format lives here across six tabs.

### Step E: Wrap text and alignment on headers

1. Select the header row **A3:G3**.
2. **Home → Alignment → Wrap Text**.
3. Still selected: click **Center** (horizontal) and **Middle Align** (vertical) in the **Alignment** group.
4. **Home → Font → Bold** (or **Ctrl+B**).

**What to notice** — Header text now centers and wraps if a column is narrow, and the row auto-grew taller.

### Step F: Cell Styles

1. Click the merged title **A1**.
2. **Home → Styles → Cell Styles ▾ → Heading 1**.
3. Select **A3:G3** → **Cell Styles ▾ → Accent1** (or any accent you like).

### Step G: Format Painter

1. Click a nicely formatted number cell, say **G4**.
2. **Home → Clipboard → Format Painter**.
3. Drag across **G4:G8** — actually let's paint onto a fresh spot: click **Format Painter**, then click an empty cell like **I3** to see the look copy over. Then **Ctrl+Z** to undo the test.

**What to notice** — Format Painter copies the *look*, never the *value*. Double-click it to paint many places; press **Esc** to stop.

### Step H: Clear formatting

1. Click any empty practice cell, apply a bold red fill from **Home → Font → Fill Color**.
2. With that cell selected: **Home → Editing → Clear ▾ → Clear Formats**.

**What to notice** — The formatting is gone but any text stays. **Clear All** would remove both.

**YOUR ANSWER:** Which Clear option keeps your data but removes the color? ____________________

---

## Part 5 — Save Your Walkthrough File

1. Press **Ctrl + S**. Make sure the file is named `Excel02_Snacks.xlsx`. You will use this same file in the next lesson.

---

## Completion Checklist

- [ ] Typed the starting data and saved as `Excel02_Snacks.xlsx`
- [ ] Used **Auto Fill** for a text series and a number series
- [ ] Used **Flash Fill** (Ctrl+E) to split first and last names
- [ ] Inserted a column and inserted rows; undid the extra rows
- [ ] Used **Paste Special → Values**
- [ ] **Merged & Centered** the title
- [ ] Applied **Comma** and **Currency** number formats (used **Ctrl+1**)
- [ ] Applied **Wrap Text** and centered the headers
- [ ] Applied a **Cell Style** and used **Format Painter**
- [ ] Used **Clear Formats**
- [ ] Saved `Excel02_Snacks.xlsx`
