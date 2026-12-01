---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 01: Manage Worksheets and Workbooks
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Sub-Lesson 01a: What This Lesson Covers

This is **Domain 1** of the MO-210 Excel certification.

You will learn to:
- **1.1** Import data into workbooks
- **1.2** Navigate within workbooks
- **1.3** Format worksheets and workbooks
- **1.4** Customize options and views
- **1.5** Prepare workbooks for collaboration and distribution

Every skill is something you will actually *do* in Excel — not just read about.

---

## Sub-Lesson 01a: The Excel Screen (Your Map)

Before we click anything, know the parts:

- **Ribbon** — the tabs at the top (File, Home, Insert, Data, etc.)
- **Name Box** — left of the formula bar; shows/goes to cell addresses
- **Formula Bar** — shows what's really in the selected cell
- **Sheet tabs** — bottom-left; each tab is a worksheet
- **Status bar** — bottom; view buttons and quick stats

**WHY:** The exam tells you *where* by ribbon path. Learn the map first.

---

## Sub-Lesson 01b: Import Data from Text Files (1.1)

**WHAT:** Pull data from a `.txt` or `.csv` file into a worksheet.

**WHERE:** `Data` tab → `Get & Transform Data` group → **From Text/CSV**

**Steps:**
1. Click the cell where import should start.
2. `Data` → **From Text/CSV** → pick the file.
3. Preview window opens — check the **Delimiter** (Comma, Tab).
4. Click **Load** (or **Transform Data** to clean first).

**WHY:** Real data lives in exports from other programs. Importing beats retyping.

---

## Sub-Lesson 01b: Delimiters — What They Mean

A **delimiter** is the character that separates columns in a text file.

| File type | Usual delimiter |
|-----------|-----------------|
| `.csv`    | Comma           |
| `.txt`    | Tab or comma    |

**What to notice:** In the import preview, if columns look mashed together, the delimiter is wrong. Change it in the **Delimiter** dropdown until the columns split correctly.

**WHY:** Wrong delimiter = data in the wrong columns.

---

## Sub-Lesson 01b: Import Data from Online Sources (1.1)

**WHAT:** Pull a table from a web page into Excel.

**WHERE:** `Data` tab → `Get & Transform Data` group → **From Web**

**Steps:**
1. `Data` → **From Web**.
2. Paste the page's URL → **OK**.
3. In the **Navigator**, check the table you want.
4. Click **Load**.

**WHY:** Live data (schedules, stats) can refresh instead of being retyped.

---

## Sub-Lesson 01c: Search for Data (1.2)

**WHAT:** Find a value or text anywhere in the workbook.

**WHERE:** `Home` tab → `Editing` group → **Find & Select** → **Find**
**Shortcut:** `Ctrl + F`

**Steps:**
1. `Ctrl + F` → type what you're looking for.
2. Click **Options** to set **Within: Workbook** and **Match case** if needed.
3. **Find Next** or **Find All**.

**WHY:** Big workbooks are too large to scroll. Search jumps straight there.

---

## Sub-Lesson 01c: Navigate to Named Cells & Ranges (1.2)

**WHAT:** Jump to a cell, range, or named area instantly.

**WHERE:** The **Name Box** (left of the formula bar) or `Ctrl + G` (Go To)

**Steps:**
1. Click in the **Name Box**, type a cell like `M50`, press **Enter**.
2. Or click the Name Box dropdown and pick a **named range**.
3. `Ctrl + G` → **Go To** lists named ranges too.

**WHY:** Named ranges (like `SalesData`) are faster and clearer than remembering `B4:F20`.

---

## Sub-Lesson 01c: Insert a Hyperlink (1.2)

**WHAT:** Turn a cell into a clickable link.

**WHERE:** `Insert` tab → `Links` group → **Link**
**Shortcut:** `Ctrl + K`

**Link can point to:**
- A web page (Existing File or Web Page)
- **Place in This Document** (another sheet/cell)
- An email address

**What to notice:** The **Text to display** box controls what the cell shows.

---

## Sub-Lesson 01c: Remove a Hyperlink (1.2)

**WHAT:** Delete a link but keep the text.

**WHERE:** Right-click the cell → **Remove Hyperlink**

**Steps:**
1. Right-click the linked cell.
2. Choose **Remove Hyperlink**.
3. The text stays; the link is gone.

**WHY:** Sometimes you want the words without the clickable link (e.g., printing).

---

## Sub-Lesson 01d: Modify Page Setup (1.3)

**WHAT:** Control how the sheet prints — orientation, margins, size, scaling.

**WHERE:** `Page Layout` tab → `Page Setup` group

- **Orientation** — Portrait vs. Landscape
- **Margins** — Normal / Wide / Narrow / Custom
- **Size** — Letter, Legal, etc.
- **Scale to Fit** group → **Width / Height** (fit to pages)

**WHY:** Data that spills off the page looks unprofessional. Page setup tames it.

---

## Sub-Lesson 01d: Adjust Row Height & Column Width (1.3)

**WHAT:** Resize rows and columns so data fits.

**WHERE:** `Home` tab → `Cells` group → **Format**

- **Format** → **Row Height** / **Column Width** (type exact number)
- **Format** → **AutoFit Row Height** / **AutoFit Column Width**
- Or **double-click** the border between column letters to autofit.

**What to notice:** `#####` in a cell means the column is too narrow for a number.

---

## Sub-Lesson 01d: Customize Headers & Footers (1.3)

**WHAT:** Add repeating text at the top/bottom of every printed page.

**WHERE:** `Insert` tab → `Text` group → **Header & Footer**
(This switches you into **Page Layout** view.)

**Steps:**
1. `Insert` → **Header & Footer**.
2. Click the header/footer box, type text.
3. Use the **Header & Footer** tab buttons: **Page Number**, **Sheet Name**, **Current Date**, **File Name**.

**WHY:** Page numbers and sheet names help readers of a printout.

---

## Sub-Lesson 01d: Header/Footer Field Codes

When you insert fields, Excel shows codes like these:

| Field        | Code    |
|--------------|---------|
| Page number  | `&[Page]` |
| Sheet name   | `&[Tab]`  |
| Date         | `&[Date]` |
| File name    | `&[File]` |

**What to notice:** These update automatically. `&[Tab]` always shows the current sheet's name — even if you rename the sheet.

---

## Sub-Lesson 01e: Manage the Quick Access Toolbar (1.4)

**WHAT:** Add your favorite buttons to the always-visible QAT.

**WHERE:** Ribbon dropdown arrow → **Customize Quick Access Toolbar**, or `File` → `Options` → **Quick Access Toolbar**

**Steps:**
1. Right-click any ribbon button → **Add to Quick Access Toolbar**.
2. Or use `File` → `Options` → **Quick Access Toolbar** to add/remove/reorder.

**WHY:** One click instead of hunting through tabs.

---

## Sub-Lesson 01e: Freeze Rows & Columns (1.4)

**WHAT:** Keep headers visible while you scroll.

**WHERE:** `View` tab → `Window` group → **Freeze Panes**

- **Freeze Top Row** — locks row 1
- **Freeze First Column** — locks column A
- **Freeze Panes** — locks everything **above and left** of the selected cell

**What to notice:** Select the cell *below and right* of what you want frozen first.

---

## Sub-Lesson 01e: Worksheet Views (1.4)

**WHAT:** Switch how the sheet is shown on screen.

**WHERE:** `View` tab → `Workbook Views` group

- **Normal** — everyday editing
- **Page Layout** — see headers/footers and page edges
- **Page Break Preview** — see and drag page breaks

**Shortcut buttons:** Same three live on the **status bar**, bottom-right.

**WHY:** Different jobs need different views.

---

## Sub-Lesson 01e: Change Window Views (1.4)

**WHAT:** Control multiple windows and split the screen.

**WHERE:** `View` tab → `Window` group

- **New Window** — open the same workbook in a second window
- **Arrange All** — tile the windows
- **Split** — split one sheet into scrollable panes
- **Hide / Unhide** — hide an entire window

**WHY:** Compare two parts of a big sheet at the same time.

---

## Sub-Lesson 01e: Display Formulas (1.4)

**WHAT:** Show the formulas instead of their results.

**WHERE:** `Formulas` tab → `Formula Auditing` group → **Show Formulas**
**Shortcut:** `Ctrl + `` ` `` (the grave/backtick key, top-left)

**What to notice:** Toggle it again to switch back to results.

**WHY:** Checking your logic is easier when you can see every formula at once.

---

## Sub-Lesson 01e: Modify Workbook Properties (1.4)

**WHAT:** Edit the workbook's hidden info — Title, Author, Tags, Comments.

**WHERE:** `File` → **Info** → right side under **Properties**

**Steps:**
1. `File` → **Info**.
2. Click a property field (e.g., **Title**, **Tags**) and type.
3. **Show All Properties** reveals more fields.

**WHY:** Properties make files searchable and identify the author.

---

## Sub-Lesson 01f: Set a Print Area (1.5)

**WHAT:** Print only the cells you choose.

**WHERE:** `Page Layout` tab → `Page Setup` group → **Print Area** → **Set Print Area**

**Steps:**
1. Select the range to print.
2. `Page Layout` → **Print Area** → **Set Print Area**.
3. To undo: **Print Area** → **Clear Print Area**.

**WHY:** You rarely want to print the whole grid — just the report.

---

## Sub-Lesson 01f: Configure Print Settings (1.5)

**WHAT:** Set copies, orientation, and scaling before printing.

**WHERE:** `File` → **Print** (`Ctrl + P`)

- **Print Active Sheets / Entire Workbook / Selection**
- **Fit Sheet on One Page** (scaling)
- **Print Titles**: `Page Layout` → **Print Titles** → **Rows to repeat at top**

**What to notice:** The right side shows a **live print preview**.

---

## Sub-Lesson 01f: Save & Export in Other Formats (1.5)

**WHAT:** Save the workbook as PDF, CSV, or an older Excel format.

**WHERE:** `File` → **Save As** (or `File` → **Export**)

| Format | When to use |
|--------|-------------|
| `.pdf` | Share a read-only, print-perfect copy |
| `.csv` | Plain data for other programs |
| `.xls` | Very old Excel versions |

**Shortcut:** `F12` opens **Save As** directly.

---

## Sub-Lesson 01f: Inspect the Workbook (1.5)

**WHAT:** Check for hidden data, accessibility problems, and old-version issues.

**WHERE:** `File` → **Info** → **Check for Issues**

- **Inspect Document** — finds hidden data, comments, personal info
- **Check Accessibility** — finds missing alt text, hard-to-read items
- **Check Compatibility** — flags features older Excel can't open

**WHY:** Clean, accessible files are professional and safer to share.

---

## Sub-Lesson 01f: Comments vs. Notes (1.5)

Excel has **two** kinds of annotations — know the difference:

| | **Comment** | **Note** |
|--|-------------|----------|
| Purpose | Threaded discussion | Sticky reminder |
| Ribbon  | `Review` → **New Comment** | `Review` → **Notes** → **New Note** |
| Reply?  | Yes (thread) | No |

**Shortcut for a comment:** `Ctrl + Shift + F2`

---

## Sub-Lesson 01f: Manage Comments & Notes (1.5)

**WHERE:** `Review` tab → `Comments` group

- **New Comment**, **Previous**, **Next**
- **Show Comments** opens the side pane
- **Delete** removes the selected comment
- Reply and **Resolve** a thread when it's handled

**Notes:** `Review` → **Notes** → New / Edit / Delete / Show All Notes.

**WHY:** Comments let a team talk *inside* the file.

---

## Sub-Lesson 01g: Protect Worksheets & Workbooks (1.5)

**WHAT:** Stop others from changing your work.

**WHERE:** `Review` tab → `Protect` group

- **Protect Sheet** — lock cells on one worksheet (optional password)
- **Protect Workbook** — lock the *structure* (no adding/deleting/renaming sheets)

**What to notice:** By default all cells are "Locked," but locking only takes effect **after** you Protect Sheet.

---

## Sub-Lesson 01g: Quick Reference — Key Shortcuts

| Task | Shortcut |
|------|----------|
| Find | `Ctrl + F` |
| Go To | `Ctrl + G` |
| Insert hyperlink | `Ctrl + K` |
| Show Formulas | `Ctrl + `` ` `` |
| New comment | `Ctrl + Shift + F2` |
| Print | `Ctrl + P` |
| Save As | `F12` |

**WHY:** Speed matters on the timed MOS exam.

---

## Sub-Lesson 01g: You Can Now...

- Import data from text files and the web
- Search, use named ranges, and manage hyperlinks
- Set page setup, sizing, and headers/footers
- Customize the QAT, freeze panes, switch views, show formulas
- Set print areas, save as PDF/CSV, inspect, comment, and protect

**Next:** the Walkthrough — you'll do every one of these hands-on.

---

## Sub-Lesson 01g: Objectives Covered

- **1.1** Import data into workbooks
- **1.2** Navigate within workbooks
- **1.3** Format worksheets and workbooks
- **1.4** Customize options and views
- **1.5** Prepare workbooks for collaboration and distribution

**You are ready for the hands-on practice.**
