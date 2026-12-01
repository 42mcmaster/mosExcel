# Excel Lesson 4C: Text Functions
## TEACHER KEY — Task 4C
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **5 points**. Grade the finished `.xlsx`.

**Fast-grade tip:** Click D2, E2, F2, and I2 and check the formula bar — every result must come from a formula. Emails must be all lowercase.

---

## Answer Key

| # | Task | How to check / expected result |
|---|------|--------------------------------|
| 1 | LEFT department | D2 `=LEFT(C2,3)` → MKT, ENG, MKT, FIN, ENG. |
| 2 | MID ID number | E2 `=MID(C2,5,4)` → 1042, 2087, 3391, 4410, 5578. |
| 3 | RIGHT location | F2 `=RIGHT(C2,3)` → CLE, COL, CLE, AKR, COL. |
| 4 | UPPER last name | G2 `=UPPER(B2)` → REYES, OKAFOR, NGUYEN, SANTOS, KAPOOR. |
| 5 | LEN of ID | H2 `=LEN(C2)` → 12 for every row (hyphens count). |
| 6 | Email | I2 `=LOWER(CONCAT(LEFT(A2,1),B2,"@mccc.edu"))` → areyes@mccc.edu. Accept `&` instead of CONCAT. |
| 7 | Badge TEXTJOIN | J2 `=TEXTJOIN("-",TRUE,D2,E2,F2)` → MKT-1042-CLE. |
| 8 | UNIQUE departments | L2 `=UNIQUE(D2:D6)` → MKT, ENG, FIN. |
| 9 | SORT by last name | N2 `=SORT(A2:B6,2,1)` → Kapoor, Nguyen, Okafor, Reyes, Santos. |

## Scoring (out of 5)

| Score | What it looks like |
|-------|--------------------|
| **5** | All items done, or only one or two small things missing |
| **4** | Several items missing or wrong |
| **3** | About half the items done |
| **2** | A real attempt, but most items missing or wrong |
| **0** | No file turned in |

Use the answer key to note what each student missed.

---

## Common Student Mistakes

- **MID starting at 4** → grabs the hyphen (`-104`). (Item 2)
- **Forgot LOWER** → emails come out mixed case. (Item 6)
- **LEN shows 10** → they counted by hand and skipped the hyphens. (Item 5)
- **SORT by first name** (sort_index 1 instead of 2). (Item 9)
- **Typed results by hand** → check the formula bar.

---

## Full Expected Output

| First | Last | ID | Dept | IDNum | Location | LastUpper | IDLength | Email | Badge |
|---|---|---|---|---|---|---|---|---|---|
| Ava | Reyes | MKT-1042-CLE | MKT | 1042 | CLE | REYES | 12 | areyes@mccc.edu | MKT-1042-CLE |
| Marcus | Okafor | ENG-2087-COL | ENG | 2087 | COL | OKAFOR | 12 | mokafor@mccc.edu | ENG-2087-COL |
| Lena | Nguyen | MKT-3391-CLE | MKT | 3391 | CLE | NGUYEN | 12 | lnguyen@mccc.edu | MKT-3391-CLE |
| Diego | Santos | FIN-4410-AKR | FIN | 4410 | AKR | SANTOS | 12 | dsantos@mccc.edu | FIN-4410-AKR |
| Priya | Kapoor | ENG-5578-COL | ENG | 5578 | COL | KAPOOR | 12 | pkapoor@mccc.edu | ENG-5578-COL |
