# End-Semester Practice Questions

Practice questions in the same format as the end-semester exam. New questions will be added here regularly, so check back.

> **General rules (unless a question says otherwise)**
> * Write the HTML in `index.html`.
> * Use the class names, ids and texts **exactly** as given, including capital letters.
> * The screenshot under each question shows the **expected output**.

---

## Q1. Mid-Semester Marks Report (Table)

### Problem
Create the **mid-semester marks report** shown below as an HTML table. The heading **Marks** sits above two sub-headings, and some heading cells stretch across **two rows**, so you will need to merge cells.

### Task
1. Set the page title to **Marks Report**.
2. Build **one table** with exactly the rows and cells shown below:
   * Give the table the caption **Mid-Semester Marks**, using the element meant for table captions.
   * Put the two heading rows inside `thead`, the three student rows inside `tbody` and the last row inside `tfoot`.
   * The **first heading row** holds **Student** (spans **two rows**), **Marks** (spans **two columns**) and **Total** (spans **two rows**).
   * The **second heading row** holds **Theory** and **Practical**.
   * All heading cells must be marked up as **header cells**.
   * The student rows are:

     | Student | Theory | Practical | Total |
     |---|---|---|---|
     | Asha | 70 | 25 | 95 |
     | Ravi | 65 | 20 | 85 |
     | Neha | 72 | 18 | 90 |

   * In the footer row, **Class Average** spans the **first three columns**, followed by a cell with **90**.
   * Do not add any extra or empty cells to fill the gaps.
3. Using **CSS** (an internal style block is fine), give every cell a **1px solid black** border, **collapse** the borders into single lines, add **8px** of padding and **centre** the text. The HTML `border` attribute alone does not count.

### Expected Output
![Q1 output](screenshots/q01.png)

---

## Q2. Job Application Form (Forms & Validation)

### Problem
A company needs a simple **Job Application** page. Build it using the **most suitable HTML form controls** and **built-in HTML validation**, so that incomplete or wrong data cannot be submitted.

### Task
1. Set the page title to **Job Application**, and add a level-1 heading with the same text.
2. Add **one form** containing the fields below. Every field must have a **visible label** that is **linked** to it, using the exact label text given. Do not use placeholder text instead of a label. Put each field on its own line.

| Label | What the field should do | Required? |
|---|---|---|
| **Full Name** | a single-line text field that needs **at least 3** characters | Yes |
| **Phone Number** | a phone-number field that accepts **exactly 10 digits** (use a pattern) | Yes |
| **Years of Experience** | accepts only numbers from **0** to **40** | No |
| **Portfolio Website** | accepts only a valid **web address (URL)** | No |
| **Resume** | lets the user **upload a file**; only **.pdf** files can be chosen | Yes |
| **Cover Letter** | a **multi-line** text area showing **5 rows**, with at most **300** characters | No |

3. Group three options, **Full-time**, **Part-time** and **Internship**, with the caption **Job Type**, using the element meant for grouping related controls. The user must be able to choose **only one** of them, and choosing one is **required**.
4. Group three options, **HTML**, **CSS** and **JavaScript**, with the caption **Skills**. The user may tick **any number** of them (including none).
5. End the form with an **Apply Now** button that submits the form and a **Clear** button that resets it.

Only the fields marked as required should be required.

### Expected Output
![Q2 output](screenshots/q02.png)
