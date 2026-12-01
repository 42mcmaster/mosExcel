# Excel Lesson 01: Manage Worksheets and Workbooks
## TEACHER KEY — Task 01b (Team Roster)
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Grading Overview

Total: **50 points**. Performance task — grade the finished `.xlsx` and `.pdf`. This task emphasizes **views (1.4)** and **prepare-to-share (1.5)**. Exact verification steps below.

**Fast-grade tip:** Check sheet names (`Roster`, `Notes`), Name Box dropdown for `PointsCol`, the E2 formula result, the QAT for an added button, File → Info properties, Review tab for the **Note** (not comment), and that both Protect Sheet and Protect Workbook are ON (Review → the buttons show highlighted).

---

## Answer Key with Exact Steps

| # | Task | Exact steps to verify / expected result | Pts |
|---|------|------------------------------------------|-----|
| 1 | Import CSV to A1 | **Data → From Text/CSV** → `roster.csv` → **Load**. 8 data rows. | 4 |
| 2 | Rename `Roster` | Double-click tab → `Roster`. | 2 |
| 3 | Add sheet `Notes` | **+** by the tabs (or right-click → Insert) → rename `Notes`. | 2 |
| 4 | Find `Riley` | `Ctrl+F` → `Riley` → Find Next lands on the Riley cell. | 3 |
| 5 | Named range `PointsCol` | Select 8 Points cells → `PointsCol` in Name Box → Enter; confirm via dropdown. | 4 |
| 6 | Freeze top row | **View → Freeze Panes → Freeze Top Row**. | 3 |
| 7 | Show Formulas toggle + E2 formula | `Ctrl+`` ` `` on then off. E1 = `Total`, E2 = `=C2*D2` showing **320** (10×32? no — 10×215... see note). Result must show, not the formula. | 4 |
| 8 | QAT button added | Right-click a ribbon button → **Add to Quick Access Toolbar** (Format Painter or any). | 3 |
| 9 | Page Break Preview + back | **View → Page Break Preview**, then **Normal**. | 2 |
| 10 | Landscape | **Page Layout → Orientation → Landscape**. | 2 |
| 11 | Footer file name + date | Footer: left = **File Name** (`&[File]`), right = **Current Date** (`&[Date]`). | 4 |
| 12 | Title + author/tag | **File → Info → Properties**: Title `Team Roster`, Tag/Author `athletics`. | 3 |
| 13 | Print area | Select roster incl. Total col → **Page Layout → Print Area → Set Print Area**. | 3 |
| 14 | Note on B4 | B4 → **Review → Notes → New Note** → `Confirm position.` | 3 |
| 15 | Accessibility Checker run | **File → Info → Check for Issues → Check Accessibility** (or **Review → Check Accessibility**). | 2 |
| 16 | Protect sheet `Roster` | **Review → Protect Sheet** (blank password) → OK. Cells no longer editable. | 3 |
| 17 | Protect workbook structure | **Review → Protect Workbook** → Structure checked → OK. | 3 |
| 18 | Save `.xlsx` | `LastName_01b_Roster.xlsx`. | 1 |
| 19 | Export `.pdf` | `LastName_01b_Roster.pdf`, landscape, print area. | 1 |

**Total: 50**

---

## Note on Item 7 formula

Row 2 is Jordan: Number=10, Points=215. So `=C2*D2` = **10 × 215 = 2150**. (The result value doesn't matter for grading — what matters is that a valid formula is entered and the cell shows the **result**, not the formula text, proving Show Formulas was toggled back off.)

---

## Common Student Mistakes (dock accordingly)

- **Added a Comment instead of a Note** on item 14 — the task specifically requires a **Note** (Review → Notes → New Note). Dock if it's a threaded comment.
- **Left Show Formulas ON** so E2 shows `=C2*D2` as text — dock 1 pt on item 7; they didn't toggle it back.
- **Only protected the sheet, not the workbook** (or vice versa) — items 16 and 17 are separate; verify both buttons appear active on the Review tab.
- **Password added** on Protect Sheet — they were told to leave it blank; not wrong, but note it so you can still open the file.
- **Named range with a space** — reject `Points Col`; accept `PointsCol`.
- **Footer text typed in a cell** rather than the footer area — no credit for item 11.
- **PDF exported before setting landscape/print area** — dock the relevant items.

---

## Sample Correct Values

- `PointsCol` = 215, 180, 142, 198, 176, 120, 205, 167.
- E2 result = 2150 (Jordan: 10 × 215).
- Footer codes: `&[File]` (left), `&[Date]` (right).
- Title = `Team Roster`; Tag/Author = `athletics`.
