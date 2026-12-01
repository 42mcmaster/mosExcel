---
marp: true
theme: default
class: invert
paginate: true
---

# Excel Lesson 1A: Import Data and Navigate
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 1A: What This Lesson Covers

This lesson is part of **Domain 1** of the MO-210 Excel certification.

Objectives:
- **1.1 Import data into workbooks**
- **1.2 Navigate within workbooks**

After the slides: **Walkthrough 1A**, then **Task 1A**.

---

## Lesson 1A: The Excel Screen (Your Map)

Before we click anything, know the parts:

- **Ribbon** — the tabs at the top (File, Home, Insert, Data, etc.)
- **Name Box** — left of the formula bar; shows/goes to cell addresses
- **Formula Bar** — shows what's really in the selected cell
- **Sheet tabs** — bottom-left; each tab is a worksheet
- **Status bar** — bottom; view buttons and quick stats

**WHY:** The exam tells you *where* by ribbon path. Learn the map first.

---

## Lesson 1A: Import Data from Text Files (1.1)

**WHAT:** Pull data from a `.txt` or `.csv` file into a worksheet.

**WHERE:** `Data` tab → `Get & Transform Data` group → **From Text/CSV**

**Steps:**
1. Click the cell where import should start.
2. `Data` → **From Text/CSV** → pick the file.
3. Preview window opens — check the **Delimiter** (Comma, Tab).
4. Click **Load** (or **Transform Data** to clean first).

**WHY:** Real data lives in exports from other programs. Importing beats retyping.

---

## Lesson 1A: Delimiters — What They Mean

A **delimiter** is the character that separates columns in a text file.

| File type | Usual delimiter |
|-----------|-----------------|
| `.csv`    | Comma           |
| `.txt`    | Tab or comma    |

**What to notice:** In the import preview, if columns look mashed together, the delimiter is wrong. Change it in the **Delimiter** dropdown until the columns split correctly.

**WHY:** Wrong delimiter = data in the wrong columns.

---

## Lesson 1A: Import Data from Online Sources (1.1)

**WHAT:** Pull a table from a web page into Excel.

**WHERE:** `Data` tab → `Get & Transform Data` group → **From Web**

**Steps:**
1. `Data` → **From Web**.
2. Paste the page's URL → **OK**.
3. In the **Navigator**, check the table you want.
4. Click **Load**.

**WHY:** Live data (schedules, stats) can refresh instead of being retyped.

---

## Lesson 1A: Search for Data (1.2)

**WHAT:** Find a value or text anywhere in the workbook.

**WHERE:** `Home` tab → `Editing` group → **Find & Select** → **Find**
**Shortcut:** `Ctrl + F`

**Steps:**
1. `Ctrl + F` → type what you're looking for.
2. Click **Options** to set **Within: Workbook** and **Match case** if needed.
3. **Find Next** or **Find All**.

**WHY:** Big workbooks are too large to scroll. Search jumps straight there.

---

## Lesson 1A: Navigate to Named Cells & Ranges (1.2)

**WHAT:** Jump to a cell, range, or named area instantly.

**WHERE:** The **Name Box** (left of the formula bar) or `Ctrl + G` (Go To)

**Steps:**
1. Click in the **Name Box**, type a cell like `M50`, press **Enter**.
2. Or click the Name Box dropdown and pick a **named range**.
3. `Ctrl + G` → **Go To** lists named ranges too.

**WHY:** Named ranges (like `SalesData`) are faster and clearer than remembering `B4:F20`.

---

## Lesson 1A: Insert a Hyperlink (1.2)

**WHAT:** Turn a cell into a clickable link.

**WHERE:** `Insert` tab → `Links` group → **Link**
**Shortcut:** `Ctrl + K`

**Link can point to:**
- A web page (Existing File or Web Page)
- **Place in This Document** (another sheet/cell)
- An email address

**What to notice:** The **Text to display** box controls what the cell shows.

---

## Lesson 1A: Remove a Hyperlink (1.2)

**WHAT:** Delete a link but keep the text.

**WHERE:** Right-click the cell → **Remove Hyperlink**

**Steps:**
1. Right-click the linked cell.
2. Choose **Remove Hyperlink**.
3. The text stays; the link is gone.

**WHY:** Sometimes you want the words without the clickable link (e.g., printing).

---

## Lesson 1A: Key Shortcuts

| Task | Shortcut |
|------|----------|
| Find | `Ctrl + F` |
| Go To | `Ctrl + G` |
| Insert hyperlink | `Ctrl + K` |

---

## Lesson 1A: You Can Now...

- Import data from a text/CSV file and from the web
- Search a workbook with Find
- Jump to cells and named ranges with the Name Box and Go To
- Insert and remove hyperlinks

**Next:** Walkthrough 1A — you'll do each of these hands-on in Excel.
