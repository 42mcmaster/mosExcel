---
marp: true
theme: default
paginate: true
size: 16:9
header: 'Excel MO-210 — Lesson 03: Manage Tables and Table Data'
footer: 'Medina County Career Center'
---

# Excel Lesson 03: Manage Tables and Table Data
## Slides
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

# Manage Tables and Table Data

**MO-210 Domain 3**

- 3.1 Create and format tables
- 3.2 Modify tables
- 3.3 Filter and sort table data

By the end of this lesson you will turn a plain block of data into a real **Excel Table** — and make it filter, sort, and total itself.

---

## Sub-Lesson 03a: Range vs. Table — the big idea

# A range is just cells. A Table is a smart object.

**A plain range** is any block of cells (like A1:D10). Excel does not know it is one connected thing.

**An Excel Table** is a defined object with a name, a header row, and built-in superpowers: filter buttons, banded rows, a Total Row, and auto-expansion.

**WHY it matters:** the MOS exam and real jobs both expect you to know when data is "just cells" versus a true Table.

---

## Sub-Lesson 03a: Range vs. Table — the big idea

# How to tell them apart on screen

When your cursor is inside a **Table**, you will see:

- **Filter drop-down arrows** in the header row
- A blue-ish styled look with **banded rows**
- The **Table Design** tab appears on the ribbon (only when a table cell is selected)

A plain range has **none** of these. No Table Design tab = not a table.

**WHY:** The Table Design tab is your proof. If you do not see it, you have a range.

---

## Sub-Lesson 03a: Create a Table from a range

# 3.1 — Create an Excel Table (the main way)

**WHAT:** Turn a cell range into a Table.

**WHERE:** Click any cell in your data → **Insert** tab → **Tables** group → **Table**.

**Shortcut:** `Ctrl + T` (or `Ctrl + L`).

- The **Create Table** dialog opens and guesses your range.
- Check **"My table has headers."**
- Click **OK**.

**WHY:** `Ctrl + T` is the fastest, most exam-ready way to make a table.

---

## Sub-Lesson 03a: Create a Table — the details

# Watch the "My table has headers" box

**What the checkbox does:**

- **Checked** → Excel uses your top row as column titles.
- **Unchecked** → Excel adds generic titles: *Column1, Column2, …*

**What to notice:** Excel highlights the range it detected with a marching-ants border. Make sure it grabbed all your data before clicking OK.

**WHY:** Getting headers right now saves you from renaming columns later.

---

## Sub-Lesson 03a: Name your Table

# Every Table gets a name — use a good one

**WHERE:** Click inside the table → **Table Design** tab → **Properties** group → **Table Name** box (far left).

- Default names are **Table1, Table2, …** — not helpful.
- Type something meaningful: `SalesData`, `Roster`, `Inventory`.
- Press **Enter**.

**Rules:** no spaces, must start with a letter.

**WHY:** The name is used in **structured references** (formulas like `=SUM(Inventory[Qty])`).

---

## Sub-Lesson 03a: Apply a Table Style

# 3.1 — Apply table styles

**WHAT:** Change the color/look of the whole table at once.

**WHERE:** Click inside the table → **Table Design** tab → **Table Styles** group → click the **More** arrow (▽) to open the full gallery → pick a style.

- Styles are grouped **Light, Medium, Dark**.
- **Hover** to live-preview before clicking.

**WHY:** One click restyles the entire table — no manual cell coloring needed.

---

## Sub-Lesson 03a: Convert a Table back to a range

# 3.1 — Convert a Table to a normal range

**WHAT:** Remove the "table" behavior but keep the data and its look.

**WHERE:** Click inside the table → **Table Design** tab → **Tools** group → **Convert to Range** → click **Yes**.

**What to notice:**

- Filter arrows disappear.
- The Table Design tab disappears.
- The **colors stay** (they become plain formatting).

**WHY:** Sometimes a form or feature needs a plain range, not a table.

---

## Sub-Lesson 03b: Add and remove rows and columns

# 3.2 — Add a row by typing below the table

**WHAT:** Grow the table.

**WHERE (easiest):** Click the **last cell** of the last column and press **Tab**, OR just start typing in the **first empty row directly below** the table.

- The table **auto-expands** to include the new row.

**WHY:** Tables grow themselves — new data below/beside is pulled in automatically. A plain range will not do this.

---

## Sub-Lesson 03b: Add and remove rows and columns

# 3.2 — Add a column and insert rows

**Add a column:** type a heading in the **empty cell to the right** of the last column → the table absorbs it. Or **Table Design** has no button for this — you type.

**Insert a row in the middle:** right-click a cell → **Insert** → **Table Rows Above**.

**Insert a column:** right-click → **Insert** → **Table Columns to the Left**.

**WHY:** Right-click Insert respects the table's boundaries; regular sheet inserts can miss.

---

## Sub-Lesson 03b: Add and remove rows and columns

# 3.2 — Remove (delete) rows and columns

**WHERE:** Right-click a cell in the row/column → **Delete** → **Table Rows** *or* **Table Columns**.

**What to notice:** "Table Rows" deletes **only inside the table**, leaving other sheet data alone.

**Careful:** Pressing the keyboard **Delete** key only clears contents — it does **not** remove the row from the table.

**WHY:** Use Delete → Table Rows to truly shrink the table.

---

## Sub-Lesson 03b: Table Style Options

# 3.2 — Configure table style options (checkboxes)

**WHERE:** Click inside the table → **Table Design** tab → **Table Style Options** group.

These check-boxes toggle table features:

- **Header Row** — show/hide the titles + filter arrows
- **Total Row** — add a summary row at the bottom
- **Banded Rows** — alternating row shading
- **First / Last Column** — bold the edge columns
- **Banded Columns** — alternating column shading
- **Filter Button** — show/hide the drop-down arrows

**WHY:** These are pure on/off switches — memorize where they live.

---

## Sub-Lesson 03b: The Total Row

# 3.2 — Insert and configure a Total Row

**WHAT:** A special bottom row that summarizes columns.

**WHERE:** **Table Design** tab → **Table Style Options** group → check **Total Row**. (Shortcut: `Ctrl + Shift + T`.)

- A new row labeled **Total** appears at the bottom.

**WHY:** The Total Row gives instant SUM/AVERAGE/COUNT without writing formulas by hand.

---

## Sub-Lesson 03b: The Total Row

# 3.2 — Choose what the Total Row calculates

**WHERE:** Click a cell **in the Total Row** → a **drop-down arrow** appears → pick a function:

- **Sum, Average, Count, Min, Max, Count Numbers,** and more.
- Choose **None** to leave a column blank.

**What to notice:** Behind the scenes Excel uses the **SUBTOTAL** function, so totals **respect filters** — hidden rows are ignored.

**WHY:** SUBTOTAL means your totals stay correct even after you filter.

---

## Sub-Lesson 03b: Structured references

# 3.2 — Structured references (bonus superpower)

When you build a formula that points at a table, Excel writes column **names** instead of cell addresses:

`=SUM(Sales[Amount])` instead of `=SUM(D2:D40)`

- `Sales` = the table name
- `[Amount]` = the column name
- `[@Amount]` = "this row's Amount"

**WHY:** Structured references are easier to read and auto-update as the table grows.

---

## Sub-Lesson 03c: Filter table data

# 3.3 — Filter records with the header arrows

**WHAT:** Show only the rows you want; hide the rest (temporarily).

**WHERE:** Click the **filter arrow** in a column header → uncheck values, or use **Text/Number/Date Filters**.

- A **funnel icon** replaces the arrow when a filter is active.

**WHY:** Filtering hides rows without deleting them — the data is still there.

---

## Sub-Lesson 03c: Filter table data

# 3.3 — Clear a filter / filter by color

**Clear one column's filter:** open the arrow → **Clear Filter From "Column"**.

**Clear all filters:** **Data** tab → **Sort & Filter** group → **Clear**.

**Filter by color/number/text:** the arrow menu offers **Number Filters** (Greater Than, Top 10…), **Text Filters** (Contains…), and **Filter by Color**.

**WHY:** Knowing how to *remove* a filter is just as important as adding one.

---

## Sub-Lesson 03c: Sort table data

# 3.3 — Sort by one column

**WHERE:** Click the column's **filter arrow** →

- **Sort A to Z** (smallest/oldest first)
- **Sort Z to A** (largest/newest first)

**What to notice:** A tiny **up/down arrow** appears on the sorted column's header.

**WHY:** Sorting from the header arrow is the quickest single-column sort.

---

## Sub-Lesson 03c: Sort by multiple columns

# 3.3 — Sort by two or more columns

**WHERE:** Click inside the table → **Data** tab → **Sort & Filter** group → **Sort** (the big A-Z/Z-A button) → the **Sort dialog** opens.

1. **Sort by** → first column + order.
2. Click **+ Add Level**.
3. **Then by** → second column + order.
4. Click **OK**.

**WHY:** Levels set priority — e.g., sort by *Region*, then by *Sales* within each region.

---

## Sub-Lesson 03c: Sort — order matters

# The top level wins ties

Sorting **Region (A-Z)** then **Sales (Largest to Smallest)** means:

- All "East" rows group together first,
- and **inside** East, the biggest sales are on top.

**What to notice:** Drag levels up/down with the arrows, or **Delete Level** to remove one.

**WHY:** Reordering levels changes the whole result — the exam tests this.

---

## Sub-Lesson 03c: Custom sort options

# Sort options you should know

Inside the **Sort** dialog:

- **My data has headers** — keep this checked for tables.
- **Options…** → sort **left-to-right** (by rows) or make it **case-sensitive**.
- **Sort On** → Values, Cell Color, Font Color, or Conditional Formatting Icon.

**WHY:** Most sorts are by **Values**, but MOS may ask you to sort by cell **color**.

---

## Wrap-Up

# What you can now do

- 3.1 Create a table (`Ctrl + T`), style it, and convert it back to a range
- 3.2 Add/remove rows & columns, toggle style options, add a Total Row (SUBTOTAL)
- 3.3 Filter records, sort by one or many columns

**Remember:** No **Table Design** tab = it is **not** a table.

**Next:** open the Walkthrough and do it for real.

---

# Questions?

Head to the **Walkthrough** and then the **Study Guide** to lock it in.

**You've got this.**
