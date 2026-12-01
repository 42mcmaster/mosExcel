# Excel Lesson 02: Manage Data Cells and Ranges
## Study Guide
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## How to Use This Guide

This is your skill-checklist reference for MO-210 Domain 2. Every sub-skill lists the **exact ribbon path** and the **keyboard shortcut** when one exists. Skim it before the exam; keep it open during practice. Skills are grouped by objective (2.1–2.4). Gotchas and comparison tables are at the end of each section, with **VOCABULARY** and **MOS OBJECTIVES COVERED** at the bottom.

Ribbon-path shorthand: **Tab → Group → Button**. Example: **Home → Number → Comma Style** = click the Home tab, find the Number group, click the Comma Style button.

---

## Which Sections Go With Each Lesson

Lesson 2 is taught in 2 parts. Use this table to find the sections for the part you are on.

| Lesson | Topic | Study Guide sections |
|--------|-------|----------------------|
| **2A** | Fill, Paste, and Format Cells | [Objective 2.1](#objective-21--manipulate-data-in-worksheets), [Objective 2.2](#objective-22--format-cells-and-ranges) |
| **2B** | Named Ranges and Visual Summaries | [Objective 2.3](#objective-23--define-and-reference-named-ranges), [Objective 2.4](#objective-24--summarize-data-visually) |

---

## Objective 2.1 — Manipulate Data in Worksheets

### Paste data by using special paste options

| Sub-skill | Path | Shortcut |
|---|---|---|
| Open Paste Special dialog | **Home → Clipboard → Paste ▾ → Paste Special...** | **Ctrl+Alt+V** |
| Paste **Values** only | Paste Special → **Values** | — |
| Paste **Formats** only | Paste Special → **Formats** | — |
| Paste **Formulas** only | Paste Special → **Formulas** | — |
| **Transpose** rows ↔ columns | Paste Special → check **Transpose** | — |
| Paste **Column widths** | Paste Special → **Column widths** | — |
| Quick paste icons | **Home → Clipboard → Paste ▾** (hover for preview) | — |

**Steps to paste values only:**
1. Select the source cells → **Ctrl+C**.
2. Click the destination cell.
3. **Home → Clipboard → Paste ▾ → Paste Special...** (**Ctrl+Alt+V**).
4. Click **Values** → **OK**.

**Quick-menu icon cheat sheet** (appear under **Paste ▾**):
- Clipboard **123** = Values only
- **%fx** = Values & number formatting
- Paintbrush = Formatting only
- Two curved arrows = Transpose

> **Gotcha:** Paste Special is greyed out until you actually **copy** something first (Ctrl+C, not just selecting).

### Fill cells by using Auto Fill

| Sub-skill | Path / Action | Shortcut |
|---|---|---|
| Copy a cell down | Drag the **fill handle** | **Ctrl+D** (fill down) |
| Copy a cell right | Drag the fill handle right | **Ctrl+R** (fill right) |
| Continue a series | Select 2+ cells, drag the fill handle | — |
| Choose fill behavior | Click **Auto Fill Options** button after dragging | — |
| Fill via ribbon | **Home → Editing → Fill ▾ → Series...** | — |

**The fill handle** is the small square at the bottom-right corner of a selection. Drag it to fill.

**Auto Fill Options button** choices:
- **Copy Cells** — repeat the same value
- **Fill Series** — count up (1, 2, 3…)
- **Fill Formatting Only** — copy the look, not the value
- **Fill Without Formatting** — copy the value, not the look
- **Fill Days / Weekdays / Months / Years** — for dates

> **Gotcha:** One selected cell that contains a plain number will **copy** by default. Give Excel **two** cells (e.g., 5 and 10) so it can see the *step* and count.

### Flash Fill (bonus skill — heavily tested)

| Sub-skill | Path / Action | Shortcut |
|---|---|---|
| Trigger Flash Fill | Type an example, start the next, press Enter on the preview | — |
| Force Flash Fill | **Data → Data Tools → Flash Fill** | **Ctrl+E** |

**Steps:**
1. In the new column, type the **result you want** for the first row (e.g., the first name).
2. Move to the next cell and start typing — a **gray preview** of the whole column appears.
3. Press **Enter** to accept, or press **Ctrl+E** to force it.

**Great uses:** split full names, combine columns, build emails, reformat phone numbers, extract part of a code.

### Insert and delete multiple columns or rows

| Sub-skill | Path | Shortcut |
|---|---|---|
| Insert row(s) | Right-click row header(s) → **Insert**, or **Home → Cells → Insert ▾ → Insert Sheet Rows** | **Ctrl + +** |
| Insert column(s) | Right-click column header(s) → **Insert**, or **Insert ▾ → Insert Sheet Columns** | **Ctrl + +** |
| Delete row(s) | Right-click row header → **Delete**, or **Home → Cells → Delete ▾ → Delete Sheet Rows** | **Ctrl + −** |
| Delete column(s) | Right-click column header → **Delete** | **Ctrl + −** |
| Insert **multiple** | Select that many headers first, then Insert | — |

> **Gotcha:** Rows insert **above** the selection; columns insert to the **left**. To add three rows, select three existing row headers first.

### Insert and delete cells

| Sub-skill | Path | Shortcut |
|---|---|---|
| Insert cells | **Home → Cells → Insert ▾ → Insert Cells...** | **Ctrl + +** |
| Delete cells | **Home → Cells → Delete ▾ → Delete Cells...** | **Ctrl + −** |
| Choose shift direction | In the dialog: **Shift right / down / Entire row / Entire column** | — |

> **Gotcha:** Inserting *cells* (not a whole row) shifts only the neighbors. That can knock adjacent columns out of alignment — check your layout afterward.

### Generate numeric data with RANDBETWEEN() and SEQUENCE()

| Function | What it does | Example |
|---|---|---|
| `RANDBETWEEN(bottom, top)` | Random whole number in a range; recalculates on every change | `=RANDBETWEEN(1,100)` |
| `SEQUENCE(rows)` | Spills a list of counting numbers down | `=SEQUENCE(5)` → 1,2,3,4,5 |
| `SEQUENCE(rows, cols, start, step)` | A grid of numbers | `=SEQUENCE(3,4,10,5)` |

> **Gotcha:** `RANDBETWEEN` is *volatile* — it changes every time the sheet recalculates. To freeze the values, copy the range and **Paste Special → Values** over itself.

---

## Objective 2.2 — Format Cells and Ranges

### Merge and unmerge cells

| Sub-skill | Path |
|---|---|
| Merge & Center | **Home → Alignment → Merge & Center** |
| Merge Across (each row) | **Merge & Center ▾ → Merge Across** |
| Merge without centering | **Merge & Center ▾ → Merge Cells** |
| Unmerge | **Merge & Center ▾ → Unmerge Cells** |

> **Gotcha:** When you merge, **only the top-left value is kept** — the rest is deleted. Excel warns you. Merged cells can also break sorting and copy/paste; use them mainly for titles.

### Modify cell alignment, orientation, and indentation

| Sub-skill | Path |
|---|---|
| Horizontal align | **Home → Alignment → Left / Center / Right** |
| Vertical align | **Home → Alignment → Top / Middle / Bottom** |
| Orientation (angle/rotate) | **Home → Alignment → Orientation ▾** |
| Increase / Decrease indent | **Home → Alignment → Increase Indent / Decrease Indent** |
| Precise control | **Ctrl+1 → Alignment tab** |

### Format cells by using Format Painter

| Sub-skill | Path | Note |
|---|---|---|
| Copy formatting once | **Home → Clipboard → Format Painter**, then click/drag target | Turns off after one use |
| Copy to many spots | **Double-click** Format Painter, paint repeatedly, press **Esc** | Stays on |

> **Remember:** Format Painter copies the **look only**, never the value or formula.

### Wrap text within cells

| Sub-skill | Path |
|---|---|
| Wrap text | **Home → Alignment → Wrap Text** |
| Manual line break inside a cell | **Alt+Enter** while typing |

> **Gotcha:** Wrap Text makes the **row taller** but keeps the **column width** the same. If text is cut off, the row height may be locked — double-click the row border to auto-fit.

### Apply number formats

| Format | Path | Shortcut |
|---|---|---|
| General | **Home → Number → format drop-down → General** | **Ctrl+Shift+~** |
| Currency ($) | **Home → Number → Accounting Number / $** | **Ctrl+Shift+$** |
| Percent (%) | **Home → Number → Percent Style** | **Ctrl+Shift+%** |
| Comma ( , ) | **Home → Number → Comma Style** | — |
| Date | **Home → Number → format drop-down → Short Date** | **Ctrl+Shift+#** |
| More decimals | **Home → Number → Increase Decimal** | — |
| Fewer decimals | **Home → Number → Decrease Decimal** | — |

> **Key idea:** Number formatting changes only how a value **displays**, never the stored value. `0.25` can display as `25%` but still equals `0.25` in a formula.

### Apply cell formats from the Format Cells dialog box

Open with **Ctrl+1** or the **dialog launcher** arrow at the bottom-right of the Number/Alignment/Font group.

| Tab | Controls |
|---|---|
| **Number** | Category (General, Number, Currency, Date, Custom…) |
| **Alignment** | Horizontal/vertical, wrap, orientation, indent, merge |
| **Font** | Typeface, size, color, style |
| **Border** | Line style, color, which edges |
| **Fill** | Background color, patterns |
| **Protection** | Locked / Hidden (works only with sheet protection) |

**Custom number-format codes** (Number tab → Custom):
- `0` forces a digit; `#` shows a digit only if present
- `#,##0` — thousands separator, no decimals
- `0.00%` — percent, two decimals
- `"$"#,##0.00` — currency
- `mm/dd/yyyy` — date pattern

> **Tip:** **Ctrl+1** is the single most important shortcut in this lesson.

### Apply cell styles

| Sub-skill | Path |
|---|---|
| Apply a style | **Home → Styles → Cell Styles ▾** |
| New custom style | **Cell Styles ▾ → New Cell Style...** |
| Modify a style | Right-click a style → **Modify...** |

Common styles: **Heading 1–4**, **Title**, **Total**, **Good / Bad / Neutral**, **Accent1–6**, **Currency**, **Percent**.

> **Why:** A style bundles font, fill, border, and number format under one name — change the style once and every cell using it updates.

### Clear cell formatting

| Sub-skill | Path |
|---|---|
| Clear formats only | **Home → Editing → Clear ▾ → Clear Formats** |
| Clear contents only | **Clear ▾ → Clear Contents** (same as **Delete** key) |
| Clear everything | **Clear ▾ → Clear All** |
| Clear comments / hyperlinks | **Clear ▾ → Clear Comments / Clear Hyperlinks** |

> **Gotcha:** Pressing **Delete** removes *contents* but leaves *formatting*. Use **Clear Formats** to reset the look while keeping the data.

### Format multiple worksheets by grouping

| Sub-skill | Action |
|---|---|
| Group adjacent sheets | Click first tab, **Shift+click** last tab |
| Group non-adjacent sheets | Click first tab, **Ctrl+click** others |
| Confirm grouping | **[Group]** shows in the title bar |
| Ungroup | Right-click a tab → **Ungroup Sheets**, or click a non-grouped tab |

> **Gotcha:** While sheets are grouped, **everything you type or format lands on all of them**. Always **Ungroup** the moment you finish, or you'll wreck other sheets by accident.

---

## Objective 2.3 — Define and Reference Named Ranges

### Define a named range

| Method | Steps |
|---|---|
| Name Box (fastest) | Select range → click **Name Box** (left of formula bar) → type name → **Enter** |
| Define Name dialog | **Formulas → Defined Names → Define Name** → type name, confirm range → **OK** |
| Create from Selection | Select data with labels → **Formulas → Defined Names → Create from Selection** |

**Naming rules:**
- No spaces (use `Underscore_Names` or `CamelCase`)
- Can't start with a number
- Can't look like a cell reference (`A1`, `Q3`)
- Not case-sensitive; must be unique in its scope

### Reference a named range

| Sub-skill | Action |
|---|---|
| Use in a formula | Type the name: `=SUM(SalesTotals)` |
| Insert from list | **Formulas → Defined Names → Use in Formula ▾** |
| Jump to a range | Open the **Name Box** drop-down and pick the name |
| Manage all names | **Formulas → Defined Names → Name Manager** (**Ctrl+F3**) |
| Paste a list of names | **Use in Formula ▾ → Paste Names → Paste List** |

> **Why names beat cell addresses:** `=Price*Quantity` is readable, and named ranges are **absolute by default**, so they don't break when you insert or move rows.

---

## Objective 2.4 — Summarize Data Visually

### Insert Sparklines

| Type | Path | Best for |
|---|---|---|
| Line | **Insert → Sparklines → Line** | Trends over time |
| Column | **Insert → Sparklines → Column** | Comparing values |
| Win/Loss | **Insert → Sparklines → Win/Loss** | Positive vs. negative |

**Steps:**
1. Click the cell that will hold the sparkline.
2. **Insert → Sparklines →** pick a type.
3. Set **Data Range** (the row of numbers) and **Location Range** (the cell) → **OK**.
4. Use the **Sparkline** tab to add **High Point**, **Low Point**, **Markers**, and color.

> **Gotcha:** A sparkline lives *inside* one cell — it isn't a chart object you can drag. To remove it: **Sparkline tab → Clear ▾**.

### Apply built-in conditional formatting

All under **Home → Styles → Conditional Formatting ▾**:

| Style | Submenu | What it shows |
|---|---|---|
| Highlight Cells Rules | Greater Than, Less Than, Between, Equal To, Text That Contains, A Date Occurring, Duplicate Values | Colors cells that meet a condition |
| Top/Bottom Rules | Top 10 Items, Top 10%, Bottom 10, Above/Below Average | Ranks within the range |
| **Data Bars** | Gradient / Solid fill | In-cell bar; longer = bigger |
| **Color Scales** | 2-color or 3-color | Heat map (e.g., red→yellow→green) |
| **Icon Sets** | Arrows, traffic lights, ratings, flags | Splits data into tiers |
| New Rule | **New Rule...** | Build a custom formula-based rule |

**Steps (any built-in rule):**
1. Select the range.
2. **Home → Styles → Conditional Formatting ▾**.
3. Choose the category and option.
4. Set values/colors if prompted → **OK**.

> **Key idea:** Conditional formatting is **live** — change a number and the colors update automatically.

### Remove and manage conditional formatting

| Sub-skill | Path |
|---|---|
| Manage / edit rules | **Conditional Formatting ▾ → Manage Rules...** |
| See all rules on the sheet | Manage Rules → **Show formatting rules for: This Worksheet** |
| Clear from selection | **Conditional Formatting ▾ → Clear Rules → Clear Rules from Selected Cells** |
| Clear from whole sheet | **Clear Rules → Clear Rules from Entire Sheet** |

> **Gotcha:** Rules run **top to bottom** in Manage Rules. If two rules fight, the higher one may win or you can check **Stop If True**. When formatting looks wrong, open **Manage Rules** first.

---

## Big Gotchas Table (read before the exam)

| Situation | The trap | The fix |
|---|---|---|
| Flash Fill vs. Auto Fill | They look similar | **Flash Fill** = pattern from an *example* (split/combine text, **Ctrl+E**). **Auto Fill** = copy or continue a *series* (fill handle). |
| Paste Special greyed out | Nothing copied | Press **Ctrl+C** first, then Paste Special. |
| Merge deleted my data | Merge keeps only top-left value | Put data in the top-left cell, or use **Center Across Selection** (Ctrl+1 → Alignment) instead. |
| Number won't format | It's stored as text | Look for a green triangle / left-aligned number; convert to number first. |
| Delete didn't remove color | Delete clears contents only | Use **Clear → Clear Formats** or **Clear All**. |
| Named range rejected | Bad name | No spaces, don't start with a number, can't equal a cell address. |
| Conditional format looks wrong | Overlapping rules | **Manage Rules**, reorder, or use **Stop If True**. |
| Edited every sheet by mistake | Sheets still grouped | **Ungroup Sheets** when finished. |
| RANDBETWEEN keeps changing | It's volatile | Copy → **Paste Special → Values** to freeze. |

---

## VOCABULARY

- **Auto Fill** — dragging the fill handle to copy a value or continue a series.
- **Cell Style** — a named bundle of formatting (font, fill, border, number format) applied in one click.
- **Clear Formats** — removes formatting but keeps the cell's contents.
- **Color Scale** — conditional formatting that shades cells like a heat map.
- **Conditional Formatting** — formatting that applies automatically when a cell meets a condition.
- **Custom Number Format** — a user-defined display pattern built with codes like `#,##0`.
- **Data Bar** — an in-cell bar whose length reflects the value.
- **Fill Handle** — the small square at the bottom-right of a selection used for Auto Fill.
- **Flash Fill** — Excel filling a column by recognizing a pattern from your example (Ctrl+E).
- **Format Cells Dialog** — the six-tab formatting control panel opened with Ctrl+1.
- **Format Painter** — a tool that copies formatting (the look) from one cell to others.
- **Grouping Worksheets** — selecting multiple sheet tabs to edit them at once.
- **Icon Set** — conditional formatting that adds symbols (arrows, lights) by tier.
- **Merge & Center** — combining cells into one and centering the content.
- **Name Box** — the box left of the formula bar showing the active cell or a named range.
- **Named Range** — a friendly name assigned to a cell or range (e.g., `TaxRate`).
- **Name Manager** — the dialog (Ctrl+F3) for creating, editing, and deleting names.
- **Number Format** — how a value is displayed (currency, percent, date) without changing it.
- **Paste Special** — pasting only selected aspects (values, formats, transpose) of copied data.
- **RANDBETWEEN()** — a function returning a random whole number in a range.
- **SEQUENCE()** — a function that spills a list/grid of counting numbers.
- **Sparkline** — a tiny chart inside a single cell showing a trend.
- **Transpose** — flipping copied rows into columns (or columns into rows).
- **Volatile Function** — a function that recalculates on every change (e.g., RANDBETWEEN).
- **Wrap Text** — stacking long text onto multiple lines inside one cell.

---

## MOS OBJECTIVES COVERED

**Domain 2 — Manage Data Cells and Ranges**

- **2.1 Manipulate data in worksheets** — paste with special paste options; fill with Auto Fill (and Flash Fill); insert and delete multiple columns or rows; insert and delete cells; generate numeric data with RANDBETWEEN() and SEQUENCE().
- **2.2 Format cells and ranges** — merge and unmerge; modify alignment, orientation, indentation; Format Painter; wrap text; apply number formats; apply formats from the Format Cells dialog; apply cell styles; clear formatting; format multiple worksheets by grouping.
- **2.3 Define and reference named ranges** — define a named range; reference a named range in formulas and navigation.
- **2.4 Summarize data visually** — insert Sparklines; apply built-in conditional formatting (highlight rules, data bars, color scales, icon sets); remove conditional formatting.
