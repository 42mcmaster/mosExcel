---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 4C: Text Functions
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 4C: What This Lesson Covers

Objectives:
- **4.3 Format and modify text**

After the slides: **Walkthrough 4C**, then **Task 4C**.

---

## Lesson 4C: Format Text (Objective 4.3)

### The idea

Text functions **pull apart** and **rebuild** words and codes. They read a string left-to-right, counting characters.

Coming up: LEFT, RIGHT, MID, UPPER, LOWER, LEN, CONCAT, TEXTJOIN.

**Remember:** spaces count as characters too.

---

## Lesson 4C: LEFT() and RIGHT()

**SYNTAX:** `=LEFT(text, [num_chars])` and `=RIGHT(text, [num_chars])`

**Worked example:** A2 holds `MCCC-2026`.

- `=LEFT(A2, 4)` → **MCCC** (first 4 characters)
- `=RIGHT(A2, 4)` → **2026** (last 4 characters)

**WHY:** Grab a prefix or a suffix out of a code.

---

## Lesson 4C: MID()

**SYNTAX:** `=MID(text, start_num, num_chars)`

- `start_num` = position to start (1 = first character)
- `num_chars` = how many to grab

**Worked example:** A2 holds `SE1-1042-JR`.

`=MID(A2, 5, 4)`

**RESULT:** **1042** (starts at character 5, takes 4)

**WHY:** Pull a chunk out of the MIDdle of a string.

---

## Lesson 4C: UPPER() and LOWER()

**SYNTAX:** `=UPPER(text)` and `=LOWER(text)`

**Worked example:** A2 holds `Ryan McMaster`.

- `=UPPER(A2)` → **RYAN MCMASTER**
- `=LOWER(A2)` → **ryan mcmaster**

**WHY:** Standardize codes to caps, or build lowercase email addresses.

---

## Lesson 4C: LEN()

**SYNTAX:** `=LEN(text)`

**LEN counts the characters** in a string — including spaces.

**Worked example:** A2 holds `Medina CCC`.

`=LEN(A2)`

**RESULT:** **10** (M-e-d-i-n-a-space-C-C-C)

**WHY:** Validate ID length, check for extra characters.

---

## Lesson 4C: CONCAT()

**SYNTAX:** `=CONCAT(text1, [text2], ...)`

**CONCAT glues text together** with no spaces or separators added.

**Worked example:** A2 = `Ava`, B2 = `Reyes`.

`=CONCAT(A2, " ", B2)`

**RESULT:** **Ava Reyes** (you added the space `" "` yourself)

**WHY:** Combine first and last names, build codes.

---

## Lesson 4C: TEXTJOIN()

**SYNTAX:** `=TEXTJOIN(delimiter, ignore_empty, text1, ...)`

TEXTJOIN puts a **delimiter** between every piece automatically.

**Worked example:** A2:C2 = `Ava`, `M`, `Reyes`.

`=TEXTJOIN("-", TRUE, A2:C2)`

**RESULT:** **Ava-M-Reyes**

`ignore_empty = TRUE` skips blank cells so you never get `Ava--Reyes`.

---

## Lesson 4C: Building an email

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

## Lesson 4C: You Can Now...

- Pull text apart with LEFT, RIGHT, and MID
- Change case with UPPER and LOWER, and count with LEN
- Join text with CONCAT and TEXTJOIN

**Next:** Walkthrough 4C — you'll do each of these hands-on in Excel.
