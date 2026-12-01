# Excel Lesson 03: Manage Tables and Table Data
## Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

You're going to take a plain block of data, turn it into a real **Excel Table**, dress it up, make it grow, total it, and then filter and sort it like a pro. Do this in the **actual Microsoft 365 Excel app** (desktop). Follow every click. When you hit a **YOUR ANSWER:** block, type your answer right in this file (or on paper) before moving on.

Total time: about 30-40 minutes.

**Before you start:** open Excel, create a **Blank workbook**, and save it as `Lastname_Excel03_Walkthrough.xlsx`.

---

## Part 1 — Type the sample data

We need data before we can make a table. Type the following **exactly**, starting in cell **A1**. Press **Tab** to move right, **Enter** to drop to the next row.

| Employee  | Region | Product   | Units | Sales |
|-----------|--------|-----------|-------|-------|
| Diaz      | East   | Keyboard  | 12    | 240   |
| Novak     | West   | Monitor   | 5     | 750   |
| Chen      | East   | Mouse     | 30    | 300   |
| Patel     | North  | Monitor   | 8     | 1200  |
| Brooks    | West   | Keyboard  | 20    | 400   |
| Okafor    | North  | Mouse     | 15    | 150   |
| Reyes     | East   | Monitor   | 4     | 600   |
| Feldman   | West   | Mouse     | 25    | 250   |

So A1 = `Employee`, B1 = `Region`, and so on. Row 2 begins with `Diaz`.

**What to notice:** Right now this is just a **range** of cells. There are no filter arrows, no special tab. It's plain data.

**YOUR ANSWER:** How can you tell, just by looking, that this is NOT yet an Excel Table?
_______________________________________________

---

## Part 2 — Create the Table (3.1)

1. Click **any single cell** inside your data (for example, **B3**). You do **not** need to select the whole block — Excel figures it out.
2. Go to the **Insert** tab on the ribbon.
3. In the **Tables** group, click **Table**.
   - *Faster way:* press **Ctrl + T**.
4. The **Create Table** dialog opens. It should read about `=$A$1:$E$9`.
5. Make sure **"My table has headers"** is **checked**.
6. Click **OK**.

**What to notice:** Instantly your data gets colored **banded rows**, **filter arrows** appear in row 1, and a brand-new **Table Design** tab shows on the ribbon (it only appears when a table cell is selected).

**YOUR ANSWER:** Which three visual clues tell you it is now a real Table?
1. _______________  2. _______________  3. _______________

---

## Part 3 — Name the Table

1. With a table cell selected, go to the **Table Design** tab.
2. Look at the far left, the **Properties** group. Find the **Table Name** box (it probably says `Table1`).
3. Click in that box, delete `Table1`, and type **`SalesData`**.
4. Press **Enter**.

**What to notice:** Table names cannot have spaces and must start with a letter. This name is what formulas will use later.

**YOUR ANSWER:** What was the default name Excel gave your table before you changed it? __________

---

## Part 4 — Apply a Table Style (3.1)

1. Click inside the table → **Table Design** tab.
2. Find the **Table Styles** group (the row of colored samples).
3. Click the **More** button — the little down-arrow with a bar over it (▽) at the bottom-right of the style samples.
4. The full gallery opens, grouped **Light / Medium / Dark**.
5. **Hover** over a few styles to live-preview them on your data.
6. Click a **Medium** style you like (for example, a blue "Medium 2").

**What to notice:** The whole table recolored with one click. You never touched individual cells.

**YOUR ANSWER:** Name of the style you chose (hover to see its name): _______________

---

## Part 5 — Add rows and a column (3.2)

### Add a row (auto-expand)

1. Click the **last cell** of the last data row — that's **E9** (Feldman's Sales, `250`).
2. Press **Tab**. Your cursor jumps to a **new row** and the table grows.
3. Type this new record, pressing **Tab** between entries:
   `Sana` → `North` → `Keyboard` → `10` → `500`

**What to notice:** The banding and filter arrows automatically extended to the new row. The table grew itself. A plain range would never do this.

### Add a column

1. Click cell **F1** (the empty cell just right of `Sales`).
2. Type **`Bonus`** and press **Enter**.

**What to notice:** The table absorbed column F automatically — it's now styled and inside the table border.

3. In **F2**, type this formula and press **Enter**:
   `=[@Sales]*0.1`
4. Notice Excel **filled the formula down** the whole column by itself.

**What to notice:** `[@Sales]` is a **structured reference** — it means "this row's Sales." Excel wrote it for you when you clicked the Sales cell while building the formula.

**YOUR ANSWER:** What value appeared in F2 (Diaz's Bonus)? __________

---

## Part 6 — Delete a row the RIGHT way (3.2)

1. Suppose Okafor's record is wrong. **Right-click** any cell in Okafor's row.
2. In the menu choose **Delete → Table Rows**.

**What to notice:** Only that table row vanished; everything shifted up neatly. If you had just pressed the **Delete key**, it would only have *erased the text* and left a blank row.

**YOUR ANSWER:** What is the difference between pressing the **Delete key** and choosing **Delete → Table Rows**?
_______________________________________________

---

## Part 7 — Table Style Options + Total Row (3.2)

1. Click inside the table → **Table Design** tab.
2. Find the **Table Style Options** group (the check-boxes).
3. **Check** the **Banded Columns** box. Watch the columns get alternating shading. Then **uncheck** it (we don't need it).
4. Now **check** the **Total Row** box. (Shortcut: **Ctrl + Shift + T**.)

**What to notice:** A new **Total** row appears at the very bottom of the table.

5. Click the **Total Row cell under `Sales`**. A **drop-down arrow** appears on its right edge.
6. Click that arrow and choose **Sum**.
7. Click the **Total Row cell under `Units`**, open its arrow, and choose **Average**.

**What to notice:** Excel wrote a **SUBTOTAL** function, not a plain SUM. That means the total will change if you filter rows — hidden rows won't count.

**YOUR ANSWER:** What total appeared under **Sales**? __________  What average appeared under **Units** (round to 1 decimal)? __________

---

## Part 8 — Filter records (3.3)

1. Click the **filter arrow** in the **Region** header.
2. Uncheck **(Select All)**, then check only **East**. Click **OK**.

**What to notice:** Only East rows show. The others are **hidden, not deleted**. The Region arrow is now a **funnel icon**. Look at your **Sales total** — it changed to count only the visible East rows (that's SUBTOTAL working).

**YOUR ANSWER:** With only East showing, what is the new **Sales** total? __________

3. Now clear the filter: click the **Region funnel** → **Clear Filter From "Region"**.
   - *Or* go to the **Data** tab → **Sort & Filter** group → **Clear** to clear everything at once.

**What to notice:** All rows returned and the total went back up.

---

## Part 9 — Sort by multiple columns (3.3)

1. Click inside the table (not the Total Row).
2. Go to the **Data** tab → **Sort & Filter** group → click **Sort** (the A-Z / Z-A button with the funnel).
3. The **Sort** dialog opens. Make sure **"My data has headers"** is checked.
4. First level — **Sort by**: choose **Region**, **Sort On**: Values, **Order**: **A to Z**.
5. Click **+ Add Level**.
6. Second level — **Then by**: choose **Sales**, **Order**: **Largest to Smallest**.
7. Click **OK**.

**What to notice:** Rows now group by Region alphabetically, and **inside** each region the biggest Sales sit on top. The top level (Region) wins; Sales only breaks ties within a region.

**YOUR ANSWER:** After this sort, which employee is in the very **first data row**? __________

---

## Part 10 — Convert the Table back to a range (3.1)

1. Click inside the table → **Table Design** tab.
2. In the **Tools** group, click **Convert to Range**.
3. A message asks "Do you want to convert the table to a normal range?" Click **Yes**.

**What to notice:** The **filter arrows disappear**, the **Table Design tab is gone**, but the **colors stay** as plain formatting. It is now just a range again — a decorated one.

**YOUR ANSWER:** After converting, name one thing that disappeared and one thing that stayed.
Disappeared: ______________  Stayed: ______________

---

## Save your work

Press **Ctrl + S**. Keep this file — you'll compare it to the tasks.

---

## Completion Checklist

- [ ] Typed the sample data starting in A1
- [ ] Created a Table with `Ctrl + T` and "My table has headers" checked
- [ ] Renamed the table to `SalesData`
- [ ] Applied a Table Style from the gallery
- [ ] Added a new row (Sana) by auto-expanding
- [ ] Added a `Bonus` column with a structured-reference formula
- [ ] Deleted a row using Delete → Table Rows
- [ ] Turned on the Total Row and set Sum (Sales) and Average (Units)
- [ ] Filtered to East, checked the total, then cleared the filter
- [ ] Sorted by Region (A-Z) then Sales (Largest to Smallest)
- [ ] Converted the table back to a range
- [ ] Saved as `Lastname_Excel03_Walkthrough.xlsx`
