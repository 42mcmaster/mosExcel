---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 4A: References and Basic Math
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 4A: What This Lesson Covers

Objectives:
- **4.1 Insert references**
- **4.2 Calculate data (SUM, AVERAGE, MAX, MIN)**

After the slides: **Walkthrough 4A**, then **Task 4A**.

---

## Lesson 4A: Insert References (Objective 4.1)

### WHAT: A reference points a formula at a cell

Type `=A1` and the cell shows whatever is in A1. Change A1 and your answer updates automatically.

**WHERE:** You type references right in the cell or the **formula bar** (the long white box above the column letters).

**WHY:** Formulas built on references update themselves. That is the whole point of a spreadsheet.

---

## Lesson 4A: Insert References

### WHAT: Relative references (the default)

**Example:** In C2 you type `=A2*B2`. Copy it down to C3 and Excel changes it to `=A3*B3`.

- A relative reference **shifts** when you copy it.
- Looks like: **A2**, **B7**, **D15** — no dollar signs.

**WHY:** Perfect for a column of the same math — price times quantity, over and over.

---

## Lesson 4A: Insert References

### WHAT: Absolute references (locked)

**Syntax:** `$A$1` — dollar signs lock BOTH the column and the row.

**Example:** Tax rate lives in `E1`. In C2 type `=B2*$E$1`. Copy down: `=B3*$E$1`, `=B4*$E$1`. The `$E$1` never moves.

**WHY:** When every row must multiply by the SAME cell, lock that cell so copying can't drag it away.

---

## Lesson 4A: Insert References

### WHAT: Mixed references (half locked)

- **`$A1`** — column A is locked, the row can change
- **`A$1`** — the row is locked, the column can change

**Example:** A multiplication table locks the header row `A$1` and the side column `$A2` so one formula fills the whole grid.

**WHY:** Sometimes you only need to pin one direction.

---

## Lesson 4A: The F4 Key

### WHAT: F4 cycles through the four reference types

Click inside a reference in the formula bar and tap **F4**:

1. `A1` → `$A$1` (absolute)
2. press again → `A$1` (mixed, row locked)
3. press again → `$A1` (mixed, column locked)
4. press again → `A1` (back to relative)

**WHY:** Way faster than typing dollar signs by hand. Memorize this key.

---

## Lesson 4A: Named Ranges

### WHAT: Give a cell or range a real name

**WHERE:** Select the range → **Name Box** (left of the formula bar) → type a name like `TaxRate` → **Enter**. Or **Formulas** tab → **Defined Names** group → **Define Name**.

**Example:** Name `E1` as `TaxRate`, then write `=B2*TaxRate`.

**WHY:** `=B2*TaxRate` reads like English and is already absolute — no `$` needed.

---

## Lesson 4A: Structured References (Tables)

### WHAT: Reference a table's columns by name

When your data is a real **Excel Table** (Insert → Table), you reference columns with the table and column name in brackets.

**Syntax:** `=SUM(Table1[Sales])`

**Example:** `=SUM(Sales2026[Amount])` adds the whole Amount column, even as the table grows.

**WHY:** Formulas keep working when rows are added — the table name covers all of them.

---

## Lesson 4A: Calculate Data (Objective 4.2)

### The AutoSum shortcut

**WHERE:** **Home** tab → **Editing** group → **AutoSum** (Σ), or **Formulas** tab → **AutoSum**.

The drop-down arrow gives you **Sum, Average, Count Numbers, Max, Min** in one click. Shortcut: **Alt + =**.

**WHY:** The five most common functions, instantly.

---

## Lesson 4A: SUM()

**SYNTAX:** `=SUM(number1, [number2], ...)`

**Worked example:** B2:B6 hold 88, 95, 79, 100, 63.

`=SUM(B2:B6)`

**RESULT:** **425**

You can add ranges AND single cells: `=SUM(B2:B6, D2, 10)`.

---

## Lesson 4A: AVERAGE()

**SYNTAX:** `=AVERAGE(number1, [number2], ...)`

**Worked example:** Same scores 88, 95, 79, 100, 63.

`=AVERAGE(B2:B6)`

**RESULT:** **85** (that is 425 ÷ 5)

**Note:** AVERAGE ignores blank cells but counts a cell holding 0.

---

## Lesson 4A: MAX() and MIN()

**SYNTAX:** `=MAX(number1, [number2], ...)` and `=MIN(number1, [number2], ...)`

**Worked example:** Scores 88, 95, 79, 100, 63.

- `=MAX(B2:B6)` → **100** (highest)
- `=MIN(B2:B6)` → **63** (lowest)

**WHY:** Find the top score, the cheapest price, the earliest date — instantly.

---

## Lesson 4A: You Can Now...

- Use relative, absolute, and mixed references (and the F4 key)
- Name a cell and use the name in a formula
- Use SUM, AVERAGE, MAX, and MIN

**Next:** Walkthrough 4A — you'll do each of these hands-on in Excel.
