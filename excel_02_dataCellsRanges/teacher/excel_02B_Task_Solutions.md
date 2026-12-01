# Excel Lesson 2B: Named Ranges and Visual Summaries
## TEACHER KEY — Task 2B
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **5 points**. Grade the finished `.xlsx`.

**Fast-grade tip:** Open the file. Click the Name Box dropdown for `QuarterTotals`, check the Company Total cell, and look for sparklines in column F, data bars on the totals, a color scale on the months, and green fill on values over 1400. **Home → Conditional Formatting → Manage Rules** lists all the rules.

---

## Answer Key

| # | Task | How to check / expected result |
|---|------|--------------------------------|
| 1 | Q1 Total formula | E2:E6 (E3:E7 after the row insert) are `=SUM(B2:D2)` formulas. |
| 2 | Title row + Merge & Center | `First Quarter Sales` merged and centered across A1:E1. |
| 3 | Number format | Sales and totals show Comma or Currency with no decimals. |
| 4 | Named range `QuarterTotals` | **Formulas → Name Manager** shows `QuarterTotals` = E3:E7. |
| 5 | Company Total | Label `Company Total` next to `=SUM(QuarterTotals)` = **18,940**. |
| 6 | Name Manager | Nothing to check in the file — the name existing (item 4) is enough. |
| 7 | Sparklines | Line sparklines in F3:F7, one per store, each using that store's Jan–Mar cells. |
| 8 | Data Bars | Data bars on the Q1 Total values. |
| 9 | Color Scale | 3-color scale on the Jan/Feb/Mar values (B3:D7). |
| 10 | Greater Than 1400 | Green fill on 5 cells: Akron Feb (1450), Medina Mar (1500), Wooster Jan/Feb/Mar (1600, 1580, 1620). |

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

- **Named range typed with a space** (`Quarter Totals`) → Excel rejects it. (Item 4)
- **Sparklines all point to the same row** → every sparkline looks the same. (Item 7)
- **Greater Than or Equal** used → Strongsville Mar (1400) also turns green. Note it. (Item 10)
- **Color scale includes the totals** column. Note it. (Item 9)

---

## Answer Values

| Store | Jan | Feb | Mar | Q1 Total |
|---|---|---|---|---|
| Akron | 1200 | 1450 | 1310 | 3960 |
| Medina | 980 | 1020 | 1500 | 3500 |
| Wooster | 1600 | 1580 | 1620 | 4800 |
| Brunswick | 750 | 890 | 1010 | 2650 |
| Strongsville | 1340 | 1290 | 1400 | 4030 |
| **Company Total** | | | | **18940** |
