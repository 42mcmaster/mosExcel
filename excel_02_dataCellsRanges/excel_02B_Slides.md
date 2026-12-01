---
marp: true
theme: default
paginate: true
size: 16:9
header: 'Excel MO-210 — Lesson 2B: Named Ranges and Visual Summaries'
footer: 'MOS Excel (MO-210) — Medina County Career Center'
---

# Excel Lesson 2B: Named Ranges and Visual Summaries
## Slide Deck
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## Lesson 2B: What This Lesson Covers

Objectives:
- **2.3 Define and reference named ranges**
- **2.4 Summarize data visually**

After the slides: **Walkthrough 2B**, then **Task 2B**.

---

## Lesson 2B: Define and Reference Named Ranges

Objective 2.3 — give a cell range a friendly name.

- Define a named range
- Reference a named range in formulas
- Manage names

---

## Lesson 2B: Define a Named Range

**WHAT** — Give a range a memorable name like `TaxRate` or `SalesQ1` instead of `$B$2:$B$13`.

**WHERE** — Two ways:

1. Select the range → type the name in the **Name Box** (left of the formula bar) → **Enter**.
2. **Formulas → Defined Names → Define Name**.

**WHY** — Names are easier to read, don't break when rows move, and are absolute by default.

> Rules: no spaces, can't start with a number, can't look like a cell address (`A1`).

---

## Lesson 2B: Reference a Named Range

**WHAT** — Use the name inside formulas and navigation.

**WHERE** — Type the name in a formula: `=SUM(SalesQ1)`. Or pick it from **Formulas → Defined Names → Use in Formula ▾**.

**WHY** — `=Price*Quantity` reads like a sentence — far clearer than `=B2*C2`. Jump to a named range fast by picking it in the **Name Box** drop-down.

> Manage every name in **Formulas → Defined Names → Name Manager** (**Ctrl+F3**).

---

## Lesson 2B: Summarize Data Visually

Objective 2.4 — let the data show its shape.

- Sparklines (line, column, win/loss)
- Conditional formatting: data bars, color scales, icon sets, highlight rules
- Remove conditional formatting

---

## Lesson 2B: Sparklines

**WHAT** — A tiny chart that lives *inside a single cell*, showing a trend across a row of numbers.

**WHERE** — Select the target cell → **Insert → Sparklines → Line / Column / Win-Loss**. Pick the **Data Range** in the dialog.

**WHY** — Six months of sales in one cell next to the row — the reader sees "going up" at a glance. Use the **Sparkline** tab to add markers, high/low points, and color.

---

## Lesson 2B: Conditional Formatting — Highlight Rules

**WHAT** — Auto-color cells that meet a condition.

**WHERE** — Select the range → **Home → Styles → Conditional Formatting ▾ → Highlight Cells Rules** (or **Top/Bottom Rules**).

**WHY** — "Greater Than 90 → green," "Bottom 10% → red." The formatting updates automatically when the numbers change. Perfect for spotting outliers fast.

---

## Lesson 2B: Data Bars, Color Scales, Icon Sets

**WHAT** — Built-in visual styles that turn a range into a mini-dashboard.

**WHERE** — **Home → Styles → Conditional Formatting ▾**:

- **Data Bars** — an in-cell bar, longer = bigger
- **Color Scales** — a heat map (e.g., red → yellow → green)
- **Icon Sets** — arrows, traffic lights, ratings

**WHY** — Compare a whole column instantly without building a chart.

---

## Lesson 2B: Managing & Removing Conditional Formatting

**WHAT** — Edit the rules or take them off.

**WHERE** — **Home → Styles → Conditional Formatting ▾**:

- **Manage Rules...** — edit, reorder, or delete rules; set which range they apply to
- **Clear Rules → Clear Rules from Selected Cells** or **from Entire Sheet**

**WHY** — Rules stack and run top-to-bottom. When formatting looks wrong, open **Manage Rules** to see exactly what's applied.

---

## Quick Reference — Shortcuts to Memorize

| Shortcut | Does |
|---|---|
| **Ctrl+C / Ctrl+V** | Copy / Paste |
| **Ctrl+Alt+V** | Paste Special dialog |
| **Ctrl+E** | Flash Fill |
| **Ctrl + + / Ctrl + −** | Insert / Delete |
| **Ctrl+1** | Format Cells dialog |
| **Ctrl+Shift+$ / % / #** | Currency / Percent / Date |
| **Ctrl+F3** | Name Manager |

---

## Lesson 2B: You Can Now...

- Define a named range and use it in a formula
- Add sparklines
- Apply data bars, color scales, icon sets, and highlight rules
- Manage and remove conditional formatting

**Next:** Walkthrough 2B — you'll do each of these hands-on in Excel.
