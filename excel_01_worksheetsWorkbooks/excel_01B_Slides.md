---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 1B: Page Setup and Printing
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 1B: What This Lesson Covers

This lesson is part of **Domain 1** of the MO-210 Excel certification.

Objectives:
- **1.3 Format worksheets and workbooks**
- **1.5 Set a print area, configure print settings, save in other formats**

After the slides: **Walkthrough 1B**, then **Task 1B**.

---

## Lesson 1B: Modify Page Setup (1.3)

**WHAT:** Control how the sheet prints — orientation, margins, size, scaling.

**WHERE:** `Page Layout` tab → `Page Setup` group

- **Orientation** — Portrait vs. Landscape
- **Margins** — Normal / Wide / Narrow / Custom
- **Size** — Letter, Legal, etc.
- **Scale to Fit** group → **Width / Height** (fit to pages)

**WHY:** Data that spills off the page looks unprofessional. Page setup tames it.

---

## Lesson 1B: Adjust Row Height & Column Width (1.3)

**WHAT:** Resize rows and columns so data fits.

**WHERE:** `Home` tab → `Cells` group → **Format**

- **Format** → **Row Height** / **Column Width** (type exact number)
- **Format** → **AutoFit Row Height** / **AutoFit Column Width**
- Or **double-click** the border between column letters to autofit.

**What to notice:** `#####` in a cell means the column is too narrow for a number.

---

## Lesson 1B: Customize Headers & Footers (1.3)

**WHAT:** Add repeating text at the top/bottom of every printed page.

**WHERE:** `Insert` tab → `Text` group → **Header & Footer**
(This switches you into **Page Layout** view.)

**Steps:**
1. `Insert` → **Header & Footer**.
2. Click the header/footer box, type text.
3. Use the **Header & Footer** tab buttons: **Page Number**, **Sheet Name**, **Current Date**, **File Name**.

**WHY:** Page numbers and sheet names help readers of a printout.

---

## Lesson 1B: Header/Footer Field Codes

When you insert fields, Excel shows codes like these:

| Field        | Code    |
|--------------|---------|
| Page number  | `&[Page]` |
| Sheet name   | `&[Tab]`  |
| Date         | `&[Date]` |
| File name    | `&[File]` |

**What to notice:** These update automatically. `&[Tab]` always shows the current sheet's name — even if you rename the sheet.

---

## Lesson 1B: Set a Print Area (1.5)

**WHAT:** Print only the cells you choose.

**WHERE:** `Page Layout` tab → `Page Setup` group → **Print Area** → **Set Print Area**

**Steps:**
1. Select the range to print.
2. `Page Layout` → **Print Area** → **Set Print Area**.
3. To undo: **Print Area** → **Clear Print Area**.

**WHY:** You rarely want to print the whole grid — just the report.

---

## Lesson 1B: Configure Print Settings (1.5)

**WHAT:** Set copies, orientation, and scaling before printing.

**WHERE:** `File` → **Print** (`Ctrl + P`)

- **Print Active Sheets / Entire Workbook / Selection**
- **Fit Sheet on One Page** (scaling)
- **Print Titles**: `Page Layout` → **Print Titles** → **Rows to repeat at top**

**What to notice:** The right side shows a **live print preview**.

---

## Lesson 1B: Save & Export in Other Formats (1.5)

**WHAT:** Save the workbook as PDF, CSV, or an older Excel format.

**WHERE:** `File` → **Save As** (or `File` → **Export**)

| Format | When to use |
|--------|-------------|
| `.pdf` | Share a read-only, print-perfect copy |
| `.csv` | Plain data for other programs |
| `.xls` | Very old Excel versions |

**Shortcut:** `F12` opens **Save As** directly.

---

## Lesson 1B: Key Shortcuts

| Task | Shortcut |
|------|----------|
| Print / Print Preview | `Ctrl + P` |
| Save As | `F12` |

---

## Lesson 1B: You Can Now...

- Change orientation, margins, and Scale to Fit
- Set exact or AutoFit row height and column width
- Add headers and footers with field codes
- Set a print area, preview, and save as PDF

**Next:** Walkthrough 1B — you'll do each of these hands-on in Excel.
