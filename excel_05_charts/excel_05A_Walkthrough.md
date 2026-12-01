# Excel Lesson 5A: Create a Column Chart
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers creating a chart (5.1), adding chart elements (5.2), and formatting and describing a chart (5.3). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

Open **Excel** and create a **Blank workbook** before you start.

When you finish, do **Task 5A**.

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

## Part 5 — Apply a layout and a style (5.3)

1. Select the chart → **Chart Design → Quick Layout**. Hover a few to preview, then pick **Layout 3** (or any that keeps the title and legend).
2. Now open the **Chart Styles** gallery on the **Chart Design** tab. Click the **▼ More** arrow to see all of them. Click any style you like the look of.
3. Try **Chart Design → Change Colors** and pick a different palette.

**What to notice:** Quick Layout changes **which elements** show and where. Chart Styles change the **look** (colors, background, effects). They're two different controls — don't mix them up on the exam.

**`YOUR ANSWER:`** Which Chart Style number did you apply (hover to see "Style N")? __________

---

## Part 6 — Add alt text for accessibility (5.3)

Screen-reader users can't see the chart, so we describe it in words.

1. Select the chart.
2. Go to the **Format** tab → click **Alt Text**.
   *(Or right-click the chart → **View Alt Text**.)*
3. In the pane on the right, type:
   `Clustered column chart showing monthly sales for Store A and Store B, both rising from January through June.`
4. Close the pane.

**What to notice:** Do **not** check "Mark as decorative" — that would hide your data chart from screen readers. Alt text should describe the **meaning**, not just say "chart."

**`YOUR ANSWER:`** Paste the alt text you wrote: __________

---

## Part 7 — Move the chart to its own chart sheet (5.1)

1. Select the chart → **Chart Design → Move Chart**.
2. In the dialog, choose **New sheet**.
3. In the box, name it `Sales Chart`.
4. Click **OK**.

**What to notice:** The chart jumped to a brand-new full-screen tab named **Sales Chart** — no cells around it. Your data still lives on the original sheet. A chart sheet is ideal for printing and presenting.

**`YOUR ANSWER:`** What is the name on the new chart-sheet tab? __________

---

## Part 8 — Save Your Walkthrough File

1. Press **Ctrl + S**. Make sure the file is named `charts_practice.xlsx`. You will use this same file in the next lesson.

---

## Completion Checklist

- [ ] Typed the practice data (A1:C7) and saved the workbook
- [ ] Created a clustered column chart from A1:C7
- [ ] Added and edited the chart title to real words
- [ ] Added horizontal and vertical axis titles
- [ ] Added data labels (Outside End)
- [ ] Positioned the legend on the right
- [ ] Applied a Quick Layout and a Chart Style
- [ ] Added meaningful alt text (not "decorative")
- [ ] Moved the chart to a new chart sheet named "Sales Chart"
- [ ] Saved `charts_practice.xlsx`
