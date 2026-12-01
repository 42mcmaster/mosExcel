# Excel Lesson 03: Manage Tables and Table Data
## Study Guide
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

This is your quick-reference checklist for everything in Domain 3. Each skill lists the **exact ribbon path** and the **keyboard shortcut** when one exists. Use it to study for the MOS exam and to check yourself during the tasks.

**How to read a path:** `Insert tab → Tables group → Table` means click the *Insert* tab, look in the *Tables* group, and click the *Table* button.

**Golden rule:** If the **Table Design** tab does NOT appear when you click your data, it is **not** a Table — it's just a range.

---

## Which Sections Go With Each Lesson

Lesson 3 is taught in 2 parts. Use this table to find the sections for the part you are on.

| Lesson | Topic | Study Guide sections |
|--------|-------|----------------------|
| **3A** | Build a Table | [3.1.1 Create an Excel Table from a cell range](#311-create-an-excel-table-from-a-cell-range), [3.1.2 Name a Table](#312-name-a-table), [3.1.3 Apply a Table Style](#313-apply-a-table-style), [OBJECTIVE 3.2](#objective-32--modify-tables) |
| **3B** | Filter, Sort, and Convert a Table | [OBJECTIVE 3.3](#objective-33--filter-and-sort-table-data), [3.1.4 Convert a Table to a cell range](#314-convert-a-table-to-a-cell-range) |

---

## OBJECTIVE 3.1 — CREATE AND FORMAT TABLES

### 3.1.1 Create an Excel Table from a cell range

- [ ] Click any single cell inside the data (no need to select all).
- [ ] **Insert tab → Tables group → Table**.
  - **Shortcut:** `Ctrl + T`  (also works: `Ctrl + L`)
- [ ] In the **Create Table** dialog, confirm the range Excel detected.
- [ ] Check **"My table has headers"** if your top row holds column titles.
- [ ] Click **OK**.

**Result:** filter arrows, banded rows, and the **Table Design** tab all appear.

| If you… | Then Excel… |
|---------|-------------|
| Check "My table has headers" | uses your top row as column names |
| Leave it unchecked | inserts generic names: Column1, Column2, … |
| Have a blank column in the middle | may stop the table early — check the detected range! |

### 3.1.2 Name a Table

- [ ] Click inside the table → **Table Design tab → Properties group → Table Name box** (far left).
- [ ] Type a name → press **Enter**.

**Naming rules:** must start with a letter; **no spaces**; letters, numbers, and underscores only; must be unique in the workbook.

**Alternate route:** **Formulas tab → Defined Names group → Name Manager** to view/edit table names.

### 3.1.3 Apply a Table Style

- [ ] Click inside the table → **Table Design tab → Table Styles group**.
- [ ] Click the **More** arrow (▽) at the bottom-right of the sample row to open the full gallery.
- [ ] Styles are grouped **Light / Medium / Dark**.
- [ ] **Hover** to live-preview; **click** to apply.

**To remove all styling:** open the gallery → **Clear** (at the bottom). The table still works; it just looks plain.

**Change the default style:** right-click any style in the gallery → **Set as Default**.

### 3.1.4 Convert a Table to a cell range

- [ ] Click inside the table → **Table Design tab → Tools group → Convert to Range**.
- [ ] Click **Yes** at the prompt.

**What changes vs. what stays:**

| Disappears | Stays |
|------------|-------|
| Filter arrows | The data |
| Table Design tab | The colors/formatting (now plain) |
| Auto-expand behavior | Any values from formulas |
| Structured references (become normal cell refs) | |

---

## OBJECTIVE 3.2 — MODIFY TABLES

### 3.2.1 Add table rows

- [ ] **Auto-expand (easiest):** click the last cell of the last column and press **Tab**, OR type in the first empty row directly **below** the table. The table grows automatically.
- [ ] **Insert in the middle:** right-click a cell → **Insert → Table Rows Above**.
- [ ] **Insert a row below** the selected one is not offered by default for the middle; use Table Rows Above and adjust.

**Note:** the special bottom **Total Row** does NOT auto-expand when you type below it — turn the Total Row off, add data, then turn it back on if needed.

### 3.2.2 Add table columns

- [ ] **Auto-expand:** type a heading in the empty cell immediately to the **right** of the last column. The table absorbs it.
- [ ] **Insert in the middle:** right-click a cell → **Insert → Table Columns to the Left**.

### 3.2.3 Remove table rows and columns

- [ ] Right-click a cell in the target row/column → **Delete → Table Rows** *or* **Table Columns**.
- [ ] Alternate: **Home tab → Cells group → Delete (drop-down) → Delete Table Rows / Delete Table Columns**.

**Gotcha:** the keyboard **Delete** key only **clears contents** — it leaves an empty row inside the table. To truly remove the row, use **Delete → Table Rows**.

### 3.2.4 Configure table style options

Location for ALL of these: **Table Design tab → Table Style Options group** (check-boxes).

| Option | What it does |
|--------|--------------|
| **Header Row** | Shows/hides the title row and its filter arrows |
| **Total Row** | Adds/removes the summary row at the bottom |
| **Banded Rows** | Alternating row shading (on by default) |
| **First Column** | Bolds/emphasizes the leftmost column |
| **Last Column** | Bolds/emphasizes the rightmost column |
| **Banded Columns** | Alternating column shading |
| **Filter Button** | Shows/hides the header drop-down arrows |

**Tip:** these are pure on/off toggles. The exam loves asking you to turn one on or off.

### 3.2.5 Insert and configure a Total Row

- [ ] **Table Design tab → Table Style Options group → check Total Row.**
  - **Shortcut:** `Ctrl + Shift + T`
- [ ] Click a cell **in the Total Row** → click its **drop-down arrow** → choose a function.

**Functions offered:** None, Average, Count, Count Numbers, Max, Min, StdDev, Sum, Var.

**Behind the scenes:** the Total Row uses the **SUBTOTAL** function (e.g., `=SUBTOTAL(109,[Sales])`). Because it's SUBTOTAL, totals **ignore filtered-out (hidden) rows** and stay correct.

| Function name in menu | SUBTOTAL code |
|-----------------------|---------------|
| Sum | 109 |
| Average | 101 |
| Count | 103 |
| Count Numbers | 102 |
| Max | 104 |
| Min | 105 |

*(You don't have to memorize the codes — just know it's SUBTOTAL and it respects filters.)*

### 3.2.6 Structured references

When a formula points at a table, Excel writes **column names** instead of cell addresses.

| Structured reference | Means |
|----------------------|-------|
| `TableName[ColumnName]` | the whole column of data |
| `[@ColumnName]` | this row's value in that column |
| `TableName[#Totals]` | the total row |
| `TableName[#Headers]` | the header row |
| `TableName[#All]` | everything, including headers and totals |

**Example:** `=SUM(SalesData[Sales])` totals the Sales column no matter how many rows it has.
**Example:** `=[@Units]*[@Price]` multiplies this row's Units by this row's Price.

**Why they're great:** readable, and they **auto-grow** with the table — no need to edit the range when you add rows.

---

## OBJECTIVE 3.3 — FILTER AND SORT TABLE DATA

### 3.3.1 Filter records

- [ ] Click the **filter arrow** in a column header.
- [ ] Uncheck values you want to hide (or uncheck **(Select All)** then check the few you want).
- [ ] Click **OK**.

**Active-filter clue:** the arrow becomes a **funnel** icon.

**Special filter menus (depend on data type):**

| Data type | Menu offers |
|-----------|-------------|
| Text | **Text Filters** → Equals, Begins With, Contains, … |
| Numbers | **Number Filters** → Greater Than, Between, Top 10, Above Average, … |
| Dates | **Date Filters** → Today, This Month, Last Year, Between, … |
| Any (with color) | **Filter by Color** |

**Clear a filter:**
- One column: open its funnel → **Clear Filter From "Column"**.
- All at once: **Data tab → Sort & Filter group → Clear**.

**Turn filter arrows off entirely:** **Data tab → Sort & Filter group → Filter** toggle (or uncheck Filter Button in Table Style Options).

### 3.3.2 Sort by one column (quick)

- [ ] Click the column's **filter arrow**.
- [ ] Choose **Sort A to Z** (ascending) or **Sort Z to A** (descending).

**Sorted-column clue:** a small **up or down arrow** shows on that header.

**By data type the labels change:**

| Data | Ascending label | Descending label |
|------|-----------------|------------------|
| Text | Sort A to Z | Sort Z to A |
| Numbers | Sort Smallest to Largest | Sort Largest to Smallest |
| Dates | Sort Oldest to Newest | Sort Newest to Oldest |

### 3.3.3 Sort by multiple columns

- [ ] Click any cell inside the table.
- [ ] **Data tab → Sort & Filter group → Sort** (opens the Sort dialog).
- [ ] Confirm **"My data has headers"** is checked.
- [ ] **Sort by** → first column, choose **Sort On** (Values) and **Order**.
- [ ] Click **+ Add Level**.
- [ ] **Then by** → second column + order. Repeat for more levels.
- [ ] Click **OK**.

**Priority:** the **top** level sorts first; lower levels only break ties. Reorder levels with the up/down arrows; remove one with **Delete Level**.

**Sort Options (button in the dialog):**
- **Case sensitive** — treats "apple" and "Apple" differently.
- **Orientation** — sort **top to bottom** (default) or **left to right** (by rows).

**Sort On choices:** Values (default), Cell Color, Font Color, Conditional Formatting Icon.

---

## QUICK SHORTCUT TABLE

| Action | Shortcut |
|--------|----------|
| Create Table | `Ctrl + T` (or `Ctrl + L`) |
| Toggle Total Row | `Ctrl + Shift + T` |
| Toggle filter arrows (Filter on/off) | `Ctrl + Shift + L` |
| Select entire table column | `Ctrl + Spacebar` (inside table, press again for sheet column) |
| Select entire table row | `Shift + Spacebar` |
| Open filter menu on active header | `Alt + Down Arrow` |

---

## COMMON GOTCHAS (read before the exam)

1. **Delete key ≠ delete row.** The Delete key clears contents only. Use **right-click → Delete → Table Rows** to remove a row.
2. **Total Row uses SUBTOTAL.** So totals change when you filter. If a total "looks wrong," check whether a filter is on.
3. **"My table has headers" matters.** Unchecking it gives you Column1, Column2 — annoying to rename.
4. **Table names have no spaces.** Use `Sales_Data` or `SalesData`, never `Sales Data`.
5. **Converting to a range keeps the colors** but loses filter arrows, auto-expand, and structured references.
6. **Table Design tab is your proof.** No tab = no table.
7. **Auto-expand needs adjacent cells.** Typing in a row/column touching the table pulls it in; leaving a blank gap does not.
8. **Sorting order = level priority.** The first level wins; later levels only break ties. Reorder if the result looks wrong.
9. **Total Row won't auto-expand.** New rows typed below the Total Row are NOT added to the table.
10. **Clear filter vs. remove filter.** *Clear* shows all rows but keeps the arrows; *Filter toggle* removes the arrows entirely.

---

## VOCABULARY

- **Range** — any block of cells (like A1:E9). Excel treats them as separate cells with no special behavior.
- **Excel Table** — a named, structured data object with filter arrows, banded rows, auto-expand, and Total Row features. Created with Insert → Table or `Ctrl + T`.
- **Table Design tab** — the contextual ribbon tab that appears only when a table cell is selected; home base for table options.
- **Header Row** — the top row of a table holding the column titles and filter arrows.
- **Banded Rows** — alternating row shading that makes a table easier to read.
- **Total Row** — a special bottom row that summarizes columns using the SUBTOTAL function.
- **SUBTOTAL** — the function the Total Row uses; it ignores rows hidden by a filter.
- **Structured reference** — a formula reference that uses table and column names (like `SalesData[Sales]`) instead of cell addresses.
- **Filter** — a tool that temporarily hides rows that don't match your criteria; the data is not deleted.
- **Funnel icon** — the symbol that replaces a filter arrow when that column has an active filter.
- **Sort** — reordering rows by the values in one or more columns (ascending or descending).
- **Sort level** — one rule in the Sort dialog; higher levels have priority and lower levels break ties.
- **Convert to Range** — the command that removes table behavior but keeps the data and its formatting.
- **Table Style** — a preset combination of colors and banding applied to the whole table at once.

---

## MOS OBJECTIVES COVERED

- **3.1 Create and format tables**
  - Create Excel tables from cell ranges
  - Apply table styles
  - Convert tables to cell ranges
- **3.2 Modify tables**
  - Add or remove table rows and columns
  - Configure table style options (Header Row, Total Row, Banded Rows, First/Last Column, Banded Columns, Filter Button)
  - Insert and configure total rows
- **3.3 Filter and sort table data**
  - Filter records
  - Sort data by multiple columns

---

*Study tip: cover the right-hand column of every table above and quiz yourself on the ribbon paths. If you can say the path out loud, you're ready.*
