# Excel Lesson 05: Manage Charts
## Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

You're going to build charts from scratch in real Excel, then modify and format them like a pro. We'll type a small dataset, make a **clustered column chart**, add every chart element the MOS exam cares about, apply a style, switch rows/columns, move a chart to its own sheet, and add alt text.

Follow every step in order. When you see **`YOUR ANSWER:`**, stop and type what the app actually shows you — that's how you prove you did it.

Open **Excel** and create a **Blank workbook** before you start.

---

## Part 1 — Type the practice data

We need real numbers before we can chart them.

1. In cell **A1**, type `Month` and press **Tab**.
2. In **B1**, type `Store A` → **Tab**. In **C1**, type `Store B` → **Enter**.
3. Fill in the rest so your sheet looks exactly like this:

| | A | B | C |
|---|---|---|---|
| **1** | Month | Store A | Store B |
| **2** | Jan | 4200 | 3100 |
| **3** | Feb | 5100 | 3600 |
| **4** | Mar | 6300 | 4800 |
| **5** | Apr | 5900 | 5200 |
| **6** | May | 7400 | 6100 |
| **7** | Jun | 8800 | 7500 |

4. Save now: **Ctrl + S** → name it `charts_practice`.

**What to notice:** Row 1 and column A are **headers** (text). Excel will use them for the legend and the axis labels automatically — as long as you select them in the next step.

**`YOUR ANSWER:`** What value is in cell **C7**? __________

---

## Part 2 — Create a clustered column chart (5.1)

Column charts compare values across categories — perfect for comparing two stores month by month.

1. Select the range **A1:C7** (click A1, drag to C7).
2. Go to the **Insert** tab.
3. In the **Charts** group, click **Insert Column or Bar Chart** (the little column icon).
4. Under **2-D Column**, click the **first** option: **Clustered Column**.

A chart appears floating on your sheet.

**What to notice:** Look at the ribbon — two new tabs appeared: **Chart Design** and **Format**. They only show when a chart is selected. Click a blank cell and watch them vanish; click the chart and they return.

**What to notice:** Each month has **two bars** side by side (Store A and Store B). The legend at the bottom tells you which color is which.

**`YOUR ANSWER:`** How many bars appear above the "Mar" label? __________

---

## Part 3 — Add a chart title and axis titles (5.2)

Right now the title probably says "Chart Title" — placeholder text. Let's fix it.

1. Click the chart once to select it.
2. Click the **+ (Chart Elements)** button at the chart's top-right corner.
3. Make sure **Chart Title** is checked.
4. Click directly on the title text, delete it, and type: `First-Half Sales by Store`.

Now the axis titles:

5. With the chart selected, go to **Chart Design** tab → **Add Chart Element**.
6. Choose **Axis Titles → Primary Horizontal**. Click the new box and type `Month`.
7. **Add Chart Element → Axis Titles → Primary Vertical**. Click the new box and type `Sales ($)`.

**What to notice:** The vertical axis title reads sideways — that's normal and correct.

**`YOUR ANSWER:`** What exact text did you type as the chart title? __________

---

## Part 4 — Add data labels and adjust the legend (5.2)

1. Select the chart → **Chart Design → Add Chart Element → Data Labels → Outside End**.

Numbers now sit on top of each bar.

2. Move the legend: **Add Chart Element → Legend → Right**.

**What to notice:** With two series, the legend is essential — it's the only way to tell Store A from Store B. If you had only one series, you'd delete the legend to reduce clutter.

**`YOUR ANSWER:`** What number appears as the label on Store B's **Jun** bar? __________

---

## Part 5 — Switch Row/Column (5.2)

Right now the bottom axis groups bars by **month**. Watch what happens when we flip it.

1. Select the chart → **Chart Design** tab.
2. Click **Switch Row/Column**.

**What to notice:** Now the bottom axis shows **Store A** and **Store B**, and each store has six bars (one per month). Same data — completely different comparison. The reader now compares the two stores' whole half-year at a glance.

3. Click **Switch Row/Column** again to flip it back to grouping by month (we'll keep month-based for the rest).

**`YOUR ANSWER:`** After the first switch, what two labels appeared on the horizontal axis? __________

---

## Part 6 — Apply a layout and a style (5.3)

1. Select the chart → **Chart Design → Quick Layout**. Hover a few to preview, then pick **Layout 3** (or any that keeps the title and legend).
2. Now open the **Chart Styles** gallery on the **Chart Design** tab. Click the **▼ More** arrow to see all of them. Click any style you like the look of.
3. Try **Chart Design → Change Colors** and pick a different palette.

**What to notice:** Quick Layout changes **which elements** show and where. Chart Styles change the **look** (colors, background, effects). They're two different controls — don't mix them up on the exam.

**`YOUR ANSWER:`** Which Chart Style number did you apply (hover to see "Style N")? __________

---

## Part 7 — Add a data series the chart didn't start with (5.2)

Your manager just handed you Store C's numbers. Let's add them without rebuilding.

1. In **D1** type `Store C`. Then D2:D7 type: `2800`, `3300`, `4100`, `4700`, `5500`, `6900`.
2. Click the chart → **Chart Design → Select Data**.
3. Under **Legend Entries (Series)**, click **Add**.
4. Click in the **Series name** box, then click cell **D1**.
5. Click in the **Series values** box, clear it, then select **D2:D7**.
6. Click **OK**, then **OK** again.

**What to notice:** A third bar now appears in every month's group, and the legend gained "Store C." You added data to a finished chart — a huge time-saver.

**`YOUR ANSWER:`** How many bars now appear in the "May" group? __________

---

## Part 8 — Add alt text for accessibility (5.3)

Screen-reader users can't see the chart, so we describe it in words.

1. Select the chart.
2. Go to the **Format** tab → click **Alt Text**.
   *(Or right-click the chart → **View Alt Text**.)*
3. In the pane on the right, type:
   `Clustered column chart showing monthly sales for Stores A, B, and C, all rising from January through June.`
4. Close the pane.

**What to notice:** Do **not** check "Mark as decorative" — that would hide your data chart from screen readers. Alt text should describe the **meaning**, not just say "chart."

**`YOUR ANSWER:`** Paste the alt text you wrote: __________

---

## Part 9 — Move the chart to its own chart sheet (5.1)

1. Select the chart → **Chart Design → Move Chart**.
2. In the dialog, choose **New sheet**.
3. In the box, name it `Sales Chart`.
4. Click **OK**.

**What to notice:** The chart jumped to a brand-new full-screen tab named **Sales Chart** — no cells around it. Your data still lives on the original sheet. A chart sheet is ideal for printing and presenting.

**`YOUR ANSWER:`** What is the name on the new chart-sheet tab? __________

---

## Part 10 — Bonus: build a line chart for a trend

Column charts compare; **line charts show a trend over time**. Let's prove it.

1. Go back to your data sheet (**Sheet1**).
2. Select **A1:B7** (Month and Store A only).
3. **Insert → Insert Line or Area Chart → Line** (first 2-D Line option).
4. Add a title: click the title, type `Store A Sales Trend`.

**What to notice:** The rising line makes the upward trend obvious at a glance — that's what lines do best. The same data as a column chart is fine too, but the *slope* of a line reads "growth" instantly.

5. **Ctrl + S** to save everything.

**`YOUR ANSWER:`** In one sentence, why is a line chart better than a pie chart for showing sales across six months? __________

---

## Completion Checklist

- [ ] Typed the practice data (A1:C7) and saved the workbook
- [ ] Created a clustered column chart from A1:C7
- [ ] Added and edited the chart title to real words
- [ ] Added horizontal and vertical axis titles
- [ ] Added data labels (Outside End)
- [ ] Positioned the legend on the right
- [ ] Used Switch Row/Column and observed the change
- [ ] Applied a Quick Layout and a Chart Style
- [ ] Added Store C as a new data series via Select Data
- [ ] Added meaningful alt text (not "decorative")
- [ ] Moved the chart to a new chart sheet named "Sales Chart"
- [ ] Built a bonus line chart of Store A's trend
- [ ] Saved the finished workbook
