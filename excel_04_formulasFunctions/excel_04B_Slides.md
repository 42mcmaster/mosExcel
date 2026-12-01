---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 4B: IF, COUNT, and Dynamic Array Functions
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 4B: What This Lesson Covers

Objectives:
- **4.2 Calculate and transform data**

After the slides: **Walkthrough 4B**, then **Task 4B**.

---

## Lesson 4B: COUNT()

**SYNTAX:** `=COUNT(value1, [value2], ...)`

**COUNT only counts cells that hold NUMBERS.**

**Worked example:** A2:A6 hold `88, "absent", 79, 100, 63`.

`=COUNT(A2:A6)`

**RESULT:** **4** (the word "absent" is not a number)

---

## Lesson 4B: COUNTA()

**SYNTAX:** `=COUNTA(value1, [value2], ...)`

**COUNTA counts every cell that is NOT empty** — numbers, text, anything.

**Worked example:** A2:A6 hold `88, "absent", 79, 100, 63`.

`=COUNTA(A2:A6)`

**RESULT:** **5** (text counts too)

---

## Lesson 4B: COUNTBLANK()

**SYNTAX:** `=COUNTBLANK(range)`

**COUNTBLANK counts the EMPTY cells.**

**Worked example:** A2:A6 hold `88, (empty), 79, (empty), 63`.

`=COUNTBLANK(A2:A6)`

**RESULT:** **2**

**Memory trick:** COUNT = numbers, COUNT**A** = **A**nything, COUNT**BLANK** = empties.

---

## Lesson 4B: IF()

**SYNTAX:** `=IF(logical_test, value_if_true, value_if_false)`

**Worked example:** Score is in B2. Passing is 60 or higher.

`=IF(B2>=60, "Pass", "Fail")`

**RESULT:** If B2 is 85 → **Pass**. If B2 is 52 → **Fail**.

**Rule:** Text answers go in **"quotation marks"**; numbers do not.

---

## Lesson 4B: IF() comparison operators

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

## Lesson 4B: SORT()

**SYNTAX:** `=SORT(array, [sort_index], [sort_order], [by_col])`

- `sort_index` = which column to sort by (1 = first)
- `sort_order` = **1** ascending, **-1** descending

**Worked example:** A2:B6 hold names and scores.

`=SORT(A2:B6, 2, -1)`

**RESULT:** the whole list, highest score first. This is a **spill** — one formula fills many cells.

---

## Lesson 4B: UNIQUE()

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

## Lesson 4B: The Spill Range

`SORT` and `UNIQUE` return MANY results from ONE formula. The results **spill** into the cells below/right.

- A blue border shows the spill range.
- `#SPILL!` error means something is **blocking** the space where results need to go. Clear those cells.

**WHY:** These are dynamic — change the source data and the spill updates itself.

---

## Lesson 4B: RANDBETWEEN()

**SYNTAX:** `=RANDBETWEEN(bottom, top)`

**Worked example:**

`=RANDBETWEEN(1, 100)`

**RESULT:** a random whole number from 1 to 100 (e.g., **47**). It recalculates every time the sheet changes — press **F9** to reroll.

**WHY:** Generate practice data, dice rolls, random picks.

---

## Lesson 4B: SEQUENCE()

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

## Lesson 4B: You Can Now...

- Count with COUNT, COUNTA, and COUNTBLANK
- Make decisions with IF
- Sort and de-duplicate with SORT and UNIQUE
- Generate numbers with RANDBETWEEN and SEQUENCE

**Next:** Walkthrough 4B — you'll do each of these hands-on in Excel.
