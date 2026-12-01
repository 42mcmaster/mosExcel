---
marp: true
theme: default
paginate: true
size: 16:9
header: 'MOS Excel (MO-210) — Manage Charts'
footer: 'Medina County Career Center'
---

# Excel Lesson 05: Manage Charts
## Slides
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

# Excel Lesson 05: Manage Charts

### MO-210 Domain 5 — Create, Modify, and Format Charts

By the end of this lesson you will be able to:

- **Create** charts from data and build chart sheets (5.1)
- **Modify** charts: data series, switch rows/columns, chart elements (5.2)
- **Format** charts: layouts, styles, and alt text for accessibility (5.3)

A chart turns a wall of numbers into a picture your brain reads in one second. That is a real job skill — let's build it.

---

## Sub-Lesson 05a: Why Charts, and Choosing the Right One

# A chart is an argument

Numbers in cells make people squint. A good chart makes the point **before** they read a single label.

Your first decision is never "which colors?" It is **"what am I trying to show?"** The answer picks the chart type for you.

Get this right and everything else is easy.

---

## Sub-Lesson 05a: Why Charts, and Choosing the Right One

# The chart-type selection guide

| I want to show... | Use this chart | Why |
|---|---|---|
| Compare values across categories | **Column** or **Bar** | Bars are easy to compare side by side |
| A trend over time | **Line** | The line's slope shows rising/falling |
| Parts of one whole (100%) | **Pie** | Slices show share of a single total |
| Relationship between two numbers | **Scatter (XY)** | Dots reveal correlation |

**Rule of thumb:** time on the bottom → Line. Categories to rank → Column/Bar. One total split up → Pie.

---

## Sub-Lesson 05a: Why Charts, and Choosing the Right One

# When NOT to use a pie

**WHAT:** Pie charts only work for parts of ONE whole that add to 100%.

**WHY it goes wrong:**
- More than ~5 slices = unreadable
- Slices that don't sum to a total = meaningless
- Comparing two years? A pie can't do it — use a **clustered column** instead.

If you catch yourself making two pies to compare them, stop and use columns.

---

## Sub-Lesson 05b: Creating Charts

# Create a chart from data (5.1)

**WHAT:** Turn a selected range into a chart.

**WHERE (ribbon):**
1. Select your data **including the row/column headers**
2. **Insert** tab → **Charts** group
3. Click a chart type (e.g., **Insert Column or Bar Chart**) → pick a subtype

**WHY select headers?** Excel uses them for the legend and axis labels automatically. Skip them and you get "Series1."

---

## Sub-Lesson 05b: Creating Charts

# The fast way: Recommended Charts

**WHAT:** Let Excel suggest chart types that fit your data.

**WHERE (ribbon):**
- Select data → **Insert** tab → **Recommended Charts**
- Preview each option in the dialog → **OK**

**WHY:** Great when you're unsure. Excel reads your data shape and offers sensible starting points. You can still change the type later.

---

## Sub-Lesson 05b: Creating Charts

# The Chart Design & Format tabs appear

**WHAT:** When a chart is selected, two contextual tabs appear on the ribbon.

**WHERE:** Click the chart once → look at the ribbon:
- **Chart Design** tab — type, layouts, styles, data, move chart
- **Format** tab — shape/text styling, size, alt text

**WHY:** These tabs are hidden until a chart is selected. Click **off** the chart and they disappear. Almost everything in this lesson lives on **Chart Design**.

---

## Sub-Lesson 05b: Creating Charts

# The three chart buttons (floating tools)

**WHAT:** Select a chart and three buttons appear at its top-right corner.

**WHERE:** Click the chart → look right of it:
- **+ (Chart Elements)** — add/remove titles, legend, labels
- **🖌 (Chart Styles)** — quick styles and colors
- **▼ (Chart Filters)** — show/hide series or categories

**WHY:** Fastest way to toggle elements without hunting the ribbon.

---

## Sub-Lesson 05b: Creating Charts

# Create a chart sheet (5.1)

**WHAT:** Move a chart onto its own full-screen tab (no cells around it).

**WHERE (ribbon):**
- Select the chart → **Chart Design** tab → **Move Chart**
- Choose **New sheet** → type a name → **OK**

**Shortcut:** Select data and press **F11** to instantly create a chart on its own chart sheet.

**WHY:** A chart sheet is clean for printing and presenting — nothing but the chart.

---

## Sub-Lesson 05c: Modifying Chart Data

# Add a data series (5.2)

**WHAT:** Add another column of data to an existing chart.

**WHERE (ribbon):**
- Select chart → **Chart Design** → **Select Data**
- Under **Legend Entries (Series)** → **Add**
- Set **Series name** and **Series values** → **OK**

**WHY:** Your data grew (a new quarter, a new product). Rebuilding wastes time — just add the series.

---

## Sub-Lesson 05c: Modifying Chart Data

# The drag shortcut for adding data

**WHAT:** Extend a chart by dragging its source range.

**WHERE:** Click the chart once. Colored outlines appear around the source cells on the sheet. **Drag the corner handle** to include new rows/columns.

**WHY:** Fast and visual when the new data sits right next to the old data. For data elsewhere, use **Select Data** instead.

---

## Sub-Lesson 05c: Modifying Chart Data

# Switch Row/Column (5.2)

**WHAT:** Flip which data is the "category" (axis) and which is the "series" (legend).

**WHERE (ribbon):**
- Select chart → **Chart Design** → **Switch Row/Column**

**WHY:** Same data, different story. Grouped by month vs. grouped by product changes what the reader compares. If your legend and axis look swapped, this one button fixes it.

---

## Sub-Lesson 05c: Modifying Chart Data

# Change the chart type after the fact (5.2)

**WHAT:** Convert an existing chart to a different type.

**WHERE (ribbon):**
- Select chart → **Chart Design** → **Change Chart Type**
- Pick a new type in the dialog → **OK**

**WHY:** You built a column chart but realize it's really a trend over time — switch it to a line without starting over.

---

## Sub-Lesson 05d: Chart Elements

# Chart elements: the parts of a chart

**WHAT:** The labeled pieces that make a chart readable.

| Element | What it does |
|---|---|
| **Chart Title** | Names the whole chart |
| **Axis Titles** | Label the horizontal/vertical axes |
| **Legend** | Says which color = which series |
| **Data Labels** | Show the exact number on each point/bar |
| **Gridlines** | Faint lines to help read values |

**WHY:** A chart with no title or labels makes the reader guess. Guessing = wrong decisions.

---

## Sub-Lesson 05d: Chart Elements

# Add a chart title (5.2)

**WHAT:** Give the chart a clear, specific name.

**WHERE — two ways:**
- **+** button → check **Chart Title**, OR
- **Chart Design** → **Add Chart Element** → **Chart Title** → **Above Chart**

Then click the title box and type real words.

**WHY:** "Chart Title" placeholder text on a printed report looks unfinished. Name what the chart actually shows.

---

## Sub-Lesson 05d: Chart Elements

# Add axis titles (5.2)

**WHAT:** Label what each axis measures.

**WHERE (ribbon):**
- **Chart Design** → **Add Chart Element** → **Axis Titles**
- Choose **Primary Horizontal** and/or **Primary Vertical**
- Click each new box and type (e.g., "Month," "Sales ($)")

**WHY:** "$" and "units" and "months" are not obvious from numbers alone. Axis titles remove the guesswork.

---

## Sub-Lesson 05d: Chart Elements

# Add and move the legend (5.2)

**WHAT:** The key that maps colors to series.

**WHERE (ribbon):**
- **Chart Design** → **Add Chart Element** → **Legend**
- Pick a position: **Right, Top, Bottom, Left**

**WHY:** With one series, you can delete the legend — it's clutter. With two or more, keep it so readers know which bar is which.

---

## Sub-Lesson 05d: Chart Elements

# Add data labels (5.2)

**WHAT:** Print the exact value on each bar, slice, or point.

**WHERE (ribbon):**
- **Chart Design** → **Add Chart Element** → **Data Labels**
- Choose a position (**Outside End**, **Center**, etc.)

**WHY:** Great when exact numbers matter more than the visual trend. Use on pies (show the value or %) and small column charts. Don't overload a busy line chart.

---

## Sub-Lesson 05d: Chart Elements

# Format a specific element (double-click)

**WHAT:** Open a detailed format pane for any single piece.

**WHERE:** **Double-click** any element (a bar, an axis, the title). The **Format** pane opens on the right with fill, color, number format, and options for just that piece.

**WHY:** This is how you set a pie's data labels to **percentage**, recolor one series, or change axis number format. Precision lives in the Format pane.

---

## Sub-Lesson 05e: Formatting Charts

# Apply a Quick Layout (5.3)

**WHAT:** A one-click bundle of elements arranged for you.

**WHERE (ribbon):**
- Select chart → **Chart Design** → **Quick Layout**
- Hover to preview → click a layout

**WHY:** Instantly adds a sensible mix of title, legend, and labels. A fast starting point you can then tweak.

---

## Sub-Lesson 05e: Formatting Charts

# Apply a Chart Style (5.3)

**WHAT:** A preset look — colors, background, effects.

**WHERE (ribbon):**
- Select chart → **Chart Design** → **Chart Styles** gallery (click the ▼ for more)
- Or use the **🖌 (Chart Styles)** button beside the chart

**WHY:** Makes charts look polished and consistent in seconds. Under the **🖌** button, the **Color** tab swaps the whole palette.

---

## Sub-Lesson 05e: Formatting Charts

# Change colors

**WHAT:** Swap the color scheme of the whole chart.

**WHERE (ribbon):**
- **Chart Design** → **Change Colors**
- Pick a colorful or monochrome palette

**WHY:** Match your school/report colors, or use monochrome for print. For one series, a single-color palette often reads cleaner than a rainbow.

---

## Sub-Lesson 05f: Accessibility

# Add alt text to a chart (5.3)

**WHAT:** A short written description a screen reader speaks aloud.

**WHERE (ribbon):**
- Select chart → **Format** tab → **Alt Text**
  *(or right-click the chart → **View Alt Text**)*
- Type 1–2 sentences describing what the chart shows

**WHY:** People who can't see the chart still get the message. Alt text is required for accessible documents — and it's tested on the MOS exam.

---

## Sub-Lesson 05f: Accessibility

# Writing GOOD alt text

**WHAT:** Describe the **meaning**, not just "a chart."

- ❌ "Chart" / "Image of a graph"
- ✅ "Column chart showing monthly sales rising from $4,000 in January to $9,500 in June."

**WHY:** The point of the chart should survive even if no one sees it. Include the trend or the key comparison, not just the chart type.

**Note:** Don't check "Mark as decorative" for a data chart — that hides it from screen readers.

---

## Sub-Lesson 05f: Accessibility

# Move, resize, and delete charts

**WHAT:** Reposition or remove an embedded chart.

**WHERE:**
- **Move:** drag from the chart's blank border area
- **Resize:** drag a corner handle (corners keep proportions)
- **Delete:** click the chart's border (not inside) → press **Delete**
- **To a chart sheet:** **Chart Design** → **Move Chart** → **New sheet**

**WHY:** Charts should sit near the data or on their own clean sheet — never covering the numbers.

---

# Lesson recap

You can now:

- ✅ Pick the **right chart type** for the story (5.1)
- ✅ **Create** charts and **chart sheets** (5.1)
- ✅ **Add series**, **switch row/column**, add **titles, legends, axis titles, data labels** (5.2)
- ✅ Apply **layouts** and **styles**, change colors (5.3)
- ✅ Add **alt text** for accessibility (5.3)

Next: the Walkthrough — build one live in Excel.
