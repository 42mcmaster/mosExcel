# Excel Lesson 04: Perform Operations with Formulas and Functions
## Study Guide & Function Reference
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## How to Use This Guide

This is your complete reference for every function and reference type on MO-210 Domain 4. Each function shows the exact syntax, a worked example, and the result you should get. Check a box when you can write the function from memory. Remember the single rule that unlocks the entire lesson:

> **Every formula starts with `=`.** No equals sign means Excel treats what you typed as plain text, not a calculation. If a formula shows up as literal text in the cell, you forgot the `=`.

Anything in **[square brackets]** in a syntax line is **optional** — you can leave it out and Excel uses a default.

---

## Which Sections Go With Each Lesson

Lesson 4 is taught in 3 parts. Use this table to find the sections for the part you are on.

| Lesson | Topic | Study Guide sections |
|--------|-------|----------------------|
| **4A** | References and Basic Math | [Anatomy of a Formula](#anatomy-of-a-formula), [Objective 4.1](#objective-41--insert-references), [Math and statistics functions](#math-and-statistics-functions) |
| **4B** | IF, COUNT, and Dynamic Array Functions | [Counting functions](#counting-functions), [Conditional logic](#conditional-logic--if), [Sorting and de-duplicating (dynamic arrays)](#sorting-and-de-duplicating-dynamic-arrays), [Generating data](#generating-data) |
| **4C** | Text Functions | [Objective 4.3](#objective-43--format-and-modify-text) |

---

## Anatomy of a Formula

Every function has the same parts. Learn the vocabulary once and every function makes sense:

```
=  SUM  (  B2:B6 ,  D2  )
|   |   |    |       |
|   |   |    |       └── second argument
|   |   |    └────────── first argument
|   |   └─────────────── opening parenthesis (arguments go inside)
|   └─────────────────── function name (not case-sensitive: sum = SUM)
└─────────────────────── the equals sign that starts EVERY formula
```

- **Arguments** are separated by **commas**. In some regions Excel uses semicolons — this school uses commas.
- Close every `(` with a matching `)`. Excel color-codes matching pairs to help.
- You can type a function or use the **Insert Function** wizard (**fx** button by the formula bar) to be guided argument-by-argument.

### How to enter a formula (three ways)
- [ ] **Type it** directly in the cell, then press **Enter**.
- [ ] **Point and click:** type `=SUM(`, then drag across the cells with the mouse, and Excel writes the range for you.
- [ ] **AutoSum:** click below/right of your numbers → **AutoSum (Σ)** → **Enter**.

### Order of operations (PEMDAS)
Excel evaluates math in this order, just like your math class:

1. **P**arentheses `( )`
2. **E**xponents `^`
3. **M**ultiplication `*` and **D**ivision `/` (left to right)
4. **A**ddition `+` and **S**ubtraction `-` (left to right)

**Example:** `=2+3*4` returns **14** (multiply first), but `=(2+3)*4` returns **20** (parentheses first). When in doubt, add parentheses to force the order you want.

---

## Objective 4.1 — Insert References

### The four reference types

| Type | Looks like | What locks | Copies how |
|---|---|---|---|
| Relative | `A1` | nothing | column AND row shift |
| Absolute | `$A$1` | column + row | never moves |
| Mixed (row locked) | `A$1` | row only | column shifts, row stays |
| Mixed (column locked) | `$A1` | column only | row shifts, column stays |

- [ ] I can write all four and explain what shifts when copied.
- [ ] I know `$` means "lock this part."

### The F4 key (reference toggle)

- [ ] Click inside a reference in the formula bar and press **F4** to cycle: `A1` → `$A$1` → `A$1` → `$A1` → back to `A1`.
- **Why it matters:** far faster than typing dollar signs. Press F4 once for full absolute.

### Named ranges

- [ ] **Create:** select the cell/range → click the **Name Box** (left of the formula bar) → type a name → **Enter**.
- [ ] **Or:** **Formulas** tab → **Defined Names** group → **Define Name**.
- [ ] **Use:** type the name in a formula, e.g., `=B2*TaxRate`.
- [ ] **Manage:** **Formulas** tab → **Name Manager** to edit or delete names.
- **Rules:** names cannot start with a number, cannot contain spaces (use `_` or CamelCase), and act like absolute references automatically.

### Structured references (Excel Tables)

- [ ] Turn a range into a table first: **Insert** tab → **Table** (or **Ctrl+T**).
- [ ] Reference a whole column: `=SUM(Table1[Sales])`.
- [ ] Reference the current row's cell: `=[@Price]*[@Qty]` inside the table.
- [ ] The `#All`, `#Headers`, `#Data`, `#Totals` specifiers target parts of the table.
- **Why:** formulas keep working automatically as rows are added to the table.

---

## Objective 4.2 — Calculate and Transform Data

### Math and statistics functions

| Function | Syntax | Example | Result |
|---|---|---|---|
| SUM | `=SUM(number1,[number2],...)` | `=SUM(B2:B6)` | adds all values (e.g., 425) |
| AVERAGE | `=AVERAGE(number1,[number2],...)` | `=AVERAGE(B2:B6)` | the mean (e.g., 85) |
| MAX | `=MAX(number1,[number2],...)` | `=MAX(B2:B6)` | largest value (e.g., 100) |
| MIN | `=MIN(number1,[number2],...)` | `=MIN(B2:B6)` | smallest value (e.g., 63) |

- [ ] I can use a **range** (`B2:B6`) or a list (`B2,C2,D2`) as the arguments.
- [ ] I know AVERAGE, MAX, and MIN **ignore blank cells** but DO count a cell holding 0.
- [ ] **AutoSum shortcut:** **Home** tab → **Editing** → **AutoSum (Σ)**, or **Alt + =**. Its arrow offers Sum, Average, Count Numbers, Max, Min.

### Counting functions

| Function | Syntax | Counts | Example | Result |
|---|---|---|---|---|
| COUNT | `=COUNT(value1,...)` | cells with **numbers only** | `=COUNT(A2:A6)` where one cell is text | 4 |
| COUNTA | `=COUNTA(value1,...)` | cells that are **not empty** (any type) | `=COUNTA(A2:A6)` | 5 |
| COUNTBLANK | `=COUNTBLANK(range)` | **empty** cells | `=COUNTBLANK(A2:A6)` with 2 blanks | 2 |

- [ ] Memory hook: COUNT = **numbers**, COUNTA = **A**nything, COUNTBLANK = **empties**.
- [ ] COUNTBLANK takes a single **range** (not a list of separate values).

### Conditional logic — IF()

- **Syntax:** `=IF(logical_test, value_if_true, value_if_false)`
- **Example:** `=IF(B2>=60, "Pass", "Fail")` → returns **Pass** if B2 is 60+, else **Fail**.

| Operator | Meaning | Example |
|---|---|---|
| `=` | equal to | `=IF(A2="Yes","Go","Stop")` |
| `>` | greater than | `=IF(B2>90,"A","")` |
| `<` | less than | `=IF(B2<60,"Fail","")` |
| `>=` | greater than or equal | `=IF(B2>=60,"Pass","Fail")` |
| `<=` | less than or equal | `=IF(B2<=0,"Empty","OK")` |
| `<>` | not equal to | `=IF(C2<>"","Done","Missing")` |

- [ ] Text results MUST be in **"double quotes"**; numbers are typed without quotes.
- [ ] The comparison goes in the FIRST argument; the two outcomes follow, separated by commas.

### Sorting and de-duplicating (dynamic arrays)

| Function | Syntax | Example | Result |
|---|---|---|---|
| SORT | `=SORT(array,[sort_index],[sort_order],[by_col])` | `=SORT(A2:B6,2,-1)` | list sorted by column 2, descending |
| UNIQUE | `=UNIQUE(array,[by_col],[exactly_once])` | `=UNIQUE(A2:A10)` | each value once, duplicates removed |

- [ ] `sort_index` = which column to sort on (1 = first column of the array).
- [ ] `sort_order` = **1** ascending (default), **-1** descending.
- [ ] Both **spill** results into the cells below/right — you write ONE formula.
- [ ] `#SPILL!` means the spill area is blocked; clear the cells in the way.

### Generating data

| Function | Syntax | Example | Result |
|---|---|---|---|
| RANDBETWEEN | `=RANDBETWEEN(bottom,top)` | `=RANDBETWEEN(1,100)` | random whole number 1–100 |
| SEQUENCE | `=SEQUENCE(rows,[columns],[start],[step])` | `=SEQUENCE(5,1,10,5)` | 10,15,20,25,30 (spills) |

- [ ] RANDBETWEEN is **volatile** — it rerolls on every recalculation; press **F9** to force a new value.
- [ ] SEQUENCE spills a grid; leave the cells below/right empty so it has room.

---

## Objective 4.3 — Format and Modify Text

### Slicing text

| Function | Syntax | Example (A2 = `SE1-1042-JR`) | Result |
|---|---|---|---|
| LEFT | `=LEFT(text,[num_chars])` | `=LEFT(A2,3)` | `SE1` |
| RIGHT | `=RIGHT(text,[num_chars])` | `=RIGHT(A2,2)` | `JR` |
| MID | `=MID(text,start_num,num_chars)` | `=MID(A2,5,4)` | `1042` |

- [ ] Positions start at **1** (the first character). Spaces and hyphens count as characters.
- [ ] If you omit `num_chars` in LEFT/RIGHT, it defaults to **1**.
- [ ] MID needs BOTH a start position AND how many characters to take.

### Case and length

| Function | Syntax | Example (A2 = `Medina CCC`) | Result |
|---|---|---|---|
| UPPER | `=UPPER(text)` | `=UPPER(A2)` | `MEDINA CCC` |
| LOWER | `=LOWER(text)` | `=LOWER(A2)` | `medina ccc` |
| LEN | `=LEN(text)` | `=LEN(A2)` | `10` (space counts) |

- [ ] UPPER/LOWER change case; the text itself is unchanged, just re-cased.
- [ ] LEN counts EVERY character, including spaces and punctuation.

### Merging text

| Function | Syntax | Example | Result |
|---|---|---|---|
| CONCAT | `=CONCAT(text1,[text2],...)` | `=CONCAT(A2," ",B2)` where A2=`Ava`, B2=`Reyes` | `Ava Reyes` |
| TEXTJOIN | `=TEXTJOIN(delimiter,ignore_empty,text1,...)` | `=TEXTJOIN("-",TRUE,A2,B2,C2)` | `Ava-M-Reyes` |

- [ ] CONCAT glues text with **nothing** between pieces — you add any spaces/separators yourself as `" "`.
- [ ] TEXTJOIN puts the **delimiter** between every piece automatically.
- [ ] TEXTJOIN's `ignore_empty` = **TRUE** skips blanks (no doubled delimiters); **FALSE** keeps them.
- [ ] You can **nest** functions: `=LOWER(CONCAT(LEFT(A2,1),B2,"@mccc.edu"))` builds `areyes@mccc.edu`.

---

## Ribbon & Key Quick-Reference

| Skill | Where |
|---|---|
| AutoSum (Sum/Avg/Count/Max/Min) | Home → Editing → AutoSum (Σ), or **Alt + =** |
| Insert Function wizard | Formulas → **Insert Function (fx)**, or the **fx** button by the formula bar |
| Function Library (categories) | Formulas → Function Library (Math, Text, Logical…) |
| Define a name | Formulas → Defined Names → **Define Name**, or the **Name Box** |
| Name Manager | Formulas → Defined Names → **Name Manager** |
| Make a Table | Insert → **Table**, or **Ctrl+T** |
| Toggle reference type | **F4** (inside a reference) |
| Recalculate sheet | **F9** |
| Show all formulas | Formulas → **Show Formulas**, or **Ctrl + `** (backtick) |

---

## Step-by-Step Recipes

### Recipe A — Copy a formula down with a locked cell
1. Write the formula in the top cell, e.g., `=B2*$E$1` (press **F4** on E1 to lock it).
2. Press **Enter**.
3. Click the cell, grab the **fill handle** (green square, bottom-right), and **double-click** to fill down.
4. Spot-check a lower cell: the relative part shifted, the `$E$1` stayed put.

### Recipe B — Make and use a named range
1. Select the cell/range.
2. Click the **Name Box** → type a name (no spaces) → **Enter**.
3. In any formula, type the name: `=Amount*TaxRate`.

### Recipe C — Pass/Fail with IF
1. Click the result cell.
2. Type `=IF(` then click the score cell, type `>=60,` then `"Pass","Fail")`.
3. **Enter**, then fill down.

### Recipe D — Rank a list with SORT
1. Click an empty cell with room below/right.
2. `=SORT(range, column_to_sort_by, -1)` for descending.
3. **Enter** — the results spill.

### Recipe E — Unique list
1. Click an empty cell.
2. `=UNIQUE(range)`.
3. **Enter** — duplicates are removed as it spills.

### Recipe F — Parse an ID
1. `=LEFT(cell, n)` for the front, `=RIGHT(cell, n)` for the back.
2. `=MID(cell, start, n)` for the middle.

### Recipe G — Build an email
1. `=LOWER(CONCAT(LEFT(First,1), Last, "@mccc.edu"))`.

---

## Worked Examples Gallery

Trace each one character by character. This is exactly how the exam tests you — given the input, predict the output.

### Reference behavior when copied
Start: **C2** contains `=A2*$B$1`. You copy C2 down to C3 and C4.

| Cell | Formula after copy | Why |
|---|---|---|
| C2 | `=A2*$B$1` | original |
| C3 | `=A3*$B$1` | `A2` shifted to `A3` (relative); `$B$1` stayed (absolute) |
| C4 | `=A4*$B$1` | same pattern — the locked cell never moved |

### Math and counting on one data set
Range **B2:B7** holds: `50, 75, (blank), 90, "N/A", 65`.

| Formula | Result | Reason |
|---|---|---|
| `=SUM(B2:B7)` | 280 | 50+75+90+65; text and blank ignored |
| `=AVERAGE(B2:B7)` | 70 | 280 ÷ 4 numbers; blank and "N/A" not counted |
| `=MAX(B2:B7)` | 90 | largest number |
| `=MIN(B2:B7)` | 50 | smallest number |
| `=COUNT(B2:B7)` | 4 | only the four numbers |
| `=COUNTA(B2:B7)` | 5 | four numbers + the "N/A" text |
| `=COUNTBLANK(B2:B7)` | 1 | the single empty cell |

### IF decisions
Cell **A2** holds `88`.

| Formula | Result |
|---|---|
| `=IF(A2>=90,"A","Not A")` | Not A |
| `=IF(A2>=60,"Pass","Fail")` | Pass |
| `=IF(A2=100,"Perfect","Keep going")` | Keep going |
| `=IF(A2<>0,"Has score","Zero")` | Has score |

### Text parsing on `MKT-1042-CLE` (in A2)

| Formula | Result | Reason |
|---|---|---|
| `=LEFT(A2,3)` | MKT | first 3 characters |
| `=MID(A2,5,4)` | 1042 | 4 characters starting at position 5 |
| `=RIGHT(A2,3)` | CLE | last 3 characters |
| `=LEN(A2)` | 12 | 3+1+4+1+3 (hyphens counted) |
| `=UPPER(A2)` | MKT-1042-CLE | already caps, unchanged |
| `=LOWER(A2)` | mkt-1042-cle | all lowercase |

### Merging text  (A2 = `Ava`, B2 = `Reyes`)

| Formula | Result |
|---|---|
| `=CONCAT(A2,B2)` | AvaReyes |
| `=CONCAT(A2," ",B2)` | Ava Reyes |
| `=TEXTJOIN(", ",TRUE,A2,B2)` | Ava, Reyes |
| `=LOWER(CONCAT(LEFT(A2,1),B2))` | areyes |

### Dynamic arrays
Range **A2:A7** holds: `Red, Blue, Red, Green, Blue, Red`.

| Formula | Result (spills) |
|---|---|
| `=UNIQUE(A2:A7)` | Red, Blue, Green |
| `=SORT(A2:A7)` | Blue, Blue, Green, Red, Red, Red |
| `=SORT(UNIQUE(A2:A7))` | Blue, Green, Red |

---

## Practice Check (quiz yourself)

Cover the answers. Say each one out loud, then reveal.

1. What symbol starts every formula? → **`=`**
2. How do you lock a reference with one keystroke? → press **F4**
3. Which counts text: COUNT or COUNTA? → **COUNTA**
4. `=RIGHT("2026-JR",2)` returns? → **JR**
5. `=MID("ABCDEFG",3,2)` returns? → **CD**
6. Which sort order is descending in SORT: 1 or -1? → **-1**
7. What does `#SPILL!` mean? → the spill area is **blocked**
8. Which function removes duplicates? → **UNIQUE**
9. In `=IF(B2>=70,"Y","N")`, what shows if B2 is 70? → **Y** (>= includes 70)
10. `=LEN("Hi Bob")` returns? → **6** (the space counts)
11. What separates arguments inside a function? → a **comma**
12. Which reference does `$C5` keep locked? → the **column** (C)

---

## Common Gotchas

- **The formula shows as text, not a result.** You forgot the leading **=**. (Or the cell is formatted as Text — set it to General and re-enter.)
- **Copying broke my formula — it points at empty cells.** You used a relative reference where you needed **absolute**. Put `$` on the fixed cell (press **F4**).
- **`#SPILL!` error.** SORT, UNIQUE, SEQUENCE need empty space to spill into. Clear the cells below/right of your formula.
- **`#VALUE!` error.** You did math on text, or gave a function the wrong kind of argument (e.g., `=SUM("apple")`).
- **`#NAME?` error.** A function name is misspelled, or you used a range name that doesn't exist. Check spelling and Name Manager.
- **`#DIV/0!` error.** You divided by zero or by an empty cell (common when AVERAGE runs on a fully empty range).
- **COUNT gave a smaller number than expected.** COUNT ignores text — use **COUNTA** to count text and numbers together.
- **IF always returns the same answer.** Check the operator (`>=` vs `>`) and make sure text outcomes are in **"quotes"**.
- **CONCAT smashed words together with no space.** CONCAT adds nothing between pieces — insert `" "` yourself, or use **TEXTJOIN** with a space delimiter.
- **My random number keeps changing.** RANDBETWEEN recalculates constantly. To freeze a value, copy the cell and **Paste Special → Values**.
- **MID returned the wrong chunk.** Remember position **1** is the first character; count carefully, including hyphens and spaces.
- **A named range won't save.** Names can't contain spaces or start with a number. Use `Pass_Line` or `PassLine`.

---

## VOCABULARY

- **Formula** — an expression starting with `=` that Excel calculates (e.g., `=A1+B1`).
- **Function** — a built-in named formula like SUM or IF that takes arguments.
- **Argument** — a value you feed a function, inside its parentheses, separated by commas.
- **Syntax** — the exact required layout of a function's arguments.
- **Reference** — an address pointing to a cell or range (e.g., `B2`, `B2:B6`).
- **Relative reference** — a reference that shifts when copied (e.g., `A1`).
- **Absolute reference** — a locked reference that never moves when copied (e.g., `$A$1`).
- **Mixed reference** — locks only the row (`A$1`) or only the column (`$A1`).
- **F4 key** — cycles a reference through relative, absolute, and mixed forms.
- **Named range** — a friendly name given to a cell or range, used in place of its address.
- **Name Box** — the box left of the formula bar where you name and jump to ranges.
- **Structured reference** — a reference that uses a table and column name, e.g., `Table1[Sales]`.
- **Range** — a rectangular block of cells written `TopLeft:BottomRight` (e.g., `A2:D6`).
- **Fill handle** — the small green square at a cell's corner used to copy formulas.
- **Spill / spill range** — the block of results a dynamic function (SORT, UNIQUE, SEQUENCE) produces from one formula.
- **Delimiter** — the character placed between joined pieces of text (e.g., `-` in TEXTJOIN).
- **Logical test** — the true/false comparison in the first argument of IF.
- **Operator** — a comparison symbol like `>`, `<`, `>=`, `<>`.
- **Volatile function** — one that recalculates on every change (e.g., RANDBETWEEN).
- **Concatenate** — to join separate pieces of text into one string.

---

## MOS OBJECTIVES COVERED

**Domain 4 — Perform Operations by Using Formulas and Functions (MO-210)**

- **4.1 Insert references**
  - Insert relative, absolute, and mixed references
  - Use structured references in formulas (named ranges and named tables)
- **4.2 Calculate and transform data**
  - Perform calculations by using AVERAGE(), MAX(), MIN(), and SUM()
  - Count cells by using COUNT(), COUNTA(), and COUNTBLANK()
  - Perform conditional operations by using IF()
  - Sort data by using SORT()
  - Get unique values by using UNIQUE()
  - Generate numeric data by using RANDBETWEEN() and SEQUENCE()
- **4.3 Format and modify text**
  - Format text by using RIGHT(), LEFT(), and MID()
  - Format text by using UPPER(), LOWER(), and LEN()
  - Format text by using CONCAT() and TEXTJOIN()

When you can write every function above from memory and explain each reference type, you are ready for the Domain 4 tasks and the MOS exam.
