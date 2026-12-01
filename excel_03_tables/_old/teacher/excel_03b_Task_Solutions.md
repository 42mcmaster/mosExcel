# Excel Lesson 03: Manage Tables and Table Data
## Teacher Solution Key — Task 03b
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

**Task total: 25 points.** Award full points for each step performed correctly in the live file.

---

## Step-by-step key with points

### Step 1 — Create the Table (3 pts)
- **Path:** Insert → Table or `Ctrl + T`; range `=$A$1:$E$9`; "My table has headers" checked.
- **Full credit:** filter arrows + Table Design tab present.

### Step 2 — Name the table `Orders` (2 pts)
- **Path:** Table Design → Properties → Table Name → `Orders` → Enter.

### Step 3 — Add `LineTotal` column with a structured reference (4 pts)
- F1 = `LineTotal` (typing here auto-expands the table to column F).
- F2 = `=[@UnitPrice]*[@Quantity]` and Excel fills the column down.
- **Full credit:** formula uses **structured references** (`[@UnitPrice]`, `[@Quantity]`), not plain cell refs like `=D2*E2`.
- *Partial (2 pts):* correct results but with plain cell references instead of structured ones.
- **Expected LineTotal values (before edits):**
  - 1001=120, 1002=120, 1003=90, 1004=90, 1005=180, 1006=150, 1007=200, 1008=60.

### Step 4 — Insert a table row above 1005 (3 pts)
- **Path:** right-click Order 1005 row → Insert → **Table Rows Above**.
- New row: `1009, North, Notebook, 4, 60`. LineTotal auto-fills to **240**.
- **Full credit:** row inserted inside the table and LineTotal populated (240).

### Step 5 — Delete the 1008 row correctly (3 pts)
- **Path:** right-click Order 1008 row → Delete → **Table Rows**.
- **Full credit:** row fully removed (no blank gap left).
- *0-1 pt* if the student pressed the Delete key (contents cleared, empty row remains) — this is the tested misconception.

### Step 6 — Total Row: Sum LineTotal (4 pts)
- **Path:** Table Design → Table Style Options → check **Total Row** (or `Ctrl + Shift + T`).
- LineTotal Total-Row cell → drop-down → **Sum**.
- **Expected total after adding 1009 and removing 1008:**
  - Remaining rows: 1001=120, 1002=120, 1003=90, 1004=90, 1005=180, 1006=150, 1007=200, 1009=240.
  - **LineTotal Sum = 1190.**

### Step 7 — Sort by two columns (4 pts)
- **Path:** Data tab → Sort & Filter → **Sort** dialog.
  - Sort by **Region — A to Z**
  - + Add Level → Then by **LineTotal — Largest to Smallest**
  - OK.
- **Expected order (top to bottom), grouped by Region, biggest LineTotal first within each:**

| Order | Region | LineTotal |
|-------|--------|-----------|
| 1007 | East | 200 |
| 1001 | East | 120 |
| 1003 | East | 90 |
| 1009 | North | 240 |
| 1006 | North | 150 |
| 1004 | North | 90 |
| 1005 | West | 180 |
| 1002 | West | 120 |

- **Full credit:** both levels present, correct order, Region primary.

### Step 8 — Convert to Range (2 pts)
- **Path:** Table Design → Tools → **Convert to Range** → Yes.
- **Full credit:** filter arrows gone, Table Design tab gone; colors remain as plain formatting.

---

## Answer summary

| Item | Correct value |
|------|---------------|
| Table name | Orders |
| LineTotal formula | `=[@UnitPrice]*[@Quantity]` |
| 1009 LineTotal | 240 |
| LineTotal Sum (final) | 1190 |
| First row after sort | Order 1007 (East, 200) |
| End state | plain range (no arrows/Design tab) |

---

## Grading checklist

- [ ] (3) Table created with headers
- [ ] (2) Named Orders
- [ ] (4) LineTotal column with structured reference (values: 120,120,90,90,180,150,200,60)
- [ ] (3) 1009 row inserted via Table Rows Above (LineTotal 240)
- [ ] (3) 1008 removed via Delete → Table Rows
- [ ] (4) Total Row Sum on LineTotal = 1190
- [ ] (4) Sorted Region A-Z, then LineTotal Largest→Smallest (1007 on top)
- [ ] (2) Converted back to range

**Total ___ / 25**
