---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 04: Perform Operations with Formulas and Functions
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

# Formulas and Functions

### MO-210 Domain 4

This is the lesson that turns Excel from a fancy grid into a calculator that thinks. Today you learn to:

- Point formulas at the right cells with **references** ($ signs and the **F4** key)
- Do the math with **SUM, AVERAGE, MAX, MIN**
- **Count**, make **decisions** with **IF**, and **reshape** text

Every formula starts with **=**. No equals sign, no calculation.

---

## Sub-Lesson 04a: Insert References (Objective 4.1)

### WHAT: A reference points a formula at a cell

Type `=A1` and the cell shows whatever is in A1. Change A1 and your answer updates automatically.

**WHERE:** You type references right in the cell or the **formula bar** (the long white box above the column letters).

**WHY:** Formulas built on references update themselves. That is the whole point of a spreadsheet.

---

## Sub-Lesson 04a: Insert References

### WHAT: Relative references (the default)

**Example:** In C2 you type `=A2*B2`. Copy it down to C3 and Excel changes it to `=A3*B3`.

- A relative reference **shifts** when you copy it.
- Looks like: **A2**, **B7**, **D15** — no dollar signs.

**WHY:** Perfect for a column of the same math — price times quantity, over and over.

---

## Sub-Lesson 04a: Insert References

### WHAT: Absolute references (locked)

**Syntax:** `$A$1` — dollar signs lock BOTH the column and the row.

**Example:** Tax rate lives in `E1`. In C2 type `=B2*$E$1`. Copy down: `=B3*$E$1`, `=B4*$E$1`. The `$E$1` never moves.

**WHY:** When every row must multiply by the SAME cell, lock that cell so copying can't drag it away.

---

## Sub-Lesson 04a: Insert References

### WHAT: Mixed references (half locked)

- **`$A1`** — column A is locked, the row can change
- **`A$1`** — the row is locked, the column can change

**Example:** A multiplication table locks the header row `A$1` and the side column `$A2` so one formula fills the whole grid.

**WHY:** Sometimes you only need to pin one direction.

---

## Sub-Lesson 04a: The F4 Key

### WHAT: F4 cycles through the four reference types

Click inside a reference in the formula bar and tap **F4**:

1. `A1` → `$A$1` (absolute)
2. press again → `A$1` (mixed, row locked)
3. press again → `$A1` (mixed, column locked)
4. press again → `A1` (back to relative)

**WHY:** Way faster than typing dollar signs by hand. Memorize this key.

---

## Sub-Lesson 04a: Named Ranges

### WHAT: Give a cell or range a real name

**WHERE:** Select the range → **Name Box** (left of the formula bar) → type a name like `TaxRate` → **Enter**. Or **Formulas** tab → **Defined Names** group → **Define Name**.

**Example:** Name `E1` as `TaxRate`, then write `=B2*TaxRate`.

**WHY:** `=B2*TaxRate` reads like English and is already absolute — no `$` needed.

---

## Sub-Lesson 04a: Structured References (Tables)

### WHAT: Reference a table's columns by name

When your data is a real **Excel Table** (Insert → Table), you reference columns with the table and column name in brackets.

**Syntax:** `=SUM(Table1[Sales])`

**Example:** `=SUM(Sales2026[Amount])` adds the whole Amount column, even as the table grows.

**WHY:** Formulas keep working when rows are added — the table name covers all of them.

---

## Sub-Lesson 04b: Calculate Data (Objective 4.2)

### The AutoSum shortcut

**WHERE:** **Home** tab → **Editing** group → **AutoSum** (Σ), or **Formulas** tab → **AutoSum**.

The drop-down arrow gives you **Sum, Average, Count Numbers, Max, Min** in one click. Shortcut: **Alt + =**.

**WHY:** The five most common functions, instantly.

---

## Sub-Lesson 04b: SUM()

**SYNTAX:** `=SUM(number1, [number2], ...)`

**Worked example:** B2:B6 hold 88, 95, 79, 100, 63.

`=SUM(B2:B6)`

**RESULT:** **425**

You can add ranges AND single cells: `=SUM(B2:B6, D2, 10)`.

---

## Sub-Lesson 04b: AVERAGE()

**SYNTAX:** `=AVERAGE(number1, [number2], ...)`

**Worked example:** Same scores 88, 95, 79, 100, 63.

`=AVERAGE(B2:B6)`

**RESULT:** **85** (that is 425 ÷ 5)

**Note:** AVERAGE ignores blank cells but counts a cell holding 0.

---

## Sub-Lesson 04b: MAX() and MIN()

**SYNTAX:** `=MAX(number1, [number2], ...)` and `=MIN(number1, [number2], ...)`

**Worked example:** Scores 88, 95, 79, 100, 63.

- `=MAX(B2:B6)` → **100** (highest)
- `=MIN(B2:B6)` → **63** (lowest)

**WHY:** Find the top score, the cheapest price, the earliest date — instantly.

---

## Sub-Lesson 04b: COUNT()

**SYNTAX:** `=COUNT(value1, [value2], ...)`

**COUNT only counts cells that hold NUMBERS.**

**Worked example:** A2:A6 hold `88, "absent", 79, 100, 63`.

`=COUNT(A2:A6)`

**RESULT:** **4** (the word "absent" is not a number)

---

## Sub-Lesson 04b: COUNTA()

**SYNTAX:** `=COUNTA(value1, [value2], ...)`

**COUNTA counts every cell that is NOT empty** — numbers, text, anything.

**Worked example:** A2:A6 hold `88, "absent", 79, 100, 63`.

`=COUNTA(A2:A6)`

**RESULT:** **5** (text counts too)

---

## Sub-Lesson 04b: COUNTBLANK()

**SYNTAX:** `=COUNTBLANK(range)`

**COUNTBLANK counts the EMPTY cells.**

**Worked example:** A2:A6 hold `88, (empty), 79, (empty), 63`.

`=COUNTBLANK(A2:A6)`

**RESULT:** **2**

**Memory trick:** COUNT = numbers, COUNT**A** = **A**nything, COUNT**BLANK** = empties.

---

## Sub-Lesson 04b: IF()

**SYNTAX:** `=IF(logical_test, value_if_true, value_if_false)`

**Worked example:** Score is in B2. Passing is 60 or higher.

`=IF(B2>=60, "Pass", "Fail")`

**RESULT:** If B2 is 85 → **Pass**. If B2 is 52 → **Fail**.

**Rule:** Text answers go in **"quotation marks"**; numbers do not.

---

## Sub-Lesson 04b: IF() comparison operators

Inside the logical test you compare with:

| Operator | Means |
|---|---|
| `=` | equal to |
| `>` | greater than |
| `<` | less than |
| `>=` | greater than or equal |
| `<=` | less than or equal |
| `<>` | not equal to |

**Example:** `=IF(C2<>"", "Done", "Missing")`

---

## Sub-Lesson 04b: SORT()

**SYNTAX:** `=SORT(array, [sort_index], [sort_order], [by_col])`

- `sort_index` = which column to sort by (1 = first)
- `sort_order` = **1** ascending, **-1** descending

**Worked example:** A2:B6 hold names and scores.

`=SORT(A2:B6, 2, -1)`

**RESULT:** the whole list, highest score first. This is a **spill** — one formula fills many cells.

---

## Sub-Lesson 04b: UNIQUE()

**SYNTAX:** `=UNIQUE(array, [by_col], [exactly_once])`

**Worked example:** A2:A8 hold `Soccer, Track, Soccer, Swim, Track, Soccer, Swim`.

`=UNIQUE(A2:A8)`

**RESULT (spills down):**
```
Soccer
Track
Swim
```

**WHY:** Instant list of each item, no duplicates.

---

## Sub-Lesson 04b: The Spill Range

`SORT` and `UNIQUE` return MANY results from ONE formula. The results **spill** into the cells below/right.

- A blue border shows the spill range.
- `#SPILL!` error means something is **blocking** the space where results need to go. Clear those cells.

**WHY:** These are dynamic — change the source data and the spill updates itself.

---

## Sub-Lesson 04b: RANDBETWEEN()

**SYNTAX:** `=RANDBETWEEN(bottom, top)`

**Worked example:**

`=RANDBETWEEN(1, 100)`

**RESULT:** a random whole number from 1 to 100 (e.g., **47**). It recalculates every time the sheet changes — press **F9** to reroll.

**WHY:** Generate practice data, dice rolls, random picks.

---

## Sub-Lesson 04b: SEQUENCE()

**SYNTAX:** `=SEQUENCE(rows, [columns], [start], [step])`

**Worked example:**

`=SEQUENCE(5, 1, 10, 5)`

**RESULT (spills down):**
```
10
15
20
25
30
```

5 rows, starting at 10, stepping by 5. Great for numbering and calendars.

---

## Sub-Lesson 04c: Format Text (Objective 4.3)

### The idea

Text functions **pull apart** and **rebuild** words and codes. They read a string left-to-right, counting characters.

Coming up: LEFT, RIGHT, MID, UPPER, LOWER, LEN, CONCAT, TEXTJOIN.

**Remember:** spaces count as characters too.

---

## Sub-Lesson 04c: LEFT() and RIGHT()

**SYNTAX:** `=LEFT(text, [num_chars])` and `=RIGHT(text, [num_chars])`

**Worked example:** A2 holds `MCCC-2026`.

- `=LEFT(A2, 4)` → **MCCC** (first 4 characters)
- `=RIGHT(A2, 4)` → **2026** (last 4 characters)

**WHY:** Grab a prefix or a suffix out of a code.

---

## Sub-Lesson 04c: MID()

**SYNTAX:** `=MID(text, start_num, num_chars)`

- `start_num` = position to start (1 = first character)
- `num_chars` = how many to grab

**Worked example:** A2 holds `SE1-1042-JR`.

`=MID(A2, 5, 4)`

**RESULT:** **1042** (starts at character 5, takes 4)

**WHY:** Pull a chunk out of the MIDdle of a string.

---

## Sub-Lesson 04c: UPPER() and LOWER()

**SYNTAX:** `=UPPER(text)` and `=LOWER(text)`

**Worked example:** A2 holds `Ryan McMaster`.

- `=UPPER(A2)` → **RYAN MCMASTER**
- `=LOWER(A2)` → **ryan mcmaster**

**WHY:** Standardize codes to caps, or build lowercase email addresses.

---

## Sub-Lesson 04c: LEN()

**SYNTAX:** `=LEN(text)`

**LEN counts the characters** in a string — including spaces.

**Worked example:** A2 holds `Medina CCC`.

`=LEN(A2)`

**RESULT:** **10** (M-e-d-i-n-a-space-C-C-C)

**WHY:** Validate ID length, check for extra characters.

---

## Sub-Lesson 04c: CONCAT()

**SYNTAX:** `=CONCAT(text1, [text2], ...)`

**CONCAT glues text together** with no spaces or separators added.

**Worked example:** A2 = `Ava`, B2 = `Reyes`.

`=CONCAT(A2, " ", B2)`

**RESULT:** **Ava Reyes** (you added the space `" "` yourself)

**WHY:** Combine first and last names, build codes.

---

## Sub-Lesson 04c: TEXTJOIN()

**SYNTAX:** `=TEXTJOIN(delimiter, ignore_empty, text1, ...)`

TEXTJOIN puts a **delimiter** between every piece automatically.

**Worked example:** A2:C2 = `Ava`, `M`, `Reyes`.

`=TEXTJOIN("-", TRUE, A2:C2)`

**RESULT:** **Ava-M-Reyes**

`ignore_empty = TRUE` skips blank cells so you never get `Ava--Reyes`.

---

## Sub-Lesson 04c: Building an email

Combine text functions to build a real email address.

A2 = `Ava`, B2 = `Reyes`:

`=LOWER(CONCAT(LEFT(A2,1), B2, "@mccc.edu"))`

**RESULT:** **areyes@mccc.edu**

- `LEFT(A2,1)` grabs `A`
- `CONCAT` glues `A` + `Reyes` + `@mccc.edu`
- `LOWER` makes it all lowercase

---

## Quick Function Map

| Job | Function |
|---|---|
| Add / average | SUM, AVERAGE |
| Highest / lowest | MAX, MIN |
| Count numbers / anything / blanks | COUNT, COUNTA, COUNTBLANK |
| Make a decision | IF |
| Sort / de-duplicate | SORT, UNIQUE |
| Generate numbers | RANDBETWEEN, SEQUENCE |
| Slice text | LEFT, RIGHT, MID |
| Case / length | UPPER, LOWER, LEN |
| Merge text | CONCAT, TEXTJOIN |

---

## You Can Now...

- Use relative, absolute, and mixed references (and the **F4** key)
- Reference named ranges and table columns
- Calculate with SUM, AVERAGE, MAX, MIN
- Count with COUNT, COUNTA, COUNTBLANK; decide with IF
- Sort and de-duplicate with SORT and UNIQUE
- Generate data with RANDBETWEEN and SEQUENCE
- Slice, case, measure, and merge text

Next: the **Walkthrough** — you type every formula yourself.

---
