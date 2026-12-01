# Excel Lesson 01: Manage Worksheets and Workbooks
## Study Guide & Skill Checklist
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## How to Use This Guide

This is your **quick-reference sheet** for MO-210 Domain 1. Every skill is listed with the **exact ribbon path** and, where one exists, the **keyboard shortcut**. Skills are grouped by objective (1.1–1.5). Check off each one when you can do it without looking. Read the **Gotchas** — those are the mistakes that cost points on the exam.

Legend: **Tab → Group → Button** is the ribbon path. `Ctrl + X` is a shortcut.

---

## Which Sections Go With Each Lesson

Lesson 1 is taught in three parts. Use this table to find the sections for the part you are on.

| Lesson | Topic | Study Guide sections |
|--------|-------|----------------------|
| **1A** | Import Data and Navigate | [1.1a](#11a-import-data-from-text-files-txt--csv), [1.1b](#11b-import-data-from-online-sources), [1.2a](#12a-search-for-data-within-a-workbook), [1.2b](#12b-navigate-to-named-cells-ranges-or-elements), [1.2c](#12c-insert-and-remove-hyperlinks) |
| **1B** | Page Setup and Printing | [1.3a](#13a-modify-page-setup), [1.3b](#13b-adjust-row-height-and-column-width), [1.3c](#13c-customize-headers-and-footers), [1.5a](#15a-set-a-print-area), [1.5b](#15b-save-and-export-in-alternative-file-formats), [1.5c](#15c-configure-print-settings) |
| **1C** | Views and Sharing | [1.4a](#14a-manage-the-quick-access-toolbar-qat)–[1.4f](#14f-display-formulas), [1.5d](#15d-inspect-workbooks-and-correct-issues), [1.5e](#15e-manage-comments-and-notes), [1.5f](#15f-protect-worksheets-and-workbooks) |

---

# Objective 1.1 — Import Data into Workbooks

## 1.1a Import data from text files (.txt / .csv)

| Step | Path |
|------|------|
| Start import | **Data → Get & Transform Data → From Text/CSV** |
| Pick file | Browse to the `.txt` or `.csv` → **Import** |
| Check delimiter | In preview, set **Delimiter** (Comma / Tab / Semicolon) |
| Finish | **Load** (drops it in) or **Transform Data** (clean first) |

- [ ] I can import a CSV and confirm the columns split correctly.
- [ ] I know a **delimiter** is the character that separates columns.

**Gotcha:** If all data lands in one column, the **delimiter is wrong** — change it in the preview dropdown.

## 1.1b Import data from online sources

| Step | Path |
|------|------|
| Start | **Data → Get & Transform Data → From Web** |
| Enter URL | Paste the web address → **OK** |
| Choose table | In the **Navigator**, check the table you want |
| Finish | **Load** |

- [ ] I can pull a web table into Excel with From Web.

**Gotcha:** From Web needs a working internet connection and a page that actually contains a **table**.

---

# Objective 1.2 — Navigate Within Workbooks

## 1.2a Search for data within a workbook

| Task | Path | Shortcut |
|------|------|----------|
| Find | **Home → Editing → Find & Select → Find** | `Ctrl + F` |
| Replace | **Home → Editing → Find & Select → Replace** | `Ctrl + H` |
| Search whole workbook | Find dialog → **Options → Within: Workbook** | — |

- [ ] I can use `Ctrl + F` and **Find All** to list every match.
- [ ] I can widen a search to the whole workbook with **Options**.

**Gotcha:** By default Find searches only the **active sheet**. Set **Within: Workbook** to search all sheets.

## 1.2b Navigate to named cells, ranges, or elements

| Task | Path | Shortcut |
|------|------|----------|
| Go to a cell | Type address in the **Name Box** → Enter | — |
| Go To dialog | — | `Ctrl + G` or `F5` |
| Jump to a named range | **Name Box dropdown** → pick the name | — |
| Create a named range | Select cells → type a name in the **Name Box** → Enter | — |
| Manage names | **Formulas → Defined Names → Name Manager** | `Ctrl + F3` |

- [ ] I can jump to any cell using the Name Box.
- [ ] I can create and jump to a named range.

**Gotcha:** Named ranges **can't contain spaces** and can't look like a cell address (no `A1` as a name).

## 1.2c Insert and remove hyperlinks

| Task | Path | Shortcut |
|------|------|----------|
| Insert link | **Insert → Links → Link** | `Ctrl + K` |
| Link to a web page | Link dialog → **Existing File or Web Page** → Address | — |
| Link within workbook | Link dialog → **Place in This Document** | — |
| Edit link | Right-click cell → **Edit Hyperlink** | — |
| Remove link | Right-click cell → **Remove Hyperlink** | — |

- [ ] I can insert a hyperlink to a web page and to another sheet.
- [ ] I can remove a hyperlink while keeping the text.

**Gotcha:** **Text to display** controls what the cell shows; **Address** is where the link goes. They are not the same box.

---

# Objective 1.3 — Format Worksheets and Workbooks

## 1.3a Modify page setup

| Setting | Path |
|---------|------|
| Orientation | **Page Layout → Page Setup → Orientation** |
| Margins | **Page Layout → Page Setup → Margins** |
| Paper size | **Page Layout → Page Setup → Size** |
| Fit to pages | **Page Layout → Scale to Fit → Width / Height** |
| Full dialog | **Page Layout → Page Setup** dialog launcher (corner arrow) |

- [ ] I can switch between Portrait and Landscape.
- [ ] I can use Scale to Fit → Width: 1 page.

**Gotcha:** **Scale to Fit** and a **manual Scale %** fight each other. Set one or the other.

## 1.3b Adjust row height and column width

| Task | Path | Shortcut |
|------|------|----------|
| Exact column width | **Home → Cells → Format → Column Width** | — |
| Exact row height | **Home → Cells → Format → Row Height** | — |
| AutoFit column | **Home → Cells → Format → AutoFit Column Width** | double-click column border |
| AutoFit row | **Home → Cells → Format → AutoFit Row Height** | double-click row border |

- [ ] I can set an exact width and use AutoFit.

**Gotcha:** `#####` means the column is too narrow to show a **number** — widen it or AutoFit.

## 1.3c Customize headers and footers

| Task | Path |
|------|------|
| Open header/footer | **Insert → Text → Header & Footer** |
| Insert page number | **Header & Footer tab → Page Number** |
| Insert sheet name | **Header & Footer tab → Sheet Name** |
| Insert date/file name | **Header & Footer tab → Current Date / File Name** |
| Different first page | **Header & Footer tab → Different First Page** |

Common field codes:

| Field | Code |
|-------|------|
| Page number | `&[Page]` |
| Number of pages | `&[Pages]` |
| Sheet name | `&[Tab]` |
| Date | `&[Date]` |
| File name | `&[File]` |

- [ ] I can add a footer with sheet name and page number.

**Gotcha:** Headers/footers only appear in **Page Layout view** and on **printouts** — not in Normal view.

---

# Objective 1.4 — Customize Options and Views

## 1.4a Manage the Quick Access Toolbar (QAT)

| Task | Path |
|------|------|
| Add a button fast | Right-click any ribbon button → **Add to Quick Access Toolbar** |
| Add/remove/reorder | **File → Options → Quick Access Toolbar** |
| Show/hide the QAT | Ribbon down-arrow → **Show Quick Access Toolbar** |

- [ ] I can add and remove a QAT button two different ways.

**Gotcha:** In current Microsoft 365, the QAT may be **hidden by default** — turn it on first.

## 1.4b Display and modify worksheets in different views

| View | Path | Also on |
|------|------|---------|
| Normal | **View → Workbook Views → Normal** | status bar |
| Page Layout | **View → Workbook Views → Page Layout** | status bar |
| Page Break Preview | **View → Workbook Views → Page Break Preview** | status bar |

- [ ] I can switch among all three views.

**Gotcha:** In **Page Break Preview**, you can **drag** the blue lines to move page breaks.

## 1.4c Freeze worksheet rows and columns

| Task | Path |
|------|------|
| Freeze top row | **View → Window → Freeze Panes → Freeze Top Row** |
| Freeze first column | **View → Window → Freeze Panes → Freeze First Column** |
| Freeze at a cell | Select cell → **Freeze Panes → Freeze Panes** |
| Unfreeze | **View → Window → Freeze Panes → Unfreeze Panes** |

- [ ] I can freeze the top row and a custom pane.

**Gotcha:** **Freeze Panes** locks everything **above and to the left** of the selected cell — so click the cell *below and right* of what you want to keep.

## 1.4d Change window views

| Task | Path |
|------|------|
| New window | **View → Window → New Window** |
| Arrange all | **View → Window → Arrange All** |
| Split panes | **View → Window → Split** |
| Hide / Unhide window | **View → Window → Hide / Unhide** |
| Switch windows | **View → Window → Switch Windows** |

- [ ] I can split a sheet and open a second window of the same file.

**Gotcha:** **Split** vs. **Freeze**: Split gives scrollable panes; Freeze locks rows/columns in place.

## 1.4e Modify built-in workbook properties

| Task | Path |
|------|------|
| Edit Title/Tags/Author | **File → Info → Properties** (right side) |
| See all fields | **File → Info → Properties → Show All Properties** |
| Advanced dialog | **File → Info → Properties → Advanced Properties** |

- [ ] I can set a Title and a Tag on the workbook.

**Gotcha:** Properties are **saved inside the file** and are found by the **Document Inspector** later.

## 1.4f Display formulas

| Task | Path | Shortcut |
|------|------|----------|
| Show/hide formulas | **Formulas → Formula Auditing → Show Formulas** | `Ctrl + `` ` `` |

- [ ] I can toggle Show Formulas on and off.

**Gotcha:** It's a **toggle** — the same shortcut turns it back off. The backtick key is top-left, under **Esc**.

---

# Objective 1.5 — Prepare Workbooks for Collaboration and Distribution

## 1.5a Set a print area

| Task | Path |
|------|------|
| Set print area | Select range → **Page Layout → Page Setup → Print Area → Set Print Area** |
| Add to print area | Select more → **Print Area → Add to Print Area** |
| Clear print area | **Page Layout → Page Setup → Print Area → Clear Print Area** |

- [ ] I can set and clear a print area.

**Gotcha:** A saved print area sticks with the sheet — **Clear** it if you later want to print everything.

## 1.5b Save and export in alternative file formats

| Task | Path | Shortcut |
|------|------|----------|
| Save As | **File → Save As** | `F12` |
| Save as PDF | Save As → **Save as type: PDF** | — |
| Save as CSV | Save As → **Save as type: CSV (Comma delimited)** | — |
| Export PDF/XPS | **File → Export → Create PDF/XPS Document** | — |

- [ ] I can save a copy as PDF and as CSV.

**Gotcha:** **CSV saves only the active sheet** and drops formatting, formulas, and multiple sheets.

## 1.5c Configure print settings

| Task | Path | Shortcut |
|------|------|----------|
| Print backstage | **File → Print** | `Ctrl + P` |
| What to print | Print → **Print Active Sheets / Entire Workbook / Selection** | — |
| Fit on one page | Print → **Scaling → Fit Sheet on One Page** | — |
| Repeat header rows | **Page Layout → Print Titles → Rows to repeat at top** | — |

- [ ] I can set copies, scaling, and repeating title rows.

**Gotcha:** **Print Titles** (repeat header rows) is set on the **Page Layout** tab, not in the Print backstage.

## 1.5d Inspect workbooks and correct issues

| Tool | Path | Finds |
|------|------|-------|
| Document Inspector | **File → Info → Check for Issues → Inspect Document** | hidden data, comments, personal info |
| Accessibility Checker | **File → Info → Check for Issues → Check Accessibility** | missing alt text, low contrast |
| Compatibility Checker | **File → Info → Check for Issues → Check Compatibility** | features older Excel can't open |

Accessibility Checker also lives on **Review → Accessibility → Check Accessibility**.

- [ ] I can run all three checkers and read the results.

**Gotcha:** Once the **Document Inspector removes** something, you **can't undo** it — save a backup first.

## 1.5e Manage comments and notes

| Task | Path | Shortcut |
|------|------|----------|
| New comment | **Review → Comments → New Comment** | `Ctrl + Shift + F2` |
| Next / Previous comment | **Review → Comments → Next / Previous** | — |
| Show all comments | **Review → Comments → Show Comments** | — |
| Delete comment | **Review → Comments → Delete** | — |
| New note | **Review → Notes → New Note** | `Shift + F2` |
| Show all notes | **Review → Notes → Show All Notes** | — |

Comments vs. Notes:

| | Comment | Note |
|--|---------|------|
| Purpose | Threaded discussion | Sticky reminder |
| Can reply? | Yes | No |
| Can resolve? | Yes | No |

- [ ] I can add, reply to, resolve, and delete a comment.
- [ ] I know the difference between a comment and a note.

**Gotcha:** **Comments** are threaded conversations (reply/resolve). **Notes** are the old-style yellow sticky notes — no replies.

## 1.5f Protect worksheets and workbooks

| Task | Path |
|------|------|
| Protect one sheet | **Review → Protect → Protect Sheet** |
| Protect structure | **Review → Protect → Protect Workbook** |
| Lock/unlock cells | **Home → Cells → Format → Lock Cell** (before protecting) |
| Unprotect | **Review → Protect → Unprotect Sheet / Workbook** |

- [ ] I can protect and unprotect a sheet and the workbook structure.

**Gotcha:** Cell locking does **nothing** until you also **Protect Sheet**. All cells are "Locked" by default.

---

## VOCABULARY

| Term | Meaning |
|------|---------|
| **Workbook** | The whole Excel file (`.xlsx`); can hold many worksheets. |
| **Worksheet** | A single tabbed sheet (grid) inside a workbook. |
| **Delimiter** | The character (comma, tab) that separates columns in a text file. |
| **CSV** | Comma-Separated Values — a plain-text data file. |
| **Named range** | A nickname you give a cell or group of cells (e.g., `GradeList`). |
| **Name Box** | The box left of the formula bar; shows/goes to addresses and names. |
| **Hyperlink** | A clickable cell that jumps to a web page, file, or another cell. |
| **Page setup** | Settings that control how a sheet prints (orientation, margins, size). |
| **Scale to Fit** | Shrinks the sheet to fit a set number of pages wide/tall. |
| **Header / Footer** | Repeating text at the top/bottom of every printed page. |
| **Field code** | A placeholder like `&[Page]` that updates automatically. |
| **Quick Access Toolbar (QAT)** | A customizable strip of one-click buttons. |
| **Freeze Panes** | Locks chosen rows/columns so they stay visible while scrolling. |
| **Split** | Divides a sheet into separately scrollable panes. |
| **Show Formulas** | A view that displays formulas instead of their results. |
| **Workbook properties** | Metadata: Title, Author, Tags, Comments. |
| **Print area** | The specific range Excel will print. |
| **Print Titles** | Header rows/columns that repeat on every printed page. |
| **Document Inspector** | Tool that finds hidden data and personal info before sharing. |
| **Accessibility Checker** | Tool that finds barriers like missing alt text. |
| **Compatibility Checker** | Tool that flags features older Excel versions can't open. |
| **Comment** | A threaded note you can reply to and resolve. |
| **Note** | An old-style sticky note with no replies. |
| **Protect Sheet** | Locks cells on one worksheet from editing. |
| **Protect Workbook** | Locks the workbook's structure (adding/deleting sheets). |

---

## MOS OBJECTIVES COVERED

- **1.1 Import data into workbooks** — import from text/CSV files; import from online sources.
- **1.2 Navigate within workbooks** — search for data; navigate to named cells/ranges/elements; insert and remove hyperlinks.
- **1.3 Format worksheets and workbooks** — modify page setup; adjust row height and column width; customize headers and footers.
- **1.4 Customize options and views** — manage the Quick Access Toolbar; display and modify worksheets in different views; freeze rows and columns; change window views; modify built-in workbook properties; display formulas.
- **1.5 Prepare workbooks for collaboration and distribution** — set a print area; save and export in alternative formats; configure print settings; inspect workbooks and correct issues; manage comments and notes; protect worksheets and workbooks.
