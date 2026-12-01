# Excel Lesson 1A: Import Data and Navigate
## Guided Walkthrough
**MOS: Microsoft Excel (MO-210) — Medina County Career Center**

---

## What We're Doing

This walkthrough covers the first part of Domain 1: importing data (1.1) and moving around a workbook (1.2). Follow each step in the real Excel app. Read the **What to notice** notes — that is what the exam tests. Fill in every **YOUR ANSWER** as you go.

Open Excel and create a **Blank workbook** before you begin.

When you finish, do **Task 1A**.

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

## Part 8 — Save Your Walkthrough File

1. Press **Ctrl + S**.
2. Save it to your student folder as `LastName_Walkthrough_01.xlsx`. You will use this same file in Lesson 1B and 1C.

**YOUR ANSWER:** What did you name the file? _______________________

---

## Completion Checklist

- [ ] Created `class_grades.csv` with sample data
- [ ] Imported the CSV using Data → From Text/CSV
- [ ] Renamed and colored a sheet tab and added a `Summary` sheet
- [ ] Navigated with the Name Box and Ctrl + G
- [ ] Created the `GradeList` named range
- [ ] Used Ctrl + F to find `Web Design`
- [ ] Inserted then removed a hyperlink
- [ ] Saved `LastName_Walkthrough_01.xlsx`
