---
marp: true
theme: default
paginate: true
size: 16:9
header: 'Excel MO-210 — Lesson 2A: Fill, Paste, and Format Cells'
footer: 'MOS Excel (MO-210) — Medina County Career Center'
---

# Excel Lesson 2A: Fill, Paste, and Format Cells
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 2A: What This Lesson Covers

Objectives:
- **2.1 Manipulate data in worksheets**
- **2.2 Format cells and ranges**

After the slides: **Walkthrough 2A**, then **Task 2A**.

---

## How to Read These Slides

For each skill you get three things:

- **WHAT** — the skill in plain English
- **WHERE** — the exact ribbon path (Tab → Group → Button)
- **WHY** — when a real person reaches for it

> When you see a ribbon path like **Home → Clipboard → Paste ▾**, that means: click the **Home** tab, find the **Clipboard** group, click the little arrow under **Paste**.

---

## Lesson 2A: Manipulate Data in Worksheets

Objective 2.1 — get data where you want it, fast.

- Paste Special
- Auto Fill
- Flash Fill (bonus skill you'll love)
- Insert / delete rows and columns
- Insert / delete cells
- Generate numbers with RANDBETWEEN() and SEQUENCE()

---

## Lesson 2A: Paste Special

**WHAT** — Paste only *part* of what you copied — just the values, just the formatting, or transpose rows into columns.

**WHERE** — Copy a cell (**Ctrl+C**), click the target, then **Home → Clipboard → Paste ▾ → Paste Special...** (or **Ctrl+Alt+V**).

**WHY** — You copied a formula but you only want the *answer* (a number), not the formula. Choose **Values**. No more `#REF!` errors when you delete the source.

> Common picks: **Values**, **Formats**, **Transpose**, **Column widths**.

---

## Lesson 2A: Paste Special — The Quick Menu

**WHAT** — After you copy, a row of paste icons appears when you click **Paste ▾**.

**WHERE** — **Home → Clipboard → Paste ▾**. Hover each icon for a live preview.

**WHY** — Faster than the dialog once you know the icons:

- **123** clipboard = **Values only**
- **%fx** = **Values & number formatting**
- Paintbrush = **Formatting only**
- Two-arrows = **Transpose** (flip rows ↔ columns)

---

## Lesson 2A: Auto Fill

**WHAT** — Drag one cell to copy it, continue a pattern, or extend a series (Mon, Tue, Wed...).

**WHERE** — Select a cell, grab the **fill handle** (the tiny square at the bottom-right corner), and **drag**. Release, then click the **Auto Fill Options** button that appears.

**WHY** — Type **January** once, drag down, and Excel fills **February, March, April...** automatically. Type **1** then **2**, select both, drag — Excel counts **3, 4, 5**.

---

## Lesson 2A: Auto Fill Options Button

**WHAT** — A small button that pops up *after* you fill, letting you change what happened.

**WHERE** — The **Auto Fill Options** tag at the bottom-right of the filled range.

**WHY** — Choices include:

- **Copy Cells** — same value in every cell
- **Fill Series** — count up (1, 2, 3...)
- **Fill Formatting Only** / **Fill Without Formatting**
- **Fill Days / Weekdays / Months / Years** for dates

> Same drag, different result — the button decides.

---

## Lesson 2A: Flash Fill

**WHAT** — Excel watches an *example* you type and instantly fills the rest by pattern.

**WHERE** — Type the result you want in the first cell. Start typing the second — a gray preview appears — press **Enter**. Or force it: **Data → Data Tools → Flash Fill** (**Ctrl+E**).

**WHY** — Split **"Ryan McMaster"** into first and last name, or mash **first + last** into an email. No formulas needed.

> **Flash Fill = pattern recognition. Auto Fill = copy/continue a series.** Know the difference — the exam tests it.

---

## Lesson 2A: Insert & Delete Rows / Columns

**WHAT** — Add or remove whole rows or columns.

**WHERE** — Right-click a **row number** or **column letter** → **Insert** or **Delete**. Or **Home → Cells → Insert ▾ / Delete ▾**.

**WHY** — Rows insert *above* the selection; columns insert to the *left*. Select 3 row headers first to insert 3 rows at once.

> Shortcut: **Ctrl + +** to insert, **Ctrl + −** to delete (with a full row/column selected).

---

## Lesson 2A: Insert & Delete Cells

**WHAT** — Insert or delete a *block* of cells and choose which way the neighbors shift.

**WHERE** — Select the cells → **Home → Cells → Insert ▾ → Insert Cells...** (or right-click → **Insert...**).

**WHY** — A dialog asks: **Shift cells right**, **Shift cells down**, **Entire row**, or **Entire column**. This is different from inserting a whole row — you're only nudging a few cells.

> Careful: shifting cells can knock other data out of alignment. Check your columns after.

---

## Lesson 2A: RANDBETWEEN() and SEQUENCE()

**WHAT** — Two functions that *generate* numeric data for you.

**WHERE** — Type them into a cell like any formula.

**WHY**
- `=RANDBETWEEN(1,100)` → a random whole number from 1 to 100 (recalculates on every change — great for practice data)
- `=SEQUENCE(5)` → spills the numbers **1, 2, 3, 4, 5** down a column
- `=SEQUENCE(3,4,10,5)` → a 3×4 grid starting at 10, stepping by 5

---

## Lesson 2A: Format Cells and Ranges

Objective 2.2 — make data readable and professional.

- Merge & Center (and unmerge)
- Alignment, orientation, indentation
- Wrap text
- Number formats
- Format Cells dialog
- Cell styles
- Format Painter
- Clear formatting
- Group worksheets

---

## Lesson 2A: Merge & Center

**WHAT** — Combine several cells into one and center the text — perfect for a title over a table.

**WHERE** — Select the cells → **Home → Alignment → Merge & Center ▾**.

**WHY** — The drop-down gives you:

- **Merge & Center** — one big centered cell
- **Merge Across** — merge each row separately
- **Merge Cells** — merge without centering
- **Unmerge Cells** — split it back apart

> Only the top-left value survives a merge — Excel warns you first.

---

## Lesson 2A: Alignment, Orientation & Indentation

**WHAT** — Control *where* text sits inside a cell and which way it points.

**WHERE** — **Home → Alignment** group:

- Top / Middle / Bottom + Left / Center / Right buttons
- **Orientation ▾** (the a-with-arrow icon) — angle or rotate text
- **Increase / Decrease Indent** buttons

**WHY** — Rotate column headers to save width; indent sub-items under a category to show hierarchy.

---

## Lesson 2A: Wrap Text

**WHAT** — Let long text stack onto multiple lines *inside* one cell instead of spilling over.

**WHERE** — Select the cell → **Home → Alignment → Wrap Text**.

**WHY** — A long product description stays inside its column. The row gets taller automatically; the column width stays put.

> Wrap Text vs. Merge: **Wrap** keeps one cell but many lines. **Merge** combines many cells into one.

---

## Lesson 2A: Number Formats

**WHAT** — Change how numbers *display* — currency, percent, date, comma — without changing the value.

**WHERE** — **Home → Number** group. Use the format drop-down, or the **$**, **%**, **,** buttons, plus **Increase/Decrease Decimal**.

**WHY** — `0.25` shown as **25%**, `1500` shown as **$1,500.00**. The stored value never changes — only the look.

> Shortcuts: **Ctrl+Shift+$** currency, **Ctrl+Shift+%** percent, **Ctrl+Shift+#** date.

---

## Lesson 2A: The Format Cells Dialog

**WHAT** — The one-stop control panel for every cell format.

**WHERE** — **Ctrl+1** (number one), or click the **dialog launcher** (tiny arrow) at the bottom-right of the **Number**, **Alignment**, or **Font** group.

**WHY** — Six tabs: **Number, Alignment, Font, Border, Fill, Protection**. Build a *custom* number format, add borders, set a fill color — all in one place.

> **Ctrl+1** is the single most useful shortcut in Excel. Memorize it.

---

## Lesson 2A: Custom Number Formats

**WHAT** — Design your own display pattern in the Format Cells dialog.

**WHERE** — **Ctrl+1 → Number tab → Custom**.

**WHY** — Codes control the look:

- `#,##0` — thousands separator, no decimals
- `0.00%` — percent with two decimals
- `"$"#,##0.00` — dollar sign glued to the number
- `mm/dd/yyyy` — a date pattern

> `0` forces a digit; `#` shows a digit only if it exists.

---

## Lesson 2A: Cell Styles

**WHAT** — One-click named looks — headings, totals, good/bad/neutral, accents.

**WHERE** — **Home → Styles → Cell Styles ▾**.

**WHY** — Click **Heading 1** for a title, **Total** for a sum row, **Good** (green) / **Bad** (red) for status. Consistent, fast, and easy to restyle everything at once.

> Styles bundle font, fill, border, and number format under one name.

---

## Lesson 2A: Format Painter

**WHAT** — Copy formatting from one cell and "paint" it onto others.

**WHERE** — Click a formatted cell → **Home → Clipboard → Format Painter** → drag across the target cells.

**WHY** — Match a look instantly. **Double-click** the Format Painter to keep it on for many separate spots; press **Esc** when done.

> It copies the *look*, never the *value*.

---

## Lesson 2A: Clear Formatting

**WHAT** — Strip formatting off cells while keeping the data — or clear the data too.

**WHERE** — **Home → Editing → Clear ▾**:

- **Clear Formats** — remove looks, keep values
- **Clear Contents** — remove values, keep looks (same as **Delete** key)
- **Clear All** — wipe both
- **Clear Comments**, **Clear Hyperlinks**

**WHY** — A cell picked up formatting you don't want. Clear Formats resets it to plain without losing your number.

---

## Lesson 2A: Group Worksheets

**WHAT** — Edit and format several sheets at the same time.

**WHERE** — Click the first sheet tab, **Ctrl+click** (or **Shift+click**) more tabs. **[Group]** appears in the title bar.

**WHY** — Type a heading or apply a format once and it lands on every grouped sheet. **Right-click a tab → Ungroup Sheets** when you're done — otherwise you'll edit them all by accident.

---

## Lesson 2A: You Can Now...

- Use Paste Special, Auto Fill, and Flash Fill
- Insert and delete rows, columns, and cells
- Merge, align, wrap, and format numbers
- Use cell styles, Format Painter, and Clear Formats

**Next:** Walkthrough 2A — you'll do each of these hands-on in Excel.
