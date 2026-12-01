# Excel Lesson 04: Perform Operations with Formulas and Functions
## Task 04b — SOLUTION KEY (Text Functions)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Summary

**Total: 50 points.** Award full points only when the result is produced by the CORRECT text function, not typed by hand. Check the formula bar. Case matters in the email outputs (must be lowercase) and length must be exact.

---

## Expected Formulas by Cell (row 2 shown; students fill down through row 6)

| Cell | Expected Formula | Result (row 2) |
|---|---|---|
| D2 | `=LEFT(C2,3)` | MKT |
| E2 | `=MID(C2,5,4)` | 1042 |
| F2 | `=RIGHT(C2,3)` | CLE |
| G2 | `=UPPER(B2)` | REYES |
| H2 | `=LEN(C2)` | 12 |
| I2 | `=LOWER(CONCAT(LEFT(A2,1),B2,"@mccc.edu"))` | areyes@mccc.edu |
| J2 | `=TEXTJOIN("-",TRUE,D2,E2,F2)` | MKT-1042-CLE |
| L2 | `=UNIQUE(D2:D6)` | MKT / ENG / FIN (spills) |
| N2 | `=SORT(A2:B6,2,1)` | staff by last name (spills) |

---

## Full Expected Output Table

| First | Last | ID | Dept (D) | IDNum (E) | Location (F) | LastUpper (G) | IDLength (H) | Email (I) | Badge (J) |
|---|---|---|---|---|---|---|---|---|---|
| Ava | Reyes | MKT-1042-CLE | MKT | 1042 | CLE | REYES | 12 | areyes@mccc.edu | MKT-1042-CLE |
| Marcus | Okafor | ENG-2087-COL | ENG | 2087 | COL | OKAFOR | 12 | mokafor@mccc.edu | ENG-2087-COL |
| Lena | Nguyen | MKT-3391-CLE | MKT | 3391 | CLE | NGUYEN | 12 | lnguyen@mccc.edu | MKT-3391-CLE |
| Diego | Santos | FIN-4410-AKR | FIN | 4410 | AKR | SANTOS | 12 | dsantos@mccc.edu | FIN-4410-AKR |
| Priya | Kapoor | ENG-5578-COL | ENG | 5578 | COL | KAPOOR | 12 | pkapoor@mccc.edu | ENG-5578-COL |

**UNIQUE (L2 spill):** MKT, ENG, FIN
**SORT by last name ascending (N2 spill):**

| First | Last |
|---|---|
| Priya | Kapoor |
| Lena | Nguyen |
| Marcus | Okafor |
| Ava | Reyes |
| Diego | Santos |

---

## Step-by-Step Answer Key

### Task 1 — LEFT department (5 pts)
- `=LEFT(C2,3)` → MKT, ENG, MKT, FIN, ENG. Grading: 5 pts filled correctly.

### Task 2 — MID id number (6 pts)
- `=MID(C2,5,4)` → 1042, 2087, 3391, 4410, 5578. Start position **5** (after "XXX-"), length **4**.
- Grading: 6 pts. Deduct 3 if start position is wrong (e.g., 4 grabs the hyphen).

### Task 3 — RIGHT location (5 pts)
- `=RIGHT(C2,3)` → CLE, COL, CLE, AKR, COL. Grading: 5 pts.

### Task 4 — UPPER last name (5 pts)
- `=UPPER(B2)` → REYES, OKAFOR, NGUYEN, SANTOS, KAPOOR. Grading: 5 pts.

### Task 5 — LEN of ID (5 pts)
- `=LEN(C2)` → 12 for every row (3 + 1 + 4 + 1 + 3 = 12; hyphens count). Grading: 5 pts. If a student says 10, they forgot the two hyphens.

### Task 6 — Email CONCAT + LOWER (8 pts)
- `=LOWER(CONCAT(LEFT(A2,1),B2,"@mccc.edu"))` → areyes@mccc.edu, mokafor@mccc.edu, etc.
- Grading: 8 pts if correct AND lowercase. Deduct 4 if not wrapped in LOWER (mixed case). Accept `&` concatenation (`=LOWER(LEFT(A2,1)&B2&"@mccc.edu")`) as equivalent.

### Task 7 — Badge TEXTJOIN (6 pts)
- `=TEXTJOIN("-",TRUE,D2,E2,F2)` → rebuilds MKT-1042-CLE etc.
- Grading: 6 pts. Deduct 3 if they used CONCAT and manually added hyphens incorrectly, or omitted the delimiter.

### Task 8 — UNIQUE departments (5 pts)
- `=UNIQUE(D2:D6)` spills MKT, ENG, FIN (order of first appearance).
- Grading: 5 pts if it spills the three unique values with no duplicates.

### Task 9 — SORT by last name (5 pts)
- `=SORT(A2:B6,2,1)` spills the five people ordered by last name ascending (Kapoor → Santos).
- Grading: 5 pts. Deduct 2 if sort_order or sort_index is wrong (e.g., sorted by first name, or descending).

---

## Point Checklist (50 total)

- [ ] Task 1 — LEFT Dept (5)
- [ ] Task 2 — MID IDNum, start 5 length 4 (6)
- [ ] Task 3 — RIGHT Location (5)
- [ ] Task 4 — UPPER last name (5)
- [ ] Task 5 — LEN = 12 (5)
- [ ] Task 6 — lowercase email via CONCAT + LOWER (8)
- [ ] Task 7 — TEXTJOIN badge with hyphen (6)
- [ ] Task 8 — UNIQUE departments spill (5)
- [ ] Task 9 — SORT by last name ascending (5)

**Common student errors:** MID starting at position 4 (grabs a hyphen) instead of 5; forgetting LOWER so emails come out mixed-case; using LEN and getting 10 because they didn't count the two hyphens; CONCAT with no spaces where a separator was needed; SORT with the wrong sort_index (sorting by First instead of Last); typing results by hand instead of using a formula.
