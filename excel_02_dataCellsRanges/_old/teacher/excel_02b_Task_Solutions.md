# Excel Lesson 02: Manage Data Cells and Ranges
## Task 02b — Solution Key (Teacher)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## How to Grade

Total = **25 points**. Award full points for correct results even via alternate valid paths. Open the student's file and verify each checklist item.

**File named** `LastName_Excel02b.xlsx`.

> Note on row references: after Task 2 inserts a title row above row 1, the data shifts down one row. Store rows become **rows 3–7**, and the Q1 Total values land in **E3:E7**. Grade by content, not by exact address, if a student inserted the title row at a different time.

---

## Part 1 — Data Entry (not scored, required)

Data present starting A1: Store / Jan / Feb / Mar with the five stores and values.

---

## Part 2 — Scored Tasks

### Task 1 — Q1 Total formula (2 pts)
- **Steps:** E1=`Q1 Total`; E2=`=SUM(B2:D2)`; fill down.
- **Full credit:** Totals correct: Akron 3960, Medina 3500, Wooster 4800, Brunswick 2650, Strongsville 4030.
- **Partial:** 1 pt if totals typed as values, not a SUM formula.

### Task 2 — Title row + Merge & Center (2 pts)
- **Steps:** Insert a row above row 1 → type `First Quarter Sales` in new A1 → select **A1:E1** → **Home → Alignment → Merge & Center**.
- **Full credit:** Title merged and centered across the table width.
- **Partial:** 1 pt if title present but not merged/centered.

### Task 3 — Number format (2 pts)
- **Steps:** Select all sales + total cells → **Home → Number → Comma Style** (or **$**), **Decrease Decimal** to 0.
- **Full credit:** Numbers show thousands separators / currency, no decimals.

### Task 4 — Define named range (3 pts)
- **Steps:** Select the Q1 Total values (E3:E7) → click **Name Box** → type `QuarterTotals` → **Enter**.
- **Full credit:** Name `QuarterTotals` exists and refers to the five total cells.
- **Common errors:** space in name / starts with number → Excel rejects. If they named the wrong range, award 1 pt.

### Task 5 — Reference the name (3 pts)
- **Steps:** Label a cell `Company Total`; adjacent cell = `=SUM(QuarterTotals)`.
- **Full credit:** Formula uses the **name** (not `=SUM(E3:E7)`) and returns **18,940**.
- **Partial:** 1 pt if they summed the range by address instead of the name.

### Task 6 — Name Manager verify (2 pts)
- **Steps:** **Formulas → Defined Names → Name Manager** (**Ctrl+F3**).
- **Full credit:** `QuarterTotals` listed with correct "Refers To" range. (Verification task — give credit if the name exists and is correct, since the check itself leaves no artifact.)

### Task 7 — Sparklines (3 pts)
- **Steps:** Click F3 → **Insert → Sparklines → Line** → Data Range `B3:D3`, Location `$F$3` → OK; fill down / repeat for each store.
- **Full credit:** A line sparkline in column F for all five store rows, each reading its own Jan–Feb–Mar.
- **Partial:** 2 pts if only some rows; 1 pt if one sparkline built but not per-row.

### Task 8 — Data Bars (3 pts)
- **Steps:** Select Q1 Total values → **Home → Styles → Conditional Formatting ▾ → Data Bars → (gradient fill)**.
- **Full credit:** In-cell bars scale with the totals.

### Task 9 — Color Scale (3 pts)
- **Steps:** Select the Jan/Feb/Mar values → **Conditional Formatting ▾ → Color Scales → (3-color)**.
- **Full credit:** A 3-color heat map across the month cells.
- **Partial:** 2 pts if a 2-color scale used.

### Task 10 — Highlight Greater Than (2 pts)
- **Steps:** Select month values → **Conditional Formatting ▾ → Highlight Cells Rules → Greater Than → 1400 → Green Fill** → OK.
- **Full credit:** Values over 1400 shaded green. Cells that qualify: Feb Akron 1450, Mar Medina 1500, Wooster 1600/1580/1620, Strongsville 1400 is *not* >1400 (equal), so it should NOT highlight — use this to check the rule is `Greater Than`, not `Greater Than or Equal`.

---

## Answer Values Reference

| Store | Jan | Feb | Mar | Q1 Total |
|---|---|---|---|---|
| Akron | 1200 | 1450 | 1310 | 3960 |
| Medina | 980 | 1020 | 1500 | 3500 |
| Wooster | 1600 | 1580 | 1620 | 4800 |
| Brunswick | 750 | 890 | 1010 | 2650 |
| Strongsville | 1340 | 1290 | 1400 | 4030 |

**Company Total** `=SUM(QuarterTotals)` = **18,940**

Cells that should highlight (>1400): **1450, 1500, 1600, 1580, 1620**. (1400 is not greater than 1400.)

---

## Point Summary

| Task | Pts |
|---|---|
| 1 Q1 Total formula | 2 |
| 2 Title + Merge & Center | 2 |
| 3 Number format | 2 |
| 4 Define named range | 3 |
| 5 Reference the name | 3 |
| 6 Name Manager verify | 2 |
| 7 Sparklines | 3 |
| 8 Data Bars | 3 |
| 9 Color Scale | 3 |
| 10 Highlight > 1400 | 2 |
| **Total** | **25** |
