# Excel Lesson 01: Manage Worksheets and Workbooks
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

You're going to build one workbook from scratch and practice **every Domain 1 skill** on it: importing data, navigating, formatting, customizing views, and preparing the file to share. Follow each step in the real Excel app. Don't skip the **What to notice** callouts — that's what the exam tests. Fill in every **YOUR ANSWER** as you go so you have proof you did it.

Open Excel and create a **Blank workbook** before you begin.

---

## Part 1 — Set Up Your Data File

Before you can import a text file, you need one. We'll make a tiny CSV by hand.

1. Open **Notepad** (Windows) — Start menu, type `Notepad`, Enter.
2. Type these five lines exactly:
   ```
   Student,Course,Grade
   Ava,Web Design,92
   Liam,Databases,85
   Noah,Web Design,78
   Mia,Databases,95
   ```
3. Click **File → Save As**. Name it `class_grades.csv`. Change **Save as type** to **All Files**. Save it to your Desktop.

**What to notice:** The commas are the **delimiters** — they tell Excel where each column ends.

**YOUR ANSWER:** Where did you save the file? _______________________

---

## Part 2 — Import Data from a Text File (1.1)

1. Back in Excel, click cell **A1**.
2. Go to the **Data** tab → **Get & Transform Data** group → **From Text/CSV**.
3. Find and select `class_grades.csv` → **Import**.
4. A preview window opens. Check that **Delimiter** shows **Comma** and the columns split into Student / Course / Grade.
5. Click **Load**.

**What to notice:** Excel loads it as a **Table** on a new sheet, and a **Queries & Connections** pane may appear on the right.

**YOUR ANSWER:** How many rows of student data imported (not counting the header)? ______

---

## Part 3 — Rename and Organize Sheets

1. **Double-click** the new sheet tab at the bottom. Type `Grades` and press **Enter**.
2. Right-click the tab → **Tab Color** → pick any color.
3. Right-click the tab → **Insert** → **Worksheet** to add a second sheet. Rename it `Summary`.

**What to notice:** The active sheet tab is bold/underlined. Colors help you find sheets fast.

**YOUR ANSWER:** What two sheet names do you now have? _______________ and _______________

---

## Part 4 — Navigate with the Name Box and Go To (1.2)

1. Click in the **Name Box** (left of the formula bar). Type `A1` and press **Enter** — you jump to A1.
2. Type `C5` in the Name Box, Enter. You land on Mia's grade area.
3. Press **Ctrl + G** (Go To). Type `A1` → **OK**.

**What to notice:** The Name Box always shows the address of the selected cell.

**YOUR ANSWER:** What value is in cell **C2**? ______

---

## Part 5 — Create and Use a Named Range (1.2)

1. Select the grade numbers (the cells under **Grade**).
2. Click in the **Name Box**, type `GradeList`, press **Enter**.
3. Now click the **Name Box dropdown arrow** and choose **GradeList** — Excel selects the range instantly.

**What to notice:** A named range is a nickname for a group of cells. It's easier to remember than `C2:C5`.

**YOUR ANSWER:** How many cells does `GradeList` include? ______

---

## Part 6 — Search for Data (1.2)

1. Press **Ctrl + F** to open **Find**.
2. Type `Web Design` → click **Find All**.
3. Note how many matches appear at the bottom of the dialog.
4. Close the dialog.

**What to notice:** **Find All** lists every match with its cell address — click one to jump there.

**YOUR ANSWER:** How many cells contain `Web Design`? ______

---

## Part 7 — Insert and Remove a Hyperlink (1.2)

1. Click cell **A8** on the Grades sheet.
2. Press **Ctrl + K** (or **Insert** tab → **Link**).
3. In **Text to display**, type `MCCC Website`. In **Address**, type `https://www.mcjvs.edu`.
4. Click **OK**. The cell is now a clickable link.
5. Now **right-click** that cell → **Remove Hyperlink**.

**What to notice:** After removing, the words stay but the blue underline and link are gone.

**YOUR ANSWER:** After Remove Hyperlink, does the text `MCCC Website` still show? (yes/no) ______

---

## Part 8 — Adjust Row Height and Column Width (1.3)

1. Select columns **A through C** (click A, drag to C).
2. **Home** tab → **Cells** group → **Format** → **Column Width** → type `18` → **OK**.
3. Now **Format** → **AutoFit Column Width** to shrink them back to fit.
4. Click any row number, then **Format** → **Row Height** → type `22` → **OK**.

**What to notice:** If a number cell shows `#####`, the column is too narrow — widen it.

**YOUR ANSWER:** What column width did you set in step 2? ______

---

## Part 9 — Modify Page Setup (1.3)

1. Go to the **Page Layout** tab.
2. **Orientation** → **Landscape**.
3. **Margins** → **Narrow**.
4. In the **Scale to Fit** group, set **Width** to **1 page**.

**What to notice:** **Scale to Fit → Width: 1 page** squeezes all columns onto one page wide.

**YOUR ANSWER:** What orientation did you choose? ______

---

## Part 10 — Customize a Header and Footer (1.3)

1. **Insert** tab → **Text** group → **Header & Footer**. Excel switches to **Page Layout** view.
2. Click the **center header** box and type `Class Grades Report`.
3. Click into the **footer**. On the **Header & Footer** tab, click **Sheet Name** (left), then **Page Number** (center).
4. Click any normal cell to leave the header/footer.

**What to notice:** The footer shows codes like `&[Tab]` and `&[Page]` that update automatically.

**YOUR ANSWER:** What text did you type in the center header? _______________________

---

## Part 11 — Freeze the Header Row (1.4)

1. Return to the **View** tab.
2. Click cell **A2** (the row *below* your headers).
3. **Window** group → **Freeze Panes** → **Freeze Top Row**.
4. Scroll down — the header row stays put.

**What to notice:** A thin line appears under row 1 showing it's frozen. Use **Unfreeze Panes** to release.

**YOUR ANSWER:** After freezing, does row 1 stay visible when you scroll? (yes/no) ______

---

## Part 12 — Switch Views and Split the Window (1.4)

1. **View** tab → **Workbook Views** → click **Page Break Preview**. See the blue page boundaries.
2. Click **Normal** to go back.
3. **View** → **Window** → **Split**. The sheet splits into panes. Click **Split** again to remove it.

**What to notice:** The same view buttons live on the **status bar**, bottom-right corner.

**YOUR ANSWER:** In Page Break Preview, what color are the page break lines? ______

---

## Part 13 — Display Formulas (1.4)

1. On the **Summary** sheet, click **A1** and type `=2+2`, press Enter. It shows `4`.
2. Press **Ctrl + `** (the backtick key, top-left under Esc). Now it shows `=2+2`.
3. Press **Ctrl + `** again to switch back to `4`.

**What to notice:** Show Formulas is a toggle — same shortcut turns it on and off. It's also on the **Formulas** tab → **Show Formulas**.

**YOUR ANSWER:** When formulas are displayed, what does cell A1 show? ______

---

## Part 14 — Customize the Quick Access Toolbar (1.4)

1. On the **Home** tab, right-click the **Format Painter** button.
2. Choose **Add to Quick Access Toolbar**.
3. Look at the top-left QAT — the button is now there.
4. To remove it: right-click the QAT button → **Remove from Quick Access Toolbar**.

**What to notice:** If the QAT is hidden, click the ribbon's down-arrow → **Show Quick Access Toolbar**.

**YOUR ANSWER:** What button did you add to the QAT? _______________________

---

## Part 15 — Modify Workbook Properties (1.4)

1. Go to **File → Info**.
2. On the right under **Properties**, click **Title** and type `MCCC Grades`.
3. Click **Add a tag** and type `gradebook`.
4. Click **Show All Properties** to see the full list, then click the back arrow to return.

**What to notice:** The **Author** usually shows your account name automatically.

**YOUR ANSWER:** What Title did you enter? _______________________

---

## Part 16 — Set a Print Area (1.5)

1. Back on the **Grades** sheet, select the range with your student data (headers through the last grade).
2. **Page Layout** tab → **Page Setup** group → **Print Area** → **Set Print Area**.
3. Press **Ctrl + P** to preview — only your selected range shows.
4. Close the preview (Esc / back arrow).

**What to notice:** To reset, use **Print Area → Clear Print Area**.

**YOUR ANSWER:** Did the print preview show only your selected cells? (yes/no) ______

---

## Part 17 — Add a Comment (1.5)

1. Click cell **C3** (Liam's grade).
2. **Review** tab → **Comments** group → **New Comment**.
3. Type `Check this grade with the teacher.` and click the **Post** (arrow) button.
4. Hover the little marker to reread it.

**What to notice:** A **comment** is a thread you can reply to. A **note** (Review → Notes) is just a sticky reminder.

**YOUR ANSWER:** What text did you put in your comment? _______________________

---

## Part 18 — Inspect the Workbook (1.5)

1. **File → Info → Check for Issues → Inspect Document**.
2. If asked to save, click **Yes**. In the Inspector, leave the boxes checked → **Inspect**.
3. Read the results (it may flag your comment and document properties). Click **Close** — you do **not** have to remove anything now.

**What to notice:** The Inspector finds hidden data before you share a file. **Check Accessibility** and **Check Compatibility** are in the same menu.

**YOUR ANSWER:** Name one thing the Inspector flagged: _______________________

---

## Part 19 — Protect the Worksheet (1.5)

1. **Review** tab → **Protect** group → **Protect Sheet**.
2. Leave the password blank (so you don't lock yourself out). Click **OK**.
3. Try to type in a cell — Excel blocks you with a message.
4. **Review → Unprotect Sheet** to unlock it again.

**What to notice:** **Protect Workbook** locks the *structure* (adding/deleting sheets), which is different from protecting cells.

**YOUR ANSWER:** When protected, could you type in a cell? (yes/no) ______

---

## Part 20 — Save as PDF (1.5)

1. **File → Save As** (or **Export → Create PDF/XPS**).
2. Choose a location, set **Save as type** to **PDF**.
3. Click **Save**. The PDF opens for you to check.

**What to notice:** A PDF locks the layout — great for handing in or emailing a read-only copy.

**YOUR ANSWER:** What file type did you save the copy as? ______

---

## Completion Checklist

- [ ] Created `class_grades.csv` with sample data
- [ ] Imported the CSV using Data → From Text/CSV
- [ ] Renamed and colored a sheet tab
- [ ] Navigated with the Name Box and Ctrl + G
- [ ] Created the `GradeList` named range
- [ ] Used Ctrl + F to find `Web Design`
- [ ] Inserted then removed a hyperlink
- [ ] Adjusted row height and column width
- [ ] Set orientation, margins, and Scale to Fit
- [ ] Added a custom header and footer with Sheet Name + Page Number
- [ ] Froze the top row
- [ ] Switched views and used Split
- [ ] Toggled Show Formulas with Ctrl + `
- [ ] Added a button to the Quick Access Toolbar
- [ ] Set the workbook Title and a tag
- [ ] Set a print area
- [ ] Added a comment
- [ ] Ran the Document Inspector
- [ ] Protected and unprotected the sheet
- [ ] Saved a copy as PDF
