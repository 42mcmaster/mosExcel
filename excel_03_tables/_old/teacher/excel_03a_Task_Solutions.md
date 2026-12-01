# Excel Lesson 03: Manage Tables and Table Data
## Teacher Solution Key — Task 03a
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

**Task total: 25 points.** Award full points for each step performed correctly in the live file. Partial credit noted where useful.

---

## Expected data after Part 1

The student types 8 records plus the header (A1:E9). Row 10 (Reyes) is added in Part 2, Step 4.

---

## Step-by-step key with points

### Step 1 — Create the Table (3 pts)
- **Path:** Insert tab → Tables group → Table, or `Ctrl + T`.
- Create Table dialog shows `=$A$1:$E$9`; **"My table has headers" checked**.
- **Full credit:** data has filter arrows and the **Table Design** tab appears.
- *Partial (1 pt):* created but headers unchecked (columns named Column1…).

### Step 2 — Name the table `Roster` (2 pts)
- **Path:** Table Design tab → Properties group → Table Name box → type `Roster` → Enter.
- Check the Name box (or Formulas → Name Manager) reads exactly **Roster**.
- *0 pts* if still Table1.

### Step 3 — Apply a Medium table style (3 pts)
- **Path:** Table Design → Table Styles → More arrow (▽) → any **Medium** style.
- **Full credit:** any Medium style applied (color changed from default). Accept any Medium variant.

### Step 4 — Add the Reyes row by auto-expand (4 pts)
- Student types in the first empty row below the table (row 10): `Reyes, Wolves, Guard, 20, 2`.
- **Full credit:** the new row is INSIDE the table (styled/banded, arrows extend to it).
- *Partial (2 pts):* Reyes typed but outside the table (not absorbed).

### Step 5 — Total Row: Sum + Average (4 pts)
- **Path:** Table Design → Table Style Options → check **Total Row** (or `Ctrl + Shift + T`).
- Points column Total-Row cell → drop-down → **Sum**.
- Rebounds column Total-Row cell → drop-down → **Average**.
- **Expected values (all 9 rows, no filter yet):**
  - **Points Sum = 141**  (18+12+22+9+15+6+25+14+20)
  - **Rebounds Average ≈ 6.56**  (59 ÷ 9 = 6.555…)
- 2 pts each function; must be correct function on correct column.

### Step 6 — Sort Points Largest to Smallest (3 pts)
- **Path:** Points header filter arrow → **Sort Largest to Smallest**.
- **Full credit:** Silva (25) is the top data row; a down-arrow shows on the Points header.
- Order top-to-bottom before filtering: Silva 25, Osei 22, Reyes 20, Alvarez 18, Nguyen 15, Duval 14, Kim 12, Petrov 9, Brown 6.

### Step 7 — Filter Team to Falcons only (3 pts)
- **Path:** Team header arrow → uncheck (Select All) → check **Falcons** → OK. Filter left ON.
- **Full credit:** only 3 Falcons rows visible (Silva, Osei, Alvarez); Team header shows the **funnel** icon.

### Step 8 — Type the filtered total (3 pts)
- A13 = `Falcons Points Total:` ; B13 = the current Points Total-Row value.
- **Correct value: 65**  (Silva 25 + Osei 22 + Alvarez 18). SUBTOTAL ignores the hidden non-Falcons rows.
- *Full credit* if B13 = 65 and label present.
- **Teaching point:** if a student wrote 141 here, they didn't notice SUBTOTAL responds to the filter.

---

## Answer summary

| Item | Correct value |
|------|---------------|
| Table name | Roster |
| Points Sum (unfiltered) | 141 |
| Rebounds Average | ≈ 6.56 |
| Top row after sort | Silva (25) |
| Falcons rows shown | 3 (Silva, Osei, Alvarez) |
| **Falcons Points Total (filtered)** | **65** |

---

## Grading checklist

- [ ] (3) Table created with headers
- [ ] (2) Named Roster
- [ ] (3) Medium style applied
- [ ] (4) Reyes row auto-expanded into table
- [ ] (4) Total Row: Points=Sum (141), Rebounds=Average (≈6.56)
- [ ] (3) Points sorted Largest to Smallest (Silva on top)
- [ ] (3) Team filtered to Falcons (funnel icon, 3 rows)
- [ ] (3) A13/B13 label + value = 65

**Total ___ / 25**
