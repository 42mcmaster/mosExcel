# Excel Lesson 05: Manage Charts
## Study Guide
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## How to Use This Guide

This is your quick-reference sheet. Every skill below shows the **exact click path** in Microsoft 365 Excel. Keep it open while you practice. If you can do every checkbox without looking, you're ready for the graded tasks and the MOS exam.

Remember the golden rule: **a chart is selected → two contextual tabs appear (Chart Design, Format).** If you can't find a chart command, you probably clicked off the chart. Click it once to bring the tabs back.

---

## Which Sections Go With Each Lesson

Lesson 5 is taught in 2 parts. Use this table to find the sections for the part you are on.

| Lesson | Topic | Study Guide sections |
|--------|-------|----------------------|
| **5A** | Create a Column Chart | [5.1](#51--create-charts), [Add chart elements](#add-chart-elements--the-master-path), [Chart Title](#chart-title), [Axis Titles](#axis-titles), [Legend](#legend), [Data Labels](#data-labels), [5.3](#53--format-charts) |
| **5B** | Change Chart Data and Build a Line Chart | [Add a data series (Select Data method)](#add-a-data-series-select-data-method), [Add a data series (drag method)](#add-a-data-series-drag-method), [Switch Row/Column](#switch-rowcolumn), [Change chart type after creating](#change-chart-type-after-creating), [Change Colors](#change-colors) |

---

## 5.1 — Create Charts

### Create a chart from a range
- [ ] Select the data range **including headers** (e.g., A1:C7)
- [ ] **Insert** tab → **Charts** group
- [ ] Click a chart-type button (Column/Bar, Line, Pie, etc.)
- [ ] Pick a subtype from the drop-down

> **Why headers matter:** Excel reads row 1 and column A as labels for the legend and axis. No headers = "Series1," "Series2."

### Use Recommended Charts
- [ ] Select data → **Insert** → **Recommended Charts**
- [ ] Preview options in the dialog → **OK**

> Best when you're unsure which type fits. You can change the type later.

### Create a chart sheet (chart on its own tab)
- [ ] **Method A (fast):** Select data → press **F11**
- [ ] **Method B:** Select an existing chart → **Chart Design** → **Move Chart** → **New sheet** → name it → **OK**

> A chart sheet fills the whole tab — no cells. Ideal for printing and presenting.

### Change chart type after creating
- [ ] Select chart → **Chart Design** → **Change Chart Type**
- [ ] Pick a new type → **OK**

---

## 5.2 — Modify Charts

### Add a data series (Select Data method)
- [ ] Select chart → **Chart Design** → **Select Data**
- [ ] Under **Legend Entries (Series)** → **Add**
- [ ] Set **Series name** (click the header cell)
- [ ] Set **Series values** (select the value cells) → **OK** → **OK**

### Add a data series (drag method)
- [ ] Click the chart once → colored outlines appear on the source cells
- [ ] Drag the corner handle to include the new adjacent column/row

> Drag only works when new data is right next to the old data. Otherwise use **Select Data**.

### Remove or hide a series
- [ ] **Chart Design → Select Data** → click the series → **Remove**, **OR**
- [ ] Use the **▼ Chart Filters** button beside the chart → uncheck the series → **Apply**

### Switch Row/Column
- [ ] Select chart → **Chart Design** → **Switch Row/Column**

> Flips which data is the category (axis) and which is the series (legend). Same numbers, different comparison.

### Edit a series (name or values)
- [ ] **Chart Design → Select Data** → select the series → **Edit** → change name/values → **OK**

### Add chart elements — the master path
- [ ] **Method A:** Select chart → **+ (Chart Elements)** button → check the element
- [ ] **Method B:** **Chart Design → Add Chart Element →** choose the element

### Chart Title
- [ ] Add Chart Element → **Chart Title** → **Above Chart**
- [ ] Click the box, delete placeholder, type real words

### Axis Titles
- [ ] Add Chart Element → **Axis Titles** → **Primary Horizontal** and/or **Primary Vertical**
- [ ] Click each box and type the label (e.g., "Month," "Sales ($)")

### Legend
- [ ] Add Chart Element → **Legend** → pick **Right / Top / Bottom / Left**
- [ ] To remove: uncheck **Legend** on the **+** menu

> Keep the legend when you have 2+ series. Delete it for a single-series chart.

### Data Labels
- [ ] Add Chart Element → **Data Labels** → pick a position (**Outside End**, **Center**, etc.)
- [ ] For a pie: double-click labels → Format pane → check **Percentage**

### Gridlines & Axes
- [ ] Add Chart Element → **Gridlines** → toggle Major/Minor
- [ ] Add Chart Element → **Axes** → toggle Primary Horizontal/Vertical

### Format one specific element
- [ ] **Double-click** the element (bar, axis, title) → the **Format** pane opens on the right
- [ ] Change fill, color, number format, position — for that piece only

---

## 5.3 — Format Charts

### Apply a Quick Layout
- [ ] Select chart → **Chart Design → Quick Layout**
- [ ] Hover to preview → click a layout

> Layouts change **which elements** appear and where.

### Apply a Chart Style
- [ ] Select chart → **Chart Design → Chart Styles** gallery (click **▼ More** for all)
- [ ] Or use the **🖌 (Chart Styles)** button beside the chart → **Style** tab

> Styles change the **look** (colors, background, effects), not the layout.

### Change Colors
- [ ] **Chart Design → Change Colors** → pick a palette
- [ ] Or **🖌** button → **Color** tab

### Add alternative text (accessibility)
- [ ] Select chart → **Format** tab → **Alt Text**
- [ ] Or right-click the chart → **View Alt Text**
- [ ] Type 1–2 sentences describing the chart's **meaning**
- [ ] Do **NOT** check "Mark as decorative" for a data chart

### Move / resize / delete a chart
- [ ] **Move:** drag from the chart's blank border area
- [ ] **Resize:** drag a **corner** handle (keeps proportions)
- [ ] **Delete:** click the chart border → press **Delete**

### Resize a chart to an exact size
- [ ] Select chart → **Format** tab → **Size** group
- [ ] Type a value in **Height** and/or **Width**

---

## Keyboard Shortcuts You Should Know

| Shortcut | What it does |
|---|---|
| **F11** | Create a chart on its own **chart sheet** from selected data |
| **Alt + F1** | Create an **embedded** chart on the current sheet |
| **Ctrl + 1** | Open the **Format** pane for the selected chart element |
| **Delete** | Remove the selected chart or element |
| **Ctrl + Z** | Undo the last chart change |
| **Arrow keys** | Move between chart elements when a chart is selected |

> **Exam tip:** F11 and Alt+F1 are the two "instant chart" shortcuts and they land in different places. Know which is which.

---

## The Two Menus That Get Confused

Students mix these up constantly. Memorize the difference:

| Control | Location | What it changes |
|---|---|---|
| **Quick Layout** | Chart Design → Quick Layout | **Which** elements appear and **where** (title, legend, labels) |
| **Chart Styles** | Chart Design → Chart Styles gallery | The **look** — colors, background, effects |
| **Add Chart Element** | Chart Design → Add Chart Element | Adds/removes **one** element at a time |
| **Change Colors** | Chart Design → Change Colors | Only the **color palette** |
| **Change Chart Type** | Chart Design → Change Chart Type | Converts to a different **kind** of chart |

---

## Chart-Type Selection Table

| Goal | Chart Type | Ribbon Button (Insert → Charts) | Notes |
|---|---|---|---|
| Compare categories | **Clustered Column** | Insert Column or Bar Chart | Vertical bars; most common |
| Compare with long labels | **Bar** | Insert Column or Bar Chart | Horizontal bars fit long text |
| Trend over time | **Line** | Insert Line or Area Chart | Slope shows rise/fall |
| Parts of one whole (100%) | **Pie** | Insert Pie or Doughnut Chart | ≤5 slices; one total only |
| Running total / volume | **Area** | Insert Line or Area Chart | Filled line |
| Relationship of 2 numbers | **Scatter (XY)** | Insert Scatter (X, Y) Chart | Dots; correlation |
| Stacked parts across categories | **Stacked Column** | Insert Column or Bar Chart | Segments add to each bar |

**Decision shortcut:** Time on the bottom → **Line**. Rank/compare categories → **Column/Bar**. One total split into pieces → **Pie**.

---

## Chart Elements Reference

| Element | Purpose | Where to add |
|---|---|---|
| **Chart Title** | Names the whole chart | + button or Add Chart Element |
| **Axis Titles** | Label what each axis measures | Add Chart Element → Axis Titles |
| **Legend** | Maps colors to series | Add Chart Element → Legend |
| **Data Labels** | Show exact values on marks | Add Chart Element → Data Labels |
| **Data Table** | Grid of values below the chart | Add Chart Element → Data Table |
| **Gridlines** | Faint lines to read values | Add Chart Element → Gridlines |
| **Trendline** | Best-fit line showing direction | Add Chart Element → Trendline |
| **Error Bars** | Show variability/margin | Add Chart Element → Error Bars |

---

## Alt Text: Good vs. Bad Examples

Screen readers speak your alt text aloud. Describe the **meaning**, not the picture.

| ❌ Weak alt text | ✅ Strong alt text |
|---|---|
| "Chart" | "Column chart of monthly sales rising from $4,000 in January to $9,500 in June." |
| "Image of a graph" | "Line chart comparing website and app visits, both climbing steadily over six weeks." |
| "Sales data" | "Pie chart showing Store A holds 55% of total sales, Store B 30%, Store C 15%." |

**Checklist for writing alt text:**
- [ ] Name the chart type (column, line, pie)
- [ ] State what it compares or the trend it shows
- [ ] Include the key number(s) if they carry the point
- [ ] Keep it to one or two sentences
- [ ] Do **NOT** check "Mark as decorative"

---

## Step-by-Step: The Whole Chart Workflow

A repeatable order you can follow every time:

1. **Type clean data** — headers in row 1 and column A, no blank rows.
2. **Select the range** including headers.
3. **Insert** → choose the chart type that fits your story.
4. **Title it** with real words (not "Chart Title").
5. **Add axis titles** so the axes are labeled.
6. **Decide on legend** — keep for 2+ series, remove for one.
7. **Add data labels** if exact numbers matter.
8. **Apply a Quick Layout** (optional starting point).
9. **Apply a Chart Style / Change Colors** for polish.
10. **Add alt text** describing the meaning.
11. **Move to a chart sheet** if it's for printing/presenting.
12. **Save** (Ctrl + S).

---

## Gotchas (read before the exam)

- **Switch Row/Column** does NOT change your data — only how the chart groups it. If your legend and axis look "backwards," this is the fix.
- **Move Chart** (to a New sheet) creates a *chart sheet*. Moving a chart *object* between worksheets is choosing **Object in** instead of **New sheet** in the same dialog.
- **F11** instantly makes a chart sheet; **Alt+F1** makes an embedded chart on the current sheet. Know both.
- **Alt text**: describe the meaning ("Column chart of sales rising Jan–Jun"), never just "chart." Never mark a data chart as **decorative**.
- **Quick Layout ≠ Chart Style.** Layout = which elements/where. Style = colors/look. The exam tests both separately.
- **Select headers** when creating a chart, or your legend/labels will be generic.
- **Data Labels on a pie**: to show percent, double-click the labels → Format pane → check **Percentage**.
- **Contextual tabs vanish** when the chart isn't selected. Click the chart once to bring back **Chart Design** and **Format**.
- **To delete a chart**, click its **border** (not inside), then Delete. Clicking inside selects an element instead.

---

## VOCABULARY

- **Chart** — a visual (bars, lines, slices) that represents worksheet data.
- **Chart sheet** — a separate tab that contains only a chart, no cells.
- **Embedded chart** — a chart object that floats on top of a worksheet's cells.
- **Data series** — one set of related values (e.g., "Store A"); usually one color.
- **Category** — the grouping along the horizontal axis (e.g., months).
- **Legend** — the key that shows which color represents which series.
- **Axis** — the horizontal (category) or vertical (value) reference line.
- **Axis title** — text label describing what an axis measures.
- **Data label** — the exact value printed on a bar, slice, or point.
- **Gridlines** — faint background lines that help read values.
- **Chart element** — any labeled part (title, legend, axis, labels, gridlines).
- **Quick Layout** — a preset arrangement of chart elements.
- **Chart Style** — a preset visual look (colors, effects, background).
- **Switch Row/Column** — flips which data is category vs. series.
- **Clustered column** — bars grouped side by side per category.
- **Alt text** — a written description of a chart read aloud by screen readers.
- **Contextual tab** — a ribbon tab (Chart Design/Format) that appears only when a chart is selected.
- **Recommended Charts** — Excel's suggested chart types for your data.

---

## MOS OBJECTIVES COVERED

- **5.1 Create charts** — create charts from data; create chart sheets (Move Chart → New sheet, F11).
- **5.2 Modify charts** — add data series (Select Data / drag); switch between rows and columns; add and modify chart elements (titles, axis titles, legends, data labels).
- **5.3 Format charts** — apply chart layouts (Quick Layout); apply chart styles (Chart Styles / Change Colors); add alternative text to charts for accessibility.
